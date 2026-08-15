# Contributing

This project originated as **ES666 (Computer Vision)** at IIT Gandhinagar. The runner is designed so each student (or fork) drops an implementation under `src/<name>/`.

## Add another stitcher

1. Create `src/<your_name>/stitcher.py`.
2. Export this class and method:

```python
class PanaromaStitcher:
    def __init__(self):
        ...

    def make_panaroma_for_images_in(self, path):
        """
        path: directory of images for one scene
        returns: (stitched_image, homography_matrix_or_list)
        """
        ...
```

3. Optional: split helpers into `feature_detection.py`, `homography.py`, `warping.py`, `blending.py` and import them from `stitcher.py`. The current `husain` stitcher keeps helpers inlined so the runner only loads one file.

4. Run:

```bash
pip install -r requirements.txt
python main.py
```

5. Inspect `results/<scene>/<your_name>_stitcher.png` and `outputs/`.

`main.py` loads **every** directory under `src/`. Keep only complete implementations there, or a failed import will print an error and continue.

## Suggested experiments

| Area | Ideas already sketched in code comments / README |
|------|--------------------------------------------------|
| Detectors | ORB, AKAZE; `nfeatures` cap |
| Matching | k-NN + Lowe ratio, cross-check, FLANN |
| Homography | Normalized DLT, refit on inliers, adaptive RANSAC |
| Warp | Bilinear sampling, dynamic canvas instead of 6000×3000 |
| Blend | Distance-to-seam weights, exposure compensation, Poisson |

## Code style notes for this tree

- Assignment spelling `PanaromaStitcher` / `make_panaroma_for_images_in` is **intentional** (matches the course template). Do not rename if you need `main.py` compatibility.
- Prefer not to break the `PanaromaStitcher()` zero-arg constructor used by `main.py`. Extra parameters should have defaults.
