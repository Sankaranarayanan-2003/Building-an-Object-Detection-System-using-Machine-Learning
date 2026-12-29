# Week 3 – Dataset Preparation and Augmentation

## 1. Project Overview

The objective of this project is to develop a vehicle object detection system using deep learning and the YOLO (You Only Look Once) framework.

The system is designed to detect and localize vehicles in images by predicting their classes and bounding-box coordinates.

### Selected Vehicle Classes

The project focuses on five vehicle categories:

1. Auto Rickshaw
2. Bus
3. Car
4. Motorbike
5. Truck

## 2. Dataset Collection

**Dataset Name:** Vehicle_1 – Jadavpur University  
**Dataset Platform:** Roboflow Universe  
**Dataset Version:** 6  
**Total Images:** 3,369  
**Number of Classes:** 5

**Dataset Source:**

https://universe.roboflow.com/jadavpur-university-tpoll/vehicle_1-5kkt7/dataset/6

**Licence displayed on source:** CC BY 4.0.

Attribution: Vehicle_1 dataset, Jadavpur University, Roboflow Universe, Version 6. Source link provided above.

The dataset was downloaded in YOLO object detection format.

## 3. Dataset Organization

The dataset is divided into three subsets:

| Dataset Split | Number of Images |
|---|---:|
| Training | 2,357 |
| Validation | 670 |
| Testing | 342 |
| **Total** | **3,369** |

Each subset contains:
- `images/` – vehicle images.
- `labels/` – corresponding YOLO annotation files.

The training set is used for model learning, the validation set for monitoring model performance, and the testing set for final evaluation.

## 4. Annotation Platform and YOLO Format

Roboflow was used as the dataset source and annotation platform.

The dataset annotations follow the YOLO bounding-box format.

Each annotation line contains five values:

`class_id x_center y_center width height`

The bounding-box coordinates are normalized relative to the image dimensions.

### Class ID Mapping

| Class ID | Vehicle Class |
|---|---|
| 0 | Auto Rickshaw |
| 1 | Bus |
| 2 | Car |
| 3 | Motorbike |
| 4 | Truck |

The annotation files were checked for malformed lines, invalid class IDs, invalid bounding boxes, empty annotation files, and missing image-label pairs.

The original dataset validation reported zero errors in these checks.

## 5. Class Distribution Analysis

The original dataset contains the following object instances:

| Vehicle Class | Object Instances |
|---|---:|
| Auto Rickshaw | 81 |
| Bus | 953 |
| Car | 9,800 |
| Motorbike | 3,202 |
| Truck | 99 |
| **Total** | **14,135** |

The analysis indicates an imbalance in the number of object instances across vehicle categories.

Cars are the most represented class, while auto rickshaws and trucks have fewer instances.

## 6. Data Augmentation

Albumentations was used to apply image augmentation to the training dataset.

The transformations used include:

1. **Horizontal Flip:** Introduces horizontally reversed vehicle orientations.
2. **Brightness Adjustment:** Simulates different lighting conditions.
3. **Contrast Adjustment:** Introduces variations in image contrast.
4. **Rotation:** Introduces small changes in vehicle orientation.
5. **Blur:** Simulates reduced image sharpness.

Bounding-box annotations were transformed along with their corresponding images to maintain annotation consistency.

**Important:** Augmentation was applied only to the training dataset. The validation and testing datasets were kept unchanged.

The `augmentation_examples/` folder contains selected original and augmented image comparisons.

## 7. Dataset Configuration

The `data.yaml` file defines:

- Dataset paths.
- Training, validation and testing image directories.
- Number of classes.
- Vehicle class names.

This configuration is used by Ultralytics YOLO during model training.
