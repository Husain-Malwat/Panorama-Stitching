# Datasets

Input scenes live under `Images/`. Each subdirectory is one panorama. `main.py` globs `Images/*` and passes each directory to the stitcher.

Images are assumed **ordered by filename** after `sorted(glob)`. Capture order should match that sort.

## Inventory

| Scene | Count | Native size | Camera (EXIF) | Approx. filesize | Notes |
|-------|------:|-------------|----------------|------------------|--------|
| **I1** | 6 | 3264×2448 | Canon DIGITAL IXUS 860 IS | ~3.8–4.0 MB each | Full-resolution sequence `STA_0031` … `STF_0036` |
| **I2** | 5 | 653×490 | Canon DIGITAL IXUS 860 IS | ~70–90 KB | Downscaled set `2_1` … `2_5` |
| **I3** | 5 | 730×487 | Sony DSC-W170 | ~70–80 KB | Downscaled set `3_1` … `3_5` |
| **I4** | 5 | mixed | Sony NEX-5N | 1.2–8.3 MB | `DSC02930` is **4000×2658**; `DSC02931`–`034` are **2000×1329** |
| **I5** | 5 | 2000×1329 | Sony NEX-5N | ~1.0–1.4 MB | `DSC03002` … `DSC03006` |
| **I6** | 5 | 602×400 | Nikon D40 | ~80–120 KB | `1_1` … `1_5` |

All files are JPEG, 8-bit, 3 components.

## Filename order (as used by the stitcher)

**I1:** `STA_0031.JPG`, `STB_0032.JPG`, `STC_0033.JPG`, `STD_0034.JPG`, `STE_0035.JPG`, `STF_0036.JPG`  
Middle index `6 // 2 = 3` → `STD_0034.JPG` is the reference.

**I2:** `2_1.JPG` … `2_5.JPG` — middle `2_3.JPG`.

**I3:** `3_1.JPG` … `3_5.JPG` — middle `3_3.JPG`.

**I4:** `DSC02930.JPG` … `DSC02934.JPG` — middle `DSC02932.JPG`.  
**Resolution mismatch:** the first frame is 2× larger on each side than the others. The pipeline **resizes every frame to 600×400**, so native mismatch is removed before matching, but aspect ratios still differ slightly (4000/2658 vs 2000/1329).

**I5:** `DSC03002.JPG` … `DSC03006.JPG` — middle `DSC03004.JPG`.

**I6:** `1_1.JPG` … `1_5.JPG` — middle `1_3.JPG`. Working size 600×400 is close to native 602×400.

## Intermediate outputs

Present in the repo for **I1** only:

```
outputs/I1/custom/
  warped_0.png … warped_5.png   # 6000×3000 RGB PNG, one image per canvas
  blended_image.png             # 6000×3000 RGB PNG, sequential pyramid blend
```

Other scenes write the same pattern under `outputs/I{n}/custom/` when you run `main.py`.

## Final results

`main.py` writes:

```
results/<scene_folder_name>/<author>_stitcher.png
```

Example: `results/I1/husain_stitcher.png`.

The `results/` directory is listed in `.gitignore` and is not part of the committed tree.

## Adding a scene

1. Create `Images/I7/` (or any name; digits in the name become `ImageSet_id`).
2. Put overlapping JPEGs whose **sorted names** are left-to-right.
3. Run `python main.py`.
4. If content falls off the canvas, increase canvas size in `stitch_and_save_images` or adjust `offset`.
