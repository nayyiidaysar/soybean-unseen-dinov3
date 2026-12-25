# Data Directory

Raw soybean seed images are **not stored in this GitHub repository**.

## 1. Download Dataset
Download the segmented Indonesian soybean seed dataset from Mendeley Data:
- **DOI:** https://doi.org/10.17632/c733bjz4m3.3
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Total Images:** 12,683 segmented RGBA PNG images

## 2. Expected Folder Structure (Local)
After extracting the downloaded archive, place the folders inside `data/`:

```text
data/
└── Segmented_seeds/
    ├── Anjasmoro/   # 3,493 PNG files
    ├── DEGA-1/      # 4,490 PNG files
    └── Grobogan/    # 4,700 PNG files
```

## 3. Running on Google Colab + Google Drive
Upload the extracted folders (`Segmented_Anjasmoro_Seed`, `Segmented_Dega_Seed`, and `Segmented_Grobogan_Seed`) to your Google Drive at `MyDrive/FP SML/`. Cell 3A in each notebook will automatically copy them into `/content/data/Segmented_seeds/` when executed.
