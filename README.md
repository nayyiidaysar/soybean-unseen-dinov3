# Unseen Varieties Detection in Indonesian Soybean Seed Images Using DINOv3

[[https://img.shields.io/badge/Model-DINOv3%20ViT--S%2F16-blue]](https://github.com/facebookresearch/dinov3)
[[https://img.shields.io/badge/Dataset-Mendeley%20Data%20CC--BY--4.0-green]](https://doi.org/10.17632/c733bjz4m3.3)
[[https://img.shields.io/badge/PyTorch-Transformers%20%2B%20PEFT-orange]](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m)

Comparative study evaluating **Frozen DINOv3** features versus **LoRA-adapted DINOv3** for detecting unseen Indonesian soybean seed varieties under a Leave-One-Variety-Out (LOVO) protocol using class-conditional Mahalanobis distance.

> **Authors:** Diah N. Putri, Balqis S. Salsabila, T. A. D. Akbar, H. R. N. Rachman  
> Department of Statistics, Institut Teknologi Sepuluh Nopember (ITS), Surabaya, Indonesia.

## Overview

Conventional closed-set classifiers force unregistered soybean varieties into predefined training classes. In this project, we evaluate whether global CLS-token representations (384-dim) from **DINOv3 ViT-S/16** (`facebook/dinov3-vits16-pretrain-lvd1689m`) can separate an unseen cultivar from known cultivars across **12,683 segmented RGB soybean seed images** (Anjasmoro, DEGA-1, and Grobogan).

Key experimental components:
- **Protocol:** Leave-One-Variety-Out (LOVO) across 3 configurations and 5 random seeds (0–4).
- **Splitting (known varieties):** Stratified 70% train / 5% validation / 5% calibration / 20% known-test.
- **Adaptation:** LoRA (`r=8`, `alpha=16`, `dropout=0.10`, targets `q_proj`, `v_proj`), trained with AdamW (`lr_lora=1e-4`, `lr_head=1e-3`, `weight_decay=1e-4`, max 15 epochs, early stopping patience 3).
- **Anomaly Scoring:** Class-conditional Mahalanobis distance with **Ledoit–Wolf** shrinkage covariance on L2-normalized CLS embeddings, calibrated at the 95th percentile of known calibration scores.

## Experimental Results

Mean ± standard deviation across 5 random seeds (from `results/metrics/`):

| Unseen Variety | Model | AUROC | AUPR | Recall (@P95) | FPR (@P95) | Balanced Acc. | FPR@95TPR |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Anjasmoro** | Frozen | 0.5895 ± 0.0073 | 0.6828 ± 0.0048 | 0.0391 ± 0.0057 | 0.0494 ± 0.0086 | 0.4949 ± 0.0028 | 0.8041 ± 0.0087 |
| **Anjasmoro** | LoRA | 0.5808 ± 0.0081 | 0.6819 ± 0.0052 | 0.0393 ± 0.0088 | 0.0460 ± 0.0135 | 0.4966 ± 0.0029 | 0.8245 ± 0.0079 |
| **DEGA-1** | Frozen | 0.5497 ± 0.0028 | 0.7667 ± 0.0026 | 0.0931 ± 0.0291 | 0.0606 ± 0.0205 | 0.5162 ± 0.0046 | 0.9437 ± 0.0042 |
| **DEGA-1** | LoRA | 0.5557 ± 0.0120 | 0.7700 ± 0.0052 | 0.0809 ± 0.0296 | 0.0530 ± 0.0210 | 0.5139 ± 0.0046 | 0.9400 ± 0.0074 |
| **Grobogan** | Frozen | 0.4894 ± 0.0057 | 0.7413 ± 0.0046 | 0.0617 ± 0.0129 | 0.0698 ± 0.0190 | 0.4960 ± 0.0033 | 0.9583 ± 0.0028 |
| **Grobogan** | LoRA | 0.4663 ± 0.0075 | 0.7329 ± 0.0059 | 0.0621 ± 0.0160 | 0.0703 ± 0.0194 | 0.4959 ± 0.0031 | 0.9694 ± 0.0026 |

**Paired statistical tests (Frozen vs. LoRA AUROC, n = 5 seeds):**
- **Anjasmoro:** paired t-test *p* = 0.1955, Wilcoxon *p* = 0.3125
- **DEGA-1:** paired t-test *p* = 0.2760, Wilcoxon *p* = 0.4375
- **Grobogan:** paired t-test *p* = 5.50e-5, Wilcoxon *p* = 0.0625

## Pretrained Model & Access

This project uses the official DINOv3 checkpoint hosted on Hugging Face Hub:
- `facebook/dinov3-vits16-pretrain-lvd1689m` (ViT-S/16, 21M parameters, embedding dim = 384)

Make sure you have requested access to the DINOv3 model weights on Hugging Face and authenticated via `huggingface_hub.login()` before running the notebooks.

## Installation

```bash
git clone [https://github.com/](https://github.com/)<username>/soybean-unseen-dinov3.git
cd soybean-unseen-dinov3
pip install -r requirements.txt
```

## Dataset

The dataset is **not** hosted in this repository. Please follow the download and directory layout instructions in [DATASETS.md](DATASETS.md) and [data/README.md](data/README.md).

## Running the Notebooks

All experiments were executed on Google Colab (Tesla T4 GPU) with Google Drive mounted:

1. `notebooks/01_lovo_anjasmoro.ipynb` — Anjasmoro held-out (known: DEGA-1, Grobogan)
2. `notebooks/02_lovo_dega1.ipynb` — DEGA-1 held-out (known: Anjasmoro, Grobogan)
3. `notebooks/03_lovo_grobogan.ipynb` — Grobogan held-out (known: Anjasmoro, DEGA-1)

Update `DRIVE_ROOT` and `OUTPUT_ROOT` in Cell 3A to match your local or Google Drive path before running.

## Figures

Visualizations generated from the experiments are saved in `results/figures/` (AUROC/AUPR bar chart, ROC curves, anomaly score distributions, and t-SNE projections).

## References

- Siméoni et al., *DINOv3*, arXiv:2508.10104 (2025). Official repo: https://github.com/facebookresearch/dinov3
- Hanafiah et al., *An open image dataset of Indonesian soybean seed varieties (Anjasmoro, Grobogan, DEGA-1)*, Data in Brief 65, 112524 (2026). DOI: `10.17632/c733bjz4m3.3`

## Citation

```bibtex
@misc{2026soybeandinov3,
  title={Unseen Varieties Detection in Indonesian Soybean Seed Images Using DINOv3: A Comparative Study of Frozen Features and LoRA Adaptation},
  author={Putri, Diah N. and Salsabila, Balqis S. and Akbar, T. A. D. and Rachman, H. R. N.},
  year={2026},
  note={Department of Statistics, Institut Teknologi Sepuluh Nopember}
}
```

## License

Code in this repository is released under the MIT License. Please respect the upstream licenses of DINOv3 weights and the Mendeley Data soybean dataset (CC BY 4.0).
