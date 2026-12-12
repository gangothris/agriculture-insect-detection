
# AI-Powered Agriculture Insect Detection and Monitoring

A deep learning-based computer vision project for detecting and identifying agricultural insect pests using YOLO object detection architectures.

## Project Overview

Agricultural insect pests pose a significant challenge to crop health and productivity. Early identification of these pests can help support timely monitoring and informed agricultural decisions.

This project explores the application of deep learning and computer vision techniques to detect five categories of agricultural insects from images.

The work covers dataset collection, preprocessing, image annotation, model training, performance evaluation, and prediction visualization.

Multiple YOLO architectures were explored to study their object detection performance on the prepared insect dataset.

## Project Objectives

- Develop an image-based agricultural insect detection approach.
- Collect and prepare an annotated dataset containing five insect categories.
- Perform image preprocessing and annotation validation.
- Apply manual and semi-automatic annotation techniques.
- Train and evaluate multiple YOLO object detection models.
- Compare model performance using standard evaluation metrics.
- Analyze predictions, class-wise performance, and detection errors.

## Insect Categories

The project focuses on five insect classes.

| Class ID | Insect Category |
|---|---|
| 0 | Aphids |
| 1 | Mealybug |
| 2 | Mite |
| 3 | Thrips |
| 4 | Whitefly |

## Dataset

The capstone report documents a final dataset of **2,655 annotated images** distributed across five insect categories.

The dataset was constructed by integrating publicly available image collections, including:

- Pestopia Dataset
- Dangerous Insects Dataset
- PestAI Dataset v2
- IP102 Dataset
- Class-specific datasets from Roboflow Universe

The images were consolidated and prepared for object detection.

The dataset includes variations in image resolution, lighting, backgrounds, insect sizes, and object densities.

For detailed information, see:

[Dataset Information](dataset/dataset_information.md)

**Note:** The complete image dataset is not included in this repository. Refer to the dataset documentation for source information and access details.

## Methodology

The project workflow consists of the following stages:

### 1. Dataset Collection

Collected relevant insect images from multiple publicly available datasets and integrated them into a unified dataset.

### 2. Data Preprocessing

Performed image cleaning, standardization, duplicate identification, and image filtering to improve dataset consistency.

### 3. Image Annotation

Used a combination of:

- LabelImg for manual bounding-box annotation.
- YOLOv8s for semi-automatic annotation.

Generated annotations were reviewed and corrected to improve annotation quality.

### 4. Dataset Preparation

Prepared images and corresponding annotations in YOLO-compatible format.

Validated image-label pairs and inspected annotation consistency.

### 5. Model Training

Experimented with three YOLO architectures:

- YOLOv5n
- YOLOv8n
- YOLO26m

### 6. Model Evaluation

Analyzed model performance using:

- Precision
- Recall
- Mean Average Precision (mAP)
- Confusion matrices
- Precision-recall curves
- Training and validation loss curves

### 7. Prediction Visualization

Generated and inspected detection outputs to understand how the trained models identify different insect categories.

## Models Evaluated

| Model | Model Type | Purpose |
|---|---|---|
| YOLOv5n | Nano | Lightweight object detection |
| YOLOv8n | Nano | Lightweight object detection |
| YOLO26m | Medium | Higher-capacity object detection |

The project report documents the original experiments, while the repository also contains the available notebooks and results.

## Historical Results from the Capstone Report

The following values are transcribed from the original capstone report.

| Model | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---:|---:|---:|---:|
| YOLOv5n | 0.789 | 0.749 | 0.806 | Not reported |
| YOLOv8n | Not reported | Not reported | 0.581 | Not reported |
| YOLO26m | Not reported | Not reported | 0.864 | 0.615 |

These values represent historical experiments documented in the capstone report. They should not be confused with the later YOLOv8n experiment described below.

## Additional YOLOv8n Experiment

A later YOLOv8n experiment was conducted using a newly prepared dataset split.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLOv8n |
| Pretrained weights | yolov8n.pt |
| Image size | 640 × 640 |
| Epochs | 100 |
| Batch size | 16 |
| Optimizer | SGD |
| Learning rate | 0.01 |
| GPU | NVIDIA Tesla T4 |
| Framework | PyTorch |
| Ultralytics version | 8.4.234 |

### Validation Results

| Metric | Result |
|---|---:|
| Precision | 0.573 |
| Recall | 0.506 |
| mAP@0.5 | 0.521 |
| mAP@0.5:0.95 | 0.285 |

These metrics were obtained on the validation subset containing 398 images and 1,493 annotated instances.

**Important:** These are validation results, not final held-out test results. The separate test evaluation should be reported once completed.

## Technologies Used

- Python
- PyTorch
- Ultralytics
- YOLOv5
- YOLOv8
- YOLO26
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- LabelImg
- Kaggle Notebooks

## Repository Structure

```text
agriculture-insect-detection/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── dataset/
│   └── dataset_information.md
│
├── model_training/
│   ├── yolov5n/
│   │   ├── yolov5n-insect.ipynb
│   │   └── yolov5n-insect-resumetrain.ipynb
│   │
│   ├── yolov8n/
│   │   └── yolov8n-insect.ipynb
│   │
│   └── yolov26m/
│       ├── training-yolo26m-for-insectsdataset.ipynb
│       └── continued-training-yolo26m.ipynb
│
├── notebooks/
│   └── preprocessing/
│       ├── automatic_annotation.ipynb
│       ├── checking_labels_images.ipynb
│       ├── class_balance_650_preprocessing.ipynb
│       ├── insect_preprocessing.ipynb
│       └── yolov8s-trained-for-auto-annotation.ipynb
│
├── results/
│   ├── predictions/
│   ├── yolov5n/
│   ├── yolov8n/
│   └── yolov26m/
│
└── report/
    └── Final_Capstone_Project_Report.pdf
```

## Running the Project

### 1. Clone the repository

```bash
git clone https://github.com/gangothris/agriculture-insect-detection.git
cd agriculture-insect-detection
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

For GPU-based training, install a PyTorch version compatible with your operating system and CUDA environment.

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Open the required preprocessing or model training notebook.

**Note:** Some notebooks were originally developed in Kaggle environments. Dataset paths, model checkpoints, and environment-specific commands may need to be updated before running locally.

## Evaluation Metrics

**Precision:** Measures the proportion of predicted detections that are correct.

**Recall:** Measures the proportion of actual objects successfully detected.

**mAP@0.5:** Mean Average Precision calculated at an Intersection over Union threshold of 0.5.

**mAP@0.5:0.95:** Mean Average Precision averaged over IoU thresholds from 0.5 to 0.95.

**Confusion Matrix:** Helps analyze classification errors across insect categories.

**Precision-Recall Curve:** Illustrates the relationship between precision and recall at different confidence thresholds.

## Limitations

- The dataset contains class imbalance.
- Small insect instances are challenging to detect.
- Similar visual characteristics between insect categories can lead to misclassification.
- Dataset sources have variations in image quality and annotation conventions.
- The later YOLOv8n experiment used a different dataset split from the original report.
- Historical model results and later experimental results should not be treated as a single controlled benchmark.

## Future Improvements

- Expand the dataset with more diverse agricultural insect images.
- Improve small-object detection.
- Investigate class imbalance and annotation quality.
- Perform systematic hyperparameter optimization.
- Evaluate models using a consistent independent test set.
- Explore model optimization for resource-constrained environments.

## Project Report

The complete academic capstone report is available in:

`report/Final_Capstone_Project_Report.pdf`

It documents the project background, literature review, dataset methodology, model development, experimental results, and conclusions.

## Author

**Gangothri S**

B.Tech – Computer Science (Honours), Major in Data Science

GitHub: [@gangothris](https://github.com/gangothris)

---

*This repository focuses on dataset preparation, computer vision, YOLO model training, experimentation, and evaluation.*
