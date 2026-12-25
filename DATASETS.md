# Datasets

## Indonesian Soybean Seed Varieties (Segmented RGB)
- **Source:** Hanafiah et al. (2026), *Data in Brief*, vol. 65, Art. no. 112524
- **Repository:** Mendeley Data (`10.17632/c733bjz4m3.3`)
- **License:** CC BY 4.0
- **Acquisition:** Epson L360 flatbed scanner at 800 dpi, segmented individual seeds in RGBA PNG format.

### Class Distribution

| Variety | Number of Images |
| :--- | :---: |
| Anjasmoro | 3,493 |
| DEGA-1 | 4,490 |
| Grobogan | 4,700 |
| **Total** | **12,683** |

### LOVO Split Distribution (per configuration)

| Unseen Variety | Train | Validation | Calibration | Known Test | Unseen Test |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Anjasmoro | 6,433 | 459 | 459 | 1,839 | 3,493 |
| DEGA-1 | 5,735 | 409 | 409 | 1,640 | 4,490 |
| Grobogan | 5,588 | 399 | 399 | 1,597 | 4,700 |

### Preprocessing
1. Convert RGBA to RGB by compositing onto a black background.
2. Aspect-ratio-preserving resize with bicubic interpolation and center-padding to `256 x 256`.
3. Normalize with official DINOv3 LVD-1689M stats: `mean=(0.485, 0.456, 0.406)`, `std=(0.229, 0.224, 0.225)`.
4. LoRA training augmentation only: random horizontal flip (p=0.5), random vertical flip (p=0.5), random rotation (0°–360°).
