# Pothole Detection for Autonomous Driving (COMS W4995 Final Project)

Train a YOLOv8-based pothole detector for ADAS / autonomous driving using a public Kaggle dataset with YOLO-format annotations.

## Project Overview

This project implements an end-to-end YOLOv8 pothole detection pipeline:
- Download and prepare a public pothole dataset (YOLO-format labels)
- Train a YOLOv8 model with transfer learning
- Evaluate using mAP, precision, recall
- Run inference and export qualitative results (prediction images + figures)

## Dataset

- **Potholes-Detection-YOLOv8** (Kaggle, YOLO-format annotations)  
  https://www.kaggle.com/datasets/anggadwisunarto/potholes-detection-yolov8

After downloading and extracting, place the dataset under:

```text
data/potholes/
├── train/
│   ├── images/
│   └── labels/
└── valid/
    ├── images/
    └── labels/
````

**Note:** The Kaggle API token (`kaggle.json`) is not included in this repository.

## Repository Structure

```text
pothole/
├── notebooks/          # Colab / Jupyter notebooks (main workflow)
├── scripts/            # Training, validation, inference scripts
├── data/
│   └── potholes/       # Dataset (not tracked by git)
├── assets/             # Figures + visual results (exported for the report)
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
```

(Optional) If you use Kaggle download in Colab, make sure `kaggle.json` is available **only in the runtime** (not committed).

## Usage

### Train

```bash
python scripts/train.py
```

### Validate

```bash
python scripts/val.py
```

### Predict (Inference)

Run inference on a folder of images:

```bash
python scripts/predict.py --source data/potholes/valid/images
```

## Results

Performance on the validation set:

* **mAP@0.5:** 0.7807
* **mAP@0.5–0.95:** 0.5177
* **Precision:** 0.7892
* **Recall:** 0.6927

Qualitative and quantitative outputs (training curves, confusion matrix, PR curve, and prediction examples) are exported under `assets/`.

The best validation performance (mAP@0.5–0.95 = 0.516) was achieved at epoch 30.

## Notes

* Training uses transfer learning with a pretrained YOLOv8 model.
* Some corrupted or unsupported images may be skipped by the Ultralytics pipeline.
* Experiments were conducted in Google Colab with GPU acceleration.

## Author Contribution

This project was completed individually. All stages—including dataset preparation, model training, evaluation, visualization, and report preparation—were performed by the author.

