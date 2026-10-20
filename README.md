# SurfaceGuard AI: Industrial Surface Defect Segmentation (tentative)

**Course:** Introduction to DL and GenAI Project [BSDA2001P] – T3 2026
**Name:** Your Full Name
**Roll No / ID:** 22ds2000079

## Project overview
A deep learning model that detects and segments four types of industrial surface
defects (`defect_a`, `defect_b`, `defect_c`, `defect_d`) in images, for the Kaggle
competition *SurfaceGuard AI: Industrial Surface Anomaly Detection*.
For every test image and defect type, the model outputs a run-length encoded (RLE) mask.

## Repository structure
```
├── notebooks/   # milestone notebooks and the final notebook
├── src/         # train.py, inference.py, utils.py
├── reports/     # milestone reports and the final report (PDF)
├── models/      # links / notes for trained models (weights stored on Kaggle Hub)
├── requirements.txt
└── README.md
```

## Branching workflow
- `main` – latest stable version of the project.
- `milestone-1`, `milestone-2`, `milestone-3` – all work for each milestone is done
  in its own branch, then merged into `main`. Milestone branches are never deleted.

## Links
- Kaggle notebook: `DL-22ds2000079-notebook-t32026`
- Weights & Biases project: `22ds2000079-t32026`

## Status
Repository set up. Code, notebooks and reports will be added milestone by milestone.
