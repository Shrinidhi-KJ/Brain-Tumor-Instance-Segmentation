README - How to Reproduce This Notebook
Project: Brain Tumor Instance Segmentation on BRISC 2025 Task: Comparing YOLOv8n-seg vs YOLO26n-seg Course: MSc AI - Deep Learning (ITNPAI1)

Dataset
BRISC 2025 - Brain Tumor MRI Dataset for Segmentation and Classification

Download: https://www.kaggle.com/datasets/briscdataset/brisc2025

Paper: Fateh et al., Scientific Data, 2026 (https://doi.org/10.1038/s41597-026-06753-y)

Steps to Run
Go to kaggle.com/code and create a new notebook
Click "+ Add Input" on the right panel, search "briscdataset/brisc2025" and add it
Settings > Accelerator > GPU P100
Settings > Internet > ON (required to download model weights)
Run all cells top to bottom in order. The mask conversion cell must finish before training starts.
Hardware and Runtime
Hardware: Kaggle P100 GPU (16 GB VRAM)

Total runtime: approximately 2.5 hours (data conversion ~3 min, YOLOv8n-seg training ~50 min, YOLO26n-seg training ~75 min, evaluation ~15 min)

Dependencies
Installed automatically in the first code cell: ultralytics, opencv-python-headless, onnx, onnxruntime

Outputs
All outputs saved to /kaggle/working/ including trained weights (best.pt for both models), comparison_table.csv, training curve plots, speed comparison chart, and ONNX exports.

Reproducibility
All splits and training use seed=42 for deterministic results.
