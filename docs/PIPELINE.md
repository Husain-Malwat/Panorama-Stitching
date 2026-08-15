# Stitching pipeline

End-to-end algorithm used by `src/husain/stitcher.py`. Companion modules in the same folder implement the same math with different names.

```mermaid
flowchart LR
    A[Load + resize] --> B[SIFT + BF match]
    B --> C[DLT homography]
    C --> D[RANSAC]
    D --> E[Accumulate H]
    E --> F[Inverse warp to canvas]
    F --> G[Laplacian blend]
```

## 1. Load and resize

Images in a scene directory are collected with `sorted(glob.glob(path + os.sep + '*'))`. Lexicographic order is the assumed left-to-right (or capture) order.

Each pair is resized to `shape=(600, 400)` before features and warping. Homographies therefore live in **resized** pixel coordinates, not native camera resolution.

## 2. Feature detection and matching

`detectFeaturesAndMatch(image1, image2, maxNumOfFeatures=30)`:

1. `cv2.SIFT_create()` on both images (no mask).
2. `cv2.BFMatcher(cv2.NORM_L2).match` — every descriptor in image1 to its nearest in image2 (no k-NN, no Lowe ratio test).
3. Sort matches by descriptor distance; keep the first 30.
4. Return correspondences as `(pt_image1, pt_image2)` plus OpenCV-shaped point arrays.

In the stitcher, this is called as `detectFeaturesAndMatch(resized_dest, resized_src)`, so `query` points lie on the destination image and `train` points on the source image.

**Implications:** 30 correspondences is a small set; RANSAC still samples 4 at a time. There is no cross-check or ratio test, so outliers are expected and RANSAC is the main robustness mechanism.

## 3. Homography via Direct Linear Transform (DLT)

A planar homography \(H \in \mathbb{R}^{3\times 3}\) maps \( \mathbf{x}' \sim H \mathbf{x} \).

For correspondence \((x, y) \mapsto (x', y')\), DLT stacks two rows of \(A\mathbf{h} = 0\):

\[
\begin{bmatrix}
x & y & 1 & 0 & 0 & 0 & -x'x & -x'y & -x' \\
0 & 0 & 0 & x & y & 1 & -y'x & -y'y & -y'
\end{bmatrix}
\mathbf{h} = 0
\]

`numpy.linalg.svd` on \(A\); \(\mathbf{h}\) is the last right singular vector, then divided by \(h_{33}\) and reshaped to 3×3.

**Not implemented:** Hartley normalization of points before DLT (discussed as a possible improvement in the root README). Conditioning can be poor when pixel coordinates are large; here coordinates are small because of the 600×400 resize.

## 4. RANSAC

`getBestHomographyRANSAC(correspondences, trials=10000, threshold=2, num_samples=4)`:

For each trial:

1. Sample 4 correspondences (minimal set for a homography).
2. Fit \(H\) with DLT.
3. For every correspondence, map source homogeneous point: \(\hat{\mathbf{x}}' = H\mathbf{x}\), dehomogenize, score \(\lVert \mathbf{x}' - \hat{\mathbf{x}}' \rVert_2\).
4. Count inliers with error `< threshold`.
5. Keep the \(H\) with the largest inlier set.

**Not implemented:** refitting DLT on all inliers of the best model (the returned \(H\) is from the 4-point sample that produced the best inlier count). The second return value is the **last** random sample of the loop, not the winning sample.

Default `trials=10000` dominates runtime (tqdm over every pair hop).

## 5. Cumulative transform and warp

Left of the middle image, H starts at identity and is updated `H ← H_prev @ H_rel` for each hop toward the left. After that pass, H is reset. The middle image is warped with identity (placed at `offset`). The right chain accumulates independently.

`warpAndPlaceSourceImage` default path:

1. Invert \(H\).
2. Bound the axis-aligned box of the four image corners mapped by \(H\).
3. For every integer pixel in that box, map through \(H^{-1}\) with **nearest-neighbor** (`astype(np.int32)` — not bilinear despite older README wording).
4. Copy BGR if the source sample and canvas destination (plus offset) are in bounds.

Forward mapping exists for experiments: it can leave holes and is not used in the default stitch.

## 6. Multi-band blending

After all `warped_{i}.png` files exist:

- Start with `warped_0`.
- For `i = 1 … N-1`, blend current mosaic with `warped_i`.

Pyramid construction:

- **Gaussian:** repeated `cv2.pyrDown` to `pyramid_depth` (6) levels.
- **Laplacian:** at each level, `L = G_i - pyrUp(G_{i+1})`; coarsest Gaussian is stored as the last Laplacian level.

The blend mask is not a per-pixel distance-to-seam field. Occupancy overlap is measured; the seam is a **hard vertical cut** at `(min_x + max_x) // 2` of overlap, then **blurred across scales** by the Gaussian pyramid of that mask. That yields smooth low-frequency transitions and sharper high-frequency selection — classic Burt–Adelson mosaic blending, with a simplified seam.

Reconstruction: start from the coarsest level, `pyrUp` to the next Laplacian’s spatial size, add.

The result is written as `outputs/I{id}/custom/blended_image.png` (float array passed to `cv2.imwrite`, which clips/converts).

## Complexity (practical)

Let \(N\) = images, \(W,H\) = working size (600×400), \(C_w, C_h\) = canvas (6000×3000), \(K\) = RANSAC trials, \(M\) = 30 matches, \(D\) = pyramid depth.

| Stage | Cost per pair / image |
|-------|------------------------|
| SIFT | Dominated by OpenCV SIFT on \(W \times H\) |
| Match | \(O(n_1 n_2)\) brute force on descriptor counts |
| RANSAC | \(O(K \cdot M)\) plus 4-point SVD each trial |
| Inverse warp | \(O(\text{bbox pixels})\) up to canvas size |
| Blend | \(O(C_w C_h D)\) per sequential pair |

The expensive knobs are `trials` and canvas size. Reducing `trials` or `shape` is the usual way to iterate faster.
