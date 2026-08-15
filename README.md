# Panorama Stitching

From-scratch **multi-image panorama** pipeline for overlapping photographs: SIFT correspondences, DLT homography, RANSAC, inverse warping, and Laplacian pyramid blending.

The repository is structured as a **course-style runner** (`main.py`) plus one complete implementation under `src/husain/`. Drop additional `src/<name>/stitcher.py` modules and the runner will execute them on every scene in `Images/`.

| | |
|---|---|
| **Language** | Python 3 |
| **Libraries** | OpenCV, NumPy, tqdm |
| **Origin** | ES666 Computer Vision, IIT Gandhinagar (2024–25) |
| **Author** | Husain Malwat |

## Documentation map

| Document | Contents |
|----------|----------|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Runner, module map, middle-out graph, canvas frames |
| [docs/PIPELINE.md](docs/PIPELINE.md) | Algorithms: SIFT, DLT, RANSAC, warp, pyramids |
| [docs/API.md](docs/API.md) | Functions, classes, `main.py` contract |
| [docs/DATASETS.md](docs/DATASETS.md) | Scenes I1–I6, resolutions, EXIF, outputs |
| [docs/LIMITATIONS.md](docs/LIMITATIONS.md) | Behavioral caveats vs. the older README |
| [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) | Adding another stitcher |
| [src/husain/README.md](src/husain/README.md) | What runs vs. unused companion modules |

## Pipeline at a glance

```mermaid
flowchart TB
    subgraph detect [1. Features]
        SIFT[SIFT keypoints + descriptors]
        BF[Brute-force L2 matches]
        TOP[Keep 30 lowest-distance pairs]
        SIFT --> BF --> TOP
    end
    subgraph geom [2. Geometry]
        DLT[DLT homography via SVD]
        RAN[RANSAC inliers]
        ACC[Cumulative H from the middle image]
        DLT --> RAN --> ACC
    end
    subgraph synth [3. Mosaic]
        INV[Inverse warp onto 6000×3000 canvas]
        PYR[Laplacian pyramid blend]
        ACC --> INV --> PYR
    end
    TOP --> DLT
```

Images are resized to **600×400** before matching and warping. Alignment walks **outward from the middle frame** of each sorted scene. Blending then folds `warped_0.png` … `warped_{N-1}.png` in index order.

## Repository layout

```
Panorama-Stitching/
├── main.py                 # Discovers src/*/stitcher.py and runs all Images/*
├── requirements.txt
├── Images/I1 … I6          # Input scenes (JPEG)
├── outputs/I*/custom/      # Warped frames + blended_image.png
├── results/                # Final PNGs from main.py (gitignored)
├── docs/                   # Architecture, pipeline, API, datasets
└── src/husain/
    ├── stitcher.py         # Runtime implementation (loaded by main.py)
    ├── feature_detection.py
    ├── homography.py
    ├── warping.py
    └── blending.py         # Typed companions; not imported by stitcher.py
```

## Quick start

```bash
pip install -r requirements.txt
python main.py
```

The script:

1. Loads every `src/*/stitcher.py` that defines `PanaromaStitcher`.
2. Stitches each `Images/*` directory.
3. Writes `results/<scene>/<author>_stitcher.png`.
4. Leaves per-frame warps under `outputs/I<id>/custom/`.

Process a single scene by pointing `path` in `main.py` at one folder, or call the class directly:

```python
from importlib.util import spec_from_file_location, module_from_spec

spec = spec_from_file_location("husain_stitcher", "src/husain/stitcher.py")
mod = module_from_spec(spec)
spec.loader.exec_module(mod)

stitcher = mod.PanaromaStitcher(
    shape=(600, 400),   # cv2.resize (width, height)
    threshold=2,        # RANSAC pixel threshold
    trials=10000,       # RANSAC iterations
    offset=(2300, 800), # placement on the canvas
)
image, H = stitcher.make_panaroma_for_images_in("Images/I2")
```

## Datasets (summary)

| Set | Frames | Native resolution | Role |
|-----|--------|-------------------|------|
| I1 | 6 | 3264×2448 | High-res Canon sequence (sample warps committed) |
| I2 | 5 | 653×490 | Small Canon set |
| I3 | 5 | 730×487 | Small Sony DSC-W170 set |
| I4 | 5 | 4000×2658 + 2000×1329 | Mixed-resolution Sony NEX-5N |
| I5 | 5 | 2000×1329 | Sony NEX-5N |
| I6 | 5 | 602×400 | Nikon D40 |

Full filenames, EXIF, and output paths: [docs/DATASETS.md](docs/DATASETS.md).

## Implementation notes

- **SIFT + BFMatcher (L2)** — no ratio test; top 30 matches feed RANSAC.
- **Unnormalized DLT** — 8-DoF homography from four-point samples; SVD solution.
- **RANSAC** — default 10 000 trials, threshold 2 px; winning H is the 4-point model, not a refit on inliers.
- **Inverse mapping** — nearest-neighbor sampling onto a fixed 3000×6000 canvas.
- **Laplacian pyramids** — depth 6; vertical seam at the overlap x-midpoint, then Gaussian-smoothed across scales.

Spelling `PanaromaStitcher` matches the assignment template expected by `main.py`.

Known mismatches between comments, unused modules, and runtime behavior are listed in [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## License and course use

Course assignment code. If you reuse scenes or photographs, respect the original image owners’ rights. Implementation is provided for study and extension of the stitching pipeline.
