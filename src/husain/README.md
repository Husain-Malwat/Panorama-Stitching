# `src/husain` — stitching implementation

This package is the **runtime stitcher** loaded by [`main.py`](../../main.py). The entry point is `PanaromaStitcher` in `stitcher.py`.

## What actually runs

`main.py` dynamically imports `src/<author>/stitcher.py` and instantiates `PanaromaStitcher`. **Only `stitcher.py` is executed on that path.** It contains the full pipeline inline:

| Stage | Functions / classes in `stitcher.py` |
|-------|--------------------------------------|
| Features | `detectFeaturesAndMatch` |
| Homography | `calculateHomography`, `getBestHomographyRANSAC` |
| Warp | `computeBoundingBoxOfWarpedImage`, `warpAndPlaceSourceImage` |
| Blend | `ImageBlenderWithPyramids` |
| Orchestration | `PanaromaStitcher` |

## Companion modules (not imported by the stitcher)

These files are a documented, typed restatement of the same algorithms. They are **not** imported by `stitcher.py` today:

| File | Public API | Mirrors |
|------|------------|---------|
| `feature_detection.py` | `detect_features_and_match` | SIFT + BFMatcher |
| `homography.py` | `calculate_homography`, `get_best_homography_ransac` | DLT + RANSAC |
| `warping.py` | `compute_warped_bounds`, `warp_and_place_image` | Forward / inverse warp |
| `blending.py` | `ImageBlender` | Laplacian pyramid blend |

If you wire them in, keep behavior identical: same match count, RANSAC defaults, canvas size, and overlap mask.

## Required interface

```python
class PanaromaStitcher:
    def make_panaroma_for_images_in(self, path: str):
        """Return (stitched_bgr_image, homography_list_or_matrix)."""
```

`main.py` writes the image to `results/<scene>/<author>_stitcher.png` and prints the homography object.

## Defaults

| Parameter | Default | Role |
|-----------|---------|------|
| `shape` | `(600, 400)` | Resize before matching and warping (`cv2.resize` uses `(width, height)`) |
| `threshold` | `2` | RANSAC reprojection inlier threshold (pixels, homogeneous Euclidean) |
| `trials` | `10000` | RANSAC iterations |
| `offset` | `(2300, 800)` | Translation of warped pixels onto the 6000×3000 canvas |

Canvas size is hardcoded as `np.zeros((3000, 6000, 3))` (height × width).
