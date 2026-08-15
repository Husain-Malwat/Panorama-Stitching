# Limitations and implementation notes

These are observations from the current `src/husain/stitcher.py` code path, not a backlog of required fixes.

## Runner vs library split

`feature_detection.py`, `homography.py`, `warping.py`, and `blending.py` are **not imported** by `stitcher.py`. Behavior can diverge if only one side is edited. Treat `stitcher.py` as source of truth for `python main.py`.

## Matching robustness

- No Lowe ratio test, no mutual check.
- Fixed top-30 matches can include outliers or miss a better geometric set.
- SIFT on 600×400 discards fine detail from 8 MP sources (I1).

## Homography

- Unnormalized DLT.
- Best RANSAC model is **not** refit on inliers.
- Second return value of RANSAC is the last sample, not the winning sample.
- `make_panaroma_for_images_in` returns a **single** H (end of the right chain), while `main.py` names it `homography_matrix_list`.

## Geometry and canvas

- Fixed 3000×6000 canvas and `(2300, 800)` offset: scenes with large rotation or many frames can clip.
- Inverse warp uses nearest-neighbor (integer coordinates), which can look blocky.
- Left and right cumulative H are independent; there is no global bundle adjustment or similarity constraint across the full chain.
- Sequential blend order (`warped_0` … `N-1`) is not the same as middle-out alignment order; early indices can be “under” later blends depending on the vertical seam.

## I/O and types

- Blended mosaics are float arrays written with `cv2.imwrite`.
- Occupancy masks treat any zero BGR triple as “empty,” so true black scene content is treated as a hole.
- `main.py` has unused `import pdb` and `import src`.
- Print statement claims `./results/{spec.name}.png` but the file is actually `./results/{scene}/{spec.name}.png`.

## Performance

- Default 10 000 RANSAC trials **per hop**, with tqdm, is slow on CPU.
- Each hop allocates a full 6000×3000×3 canvas even for a small warped footprint.
- No GPU path.

## Dataset quirks

- **I4** mixes 4000×2658 and 2000×1329 frames (mitigated by resize).
- Only **I1** intermediate warps are checked into `outputs/`.
- `results/` is gitignored, so published quality has to be judged from `outputs/I1/custom/blended_image.png` or a local run.
