# Architecture

This repository is a **plug-in panorama assignment runner**: `main.py` discovers every author folder under `src/`, loads that folder’s `stitcher.py`, and runs it on every scene under `Images/`.

## System context

```mermaid
flowchart LR
    subgraph inputs [Inputs]
        IM[Images/I1 … I6]
    end

    subgraph runner [Runner]
        M[main.py]
    end

    subgraph impl [Implementation]
        S[src/husain/stitcher.py]
    end

    subgraph outputs [Outputs]
        W[outputs/I*/custom/warped_*.png]
        B[outputs/I*/custom/blended_image.png]
        R[results/I*/husain_stitcher.png]
    end

    IM --> M
    M -->|importlib load PanaromaStitcher| S
    S --> W
    S --> B
    S -->|return image| M
    M --> R
```

## Discovery and dispatch

`main.py` does not import `src.husain` as a Python package. There is no `src/__init__.py`. Instead:

1. `glob.glob('./src/*')` lists author directories (`husain`, and any additional submissions).
2. For each directory, `importlib.util.spec_from_file_location` loads `<dir>/stitcher.py` as a module named `<dir>_stitcher`.
3. `getattr(module, 'PanaromaStitcher')` must succeed.
4. For each `Images/*` directory, `make_panaroma_for_images_in(path)` is called.
5. The returned image is written with OpenCV (`cv2.imwrite`). Homography data is printed to stdout.

Failures in one author module are caught and printed; other authors still run.

## Module map

```
src/husain/
├── stitcher.py              # runtime: all stages + PanaromaStitcher
├── feature_detection.py     # library-style SIFT matching (unused by runner)
├── homography.py            # library-style DLT + RANSAC (unused by runner)
├── warping.py               # library-style warp (unused by runner)
└── blending.py              # library-style ImageBlender (unused by runner)
```

The split modules use snake_case names and type hints. The stitcher uses camelCase helpers and is self-contained so the assignment runner only needs one file.

## Runtime data flow inside `PanaromaStitcher`

```mermaid
flowchart TB
    P["make_panaroma_for_images_in(path)"]
    P --> L[Sort image paths with glob]
    P --> ID["Parse scene id from directory name → ImageSet_id"]
    P --> ST["_stitch_imgs: middle-out warps"]
    ST --> W0["Write warped_i.png on 6000×3000 canvas"]
    W0 --> BL["Sequential ImageBlenderWithPyramids.blendImages"]
    BL --> OUT["blended_image.png + return array"]
```

### Alignment graph (middle-out)

For `N` images sorted lexicographically, `middle_idx = N // 2` is the reference.

Example for **I1** (`N = 6`, middle index `3`):

```text
Images (sorted):  0:STA  1:STB  2:STC  3:STD  4:STE  5:STF
                              ▲
                           reference

Left pass:   stitch 3→2, then 2→1, then 1→0   (H accumulates leftward)
Place middle: stitch 3→3 with identity H
Right pass:  stitch 3→4, then 4→5              (H accumulates rightward)
```

Each `stitch_and_save_images(src_idx, dest_idx, prev_H)`:

1. Loads both images and resizes to `shape` (default 600×400).
2. Matches **destination → source** SIFT features (`detectFeaturesAndMatch(resized_dest, resized_src)`).
3. Estimates `H_rel` with RANSAC so that source points map toward destination points (see [PIPELINE](PIPELINE.md)).
4. Sets `H_cum = prev_H @ H_rel`.
5. Inverse-warps the **destination** image onto a blank canvas using `H_cum` and `offset`.
6. Saves `outputs/I{id}/custom/warped_{dest_idx}.png`.
7. Returns `H_cum` for the next hop.

Homographies on the left and right of the middle are **independent** (H is reset to identity before the middle/right pass). The returned value from `make_panaroma_for_images_in` is the **last** cumulative matrix from `_stitch_imgs` (right-side chain), not a full list of pairwise matrices.

## Canvas and coordinate frames

| Frame | Size / origin | Notes |
|-------|----------------|-------|
| Original JPEG | Scene-dependent | See [DATASETS](DATASETS.md) |
| Working image | `shape = (600, 400)` | Width × height for `cv2.resize` |
| Homography | 3×3, acting on homogeneous `(x, y, 1)` | Maps a point in the “source” match image toward the “destination” match image |
| Canvas | 3000 rows × 6000 cols | Black `uint8` BGR |
| Placement | `offset = (2300, 800)` | Added to warped integer coordinates |

Inverse mapping warps canvas coordinates through `H⁻¹` into the source image. Forward mapping is implemented but unused (`use_forward_mapping=False`).

## Blending architecture

`ImageBlenderWithPyramids` (depth 6):

1. Laplacian pyramids of the current mosaic and the next warped image.
2. Binary occupancy masks (`all channels != 0`).
3. Overlap bounding box; a **vertical seam** at the midpoint of min/max overlap *x*.
4. Gaussian pyramid of that seam mask.
5. Per-level: `A * M + B * (1 − M)`.
6. Collapse the Laplacian pyramid with `pyrUp` + add.

Images are blended **sequentially** from `warped_0` through `warped_{N-1}` in index order, not in the middle-out warp order.

## External dependencies

| Package | Used for |
|---------|----------|
| OpenCV (`cv2`) | I/O, resize, SIFT, BFMatcher, `pyrDown` / `pyrUp` |
| NumPy | Homography SVD, warping grids, masks |
| tqdm | RANSAC iteration bar |

SIFT is provided by `cv2.SIFT_create()` (OpenCV contrib is not required on current `opencv-python` builds that include SIFT).
