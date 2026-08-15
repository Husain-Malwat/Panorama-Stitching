# API reference

Symbols below are defined in `src/husain`. **Runner-visible API** is only `PanaromaStitcher` in `stitcher.py`. Other functions in `stitcher.py` are the executed implementations. Snake_case modules are parallel APIs and are currently unused by `main.py`.

## `PanaromaStitcher`

```python
PanaromaStitcher(shape=(600, 400), threshold=2, trials=10000, offset=(2300, 800))
```

| Parameter | Type | Meaning |
|-----------|------|---------|
| `shape` | `(int, int)` | Passed to `cv2.resize` as `(width, height)` |
| `threshold` | `float` | RANSAC inlier cutoff on dehomogenized Euclidean error |
| `trials` | `int` | RANSAC iterations per image pair |
| `offset` | `(int, int)` | `(x, y)` added when writing warped pixels onto the canvas |

### `make_panaroma_for_images_in(path) -> tuple`

- **path:** directory containing the scene’s images (as given by `glob` on `Images/*`).
- **Returns:** `(finalImg, prevH)`  
  - `finalImg`: blended panorama (`ndarray`, typically float after pyramids).  
  - `prevH`: 3×3 `ndarray`, last cumulative homography from the right-hand stitch pass (not a list of all pairwise H).

Raises `ValueError` if fewer than two images are found.

Side effects: creates `outputs/I{ImageSet_id}/custom/` and writes `warped_{i}.png` plus `blended_image.png`.

`ImageSet_id` is parsed as the digits in the parent directory name of `path`. For `Images/I1` this is `1`. If no digits are found, it defaults to `1`.

### `_stitch_imgs(num_images) -> ndarray`

Middle-out warping driver. Returns the last cumulative H after the right pass.

### `stitch_and_save_images(src_idx, dest_idx, prev_homography) -> ndarray`

Warps `all_images[dest_idx]` onto a fresh 3000×6000 canvas using `prev_homography @ H_rel`, saves `warped_{dest_idx}.png`, returns the new cumulative H.

When `src_idx == dest_idx`, matching still runs on two copies of the same resized image; with identity `prev_homography` this places the middle frame at `offset`.

---

## Feature matching (`stitcher.detectFeaturesAndMatch` / `feature_detection.detect_features_and_match`)

```python
detectFeaturesAndMatch(image1, image2, maxNumOfFeatures=30)
# detect_features_and_match(image1, image2, max_features=30)
```

**Returns:** `(correspondences, sourcePoints, destinationPoints)`

- `correspondences`: `(K, 2, 2)`-like array of `(pt1, pt2)` pixel pairs.
- `sourcePoints` / `destinationPoints`: `float32` arrays shaped `(-1, 1, 2)` for OpenCV conventions.

`image1` is the SIFT query image; `image2` is the train image.

---

## Homography (`calculateHomography` / `calculate_homography`)

```python
calculateHomography(point_correspondences) -> (3, 3) ndarray
```

Each item must unpack as `(src_point, dst_point)` with pixel `x, y`. Uses unnormalized DLT + SVD. Divides by \(H_{33}\).

### RANSAC (`getBestHomographyRANSAC` / `get_best_homography_ransac`)

```python
getBestHomographyRANSAC(correspondences, trials=1000, threshold=10, num_samples=4)
```

Stitcher calls this with `trials=self.trials` (10000) and `threshold=self.threshold` (2), overriding the function defaults (1000 / 10).

**Returns:** `(best_homography, random_sample)` where `random_sample` is the sample from the **last** iteration, not necessarily the winner.

---

## Warping

### `computeBoundingBoxOfWarpedImage(H, img_width, img_height)`

Maps corners `(0,0)`, `(w-1,0)`, `(0,h-1)`, `(w-1,h-1)` through \(H\). Returns `x_min, x_max, y_min, y_max` as ints (truncation toward zero via `int()`).

### `warpAndPlaceSourceImage(source_img, H, dest_img, use_forward_mapping=False, offset=(0, 0))`

Writes into `dest_img` in place. Inverse mapping by default. No bilinear interpolation.

Companion: `warping.compute_warped_bounds`, `warping.warp_and_place_image`.

---

## Blending

### `ImageBlenderWithPyramids(pyramid_depth=6)` (`stitcher.py`)

| Method | Role |
|--------|------|
| `getGaussianPyramid(image)` | List, finest first |
| `getLaplacianPyramid(image)` | Band-pass levels + coarse residual |
| `getBlendingPyramid(lap_a, lap_b, gauss_mask)` | Weighted sum per level |
| `reconstructFromPyramid(lap)` | Collapse pyramid |
| `generateMaskFromImage(image)` | 1.0 where any channel is nonzero |
| `blendImages(image1, image2)` | Returns `(blended, mask1, mask2)` |

Seam: vertical split at the x-midpoint of the overlap bounding box; left of the seam prefers `image1`.

### `ImageBlender` (`blending.py`)

Same algorithm, snake_case method names (`blend_images`, `get_laplacian_pyramid`, …).

---

## `main.py` contract

Any `src/<name>/stitcher.py` must define:

```python
class PanaromaStitcher:
    def make_panaroma_for_images_in(self, path):
        ...
        return stitched_image, homography_matrix_list
```

The second return value is only printed. It may be a list or a single matrix; this implementation returns one 3×3 array.
