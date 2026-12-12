
# Dataset Information

## 1. Dataset Overview

This project uses an annotated agricultural insect image dataset for training and evaluating deep learning-based object detection models.

The original capstone report documents a final dataset containing 2,655 annotated images across five insect categories.

The dataset was constructed by integrating images from multiple publicly available datasets and preparing them for YOLO-based object detection.

## 2. Dataset Sources

The capstone report identifies the following sources:

| Dataset | Source |
|---|---|
| Pestopia Dataset | Kaggle |
| Dangerous Insects Dataset | Kaggle |
| PestAI Dataset v2 | Kaggle |
| IP102 Dataset | GitHub |
| Mealybugs Detection | Roboflow Universe |
| Mealy Bug Dataset | Roboflow Universe |
| Mealy Bugs Dataset | Roboflow Universe |
| Wheat Mite Dataset | Roboflow Universe |

The original datasets were selected based on their relevance to agricultural insect detection and the availability of relevant image samples.

The collected images were manually consolidated into a unified dataset.

**Note:** The final curated dataset is not necessarily identical to any individual source dataset.

## 3. Target Classes

Five insect categories were selected for this project.

### Class-wise Image Distribution

| Class ID | Insect Category | Number of Images |
|---|---|---:|
| 0 | Aphids | 582 |
| 1 | Mealybug | 642 |
| 2 | Mite | 363 |
| 3 | Thrips | 446 |
| 4 | Whitefly | 622 |
| | **Total** | **2,655** |

These image counts are from the original capstone report.

## 4. Dataset Characteristics

The dataset contains insect images captured under varying conditions.

Some of the variations include:

- Different lighting conditions.
- Different image resolutions.
- Varying backgrounds and plant surfaces.
- Different insect sizes and shapes.
- Multiple insects within a single image.
- Occlusion and background complexity.

These characteristics make agricultural insect detection challenging, particularly for small and densely distributed objects.

## 5. Data Preprocessing

The preprocessing methodology described in the capstone report includes the following stages.

### 5.1 Data Cleaning and Standardization

- Consolidating images from different sources.
- Organizing images into a consistent directory structure.
- Standardizing naming conventions.
- Checking image quality and readability.
- Excluding irrelevant insect categories.

### 5.2 Duplicate Identification

Image hashing techniques were used to identify duplicate and near-duplicate images.

The objective was to reduce redundant samples and minimize the possibility of data leakage between dataset subsets.

### 5.3 Noise Removal and Image Filtering

An image filtering process based on edge-related visual analysis was used to identify images containing excessive artificial edges and text patterns.

Images containing unwanted artificial overlays were reviewed and filtered.

### 5.4 Image Annotation

A hybrid annotation approach was used.

**Manual Annotation using LabelImg**

Approximately 500 images were manually annotated using LabelImg.

Bounding boxes were drawn around individual insect instances, including insects appearing in clusters.

**Semi-Automatic Annotation using YOLOv8s**

A YOLOv8s model was trained using the initially annotated images.

The trained model was then used to generate annotations for the remaining images.

The automatically generated annotations were manually reviewed and corrected where necessary.

## 6. Annotation Format

The dataset uses YOLO-compatible bounding-box annotations.

Each image has a corresponding text annotation file containing bounding-box information.

The standard YOLO annotation format is:

```text
class_id x_center y_center width height
```

The coordinates are normalized relative to the image dimensions.

Example:

```text
0 0.512 0.438 0.120 0.095
1 0.320 0.610 0.085 0.110
```

### Class Mapping

```text
0 = aphids
1 = mealybug
2 = mite
3 = thrips
4 = whitefly
```

## 7. Original Dataset Split

The original capstone report documents the following split.

| Dataset Subset | Number of Images |
|---|---:|
| Training | 1,909 |
| Validation | 373 |
| Testing | 373 |
| **Total** | **2,655** |

The training set was used to learn model parameters.

The validation set was used for monitoring model performance and hyperparameter tuning.

The test set was reserved for final evaluation.

The report also describes restricting visually similar samples to the training subset to reduce potential data leakage into validation and test subsets.

## 8. Later Dataset Audit and Split

A subsequent dataset preparation and audit was conducted for a later YOLOv8n experiment.

### Dataset Audit

| Audit Item | Result |
|---|---:|
| Total images | 2,655 |
| Total label files | 2,655 |
| Matched image-label pairs | 2,655 |
| Missing labels | 0 |
| Orphan labels | 0 |
| Duplicate filename stems | 0 |
| Valid bounding-box annotations | 10,264 |
| Invalid annotation lines | 0 |
| Empty label files | 0 |

The 10,264 figure represents bounding-box annotations, not image count.

### Later Dataset Split

| Dataset Subset | Number of Images |
|---|---:|
| Training | 1,858 |
| Validation | 398 |
| Testing | 399 |
| **Total** | **2,655** |

This split was created separately from the original report split.

### Bounding-Box Class Distribution in the Later Split

The following counts represent bounding-box instances, not images.

| Insect Class | Training | Validation | Testing |
|---|---:|---:|---:|
| Aphids | 1,435 | 490 | 467 |
| Mealybug | 1,622 | 444 | 325 |
| Mite | 639 | 130 | 109 |
| Thrips | 809 | 237 | 273 |
| Whitefly | 2,899 | 192 | 193 |

Candidate near-duplicate groups identified through perceptual hashing were assigned to the training subset in this later split.

These matches are candidate near-duplicates and are not all confirmed exact duplicates.

The later split has uneven class representation, which should be considered when interpreting model performance.

## 9. Dataset Directory Structure

The dataset used in YOLO experiments follows this general structure:

```text
dataset/
│
├── images/
│   ├── train/
│   ├── val/
│   └── test/
│
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
│
└── data.yaml
```

The `data.yaml` configuration defines the dataset paths and class names used by the YOLO training pipeline.

Example:

```yaml
path: /path/to/dataset
train: images/train
val: images/val
test: images/test

nc: 5

names:
  0: aphids
  1: mealybug
  2: mite
  3: thrips
  4: whitefly
```

Update the dataset path according to your local environment before training.

## 10. Dataset Limitations

- The dataset contains class imbalance.
- Images collected from different sources have varying resolutions and visual characteristics.
- Small insects can be difficult to annotate and detect.
- Visually similar categories can lead to classification errors.
- Perceptual-hashing matches may include visually similar but distinct images.
- The original report split and later experimental split are different.
- Results from different splits should not be directly interpreted as a controlled comparison.

## 11. Dataset Availability

The complete dataset is not included in this GitHub repository.

Users should obtain the original datasets from their respective sources and follow the applicable licensing, attribution, and usage requirements.

The repository contains documentation and notebooks describing the dataset preparation and processing workflow.

---

*Dataset documentation for the AI-Powered Agriculture Insect Detection and Monitoring project.*
