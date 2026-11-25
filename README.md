# SurfaceGuard AI: Industrial Surface Defect Segmentation (tentative)

**Course:** Introduction to DL and GenAI Project [BSDA2001P] – T3 2026
**Name:** Anjali Mishra
**Roll No / ID:** 22ds2000079

## Project overview
A deep learning model that detects and segments four types of industrial surface
defects (`defect_a`, `defect_b`, `defect_c`, `defect_d`) in images, for the Kaggle
competition *SurfaceGuard AI: Industrial Surface Anomaly Detection*.
For every test image and defect type, the model outputs a run-length encoded (RLE) mask.

## Repository structure
```
├── notebooks/ # milestone notebooks and the final notebook
├── src/ # train.py, inference.py, utils.py
├── reports/ # final report (PDF)
├── models/ # notes for trained models (weights stored on Kaggle Hub)
├── requirements.txt
└── README.md
```


## Workflow
- All work is committed to `main`, milestone by milestone.
- Each milestone adds its notebook to `notebooks/` and updates the progress table below.

## Progress

| Milestone | Topic | Notebook | Kaggle score |
|---|---|---|---|
| 1 | Data understanding, defect exploration & metrics | notebooks/milestone-1.ipynb | 0.30 (baseline) |
| 2 | Segmentation pipeline, 3-stage U-Net from scratch | notebooks/Milestone-2.ipynb | 0.45286 |
| 3 | Transfer learning: ResNet-34 & EfficientNet-B0 U-Nets | notebooks/Milestone-3.ipynb | 0.55618 |
| 4 | Training improvements & model optimization | notebooks/Milestone-4.ipynb | 0.69 |
| 5 | Post-processing, TTA & ensembling | notebooks/Milestone-5.ipynb | 0.70 |

## Links
- Kaggle notebook: `DL-22ds2000079-notebook-t32026`
- Weights & Biases project: https://wandb.ai/22ds2000079-iit-madras-foundation/22ds2000079-t32026
