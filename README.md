# Medical-Image-Analysis
### Lung Tumor Detection & Segmentation and Skin Lesion Classification

## Overview

This project explores the use of Computer Vision and Deep Learning techniques for medical image analysis through two experiments:

1. **Lung Tumor Detection and Segmentation:** Using CT scans and a 2D U-Net model to identify and segment tumor regions.
2. **Skin Lesion Classification:** Using Transfer Learning with MobileNetV3Small to classify skin lesions as benign or melanoma.

The project focuses on medical image preprocessing, model training, prediction, and performance evaluation.

## Project 1: Lung Tumor Detection and Segmentation

**Objective:** Develop a deep learning model to identify and segment tumor regions in lung CT scans.

**Dataset:** Medical Segmentation Decathlon – Task 06 (Lung), containing 63 labelled CT scans with tumor masks.

**Methodology:**
- CT scan preprocessing and normalization.
- Image and mask alignment verification.
- Patient-level data splitting (45 training, 9 validation, 9 testing scans).
- 2D U-Net architecture with skip connections.
- Tumor-weighted loss function to address class imbalance.
- Threshold selection and connected-component filtering.

**Model:** 2D U-Net

**Final Test Result:**
- Mean Dice Score on tumor slices: 0.262
- Test slices with empty masks flagged: 75%

### Lung Tumor Segmentation Results

**CT Scan and Reference Tumor Mask**

![CT Scan and Tumor Mask](images/lung_ct_mask_alignment.png)

**Baseline Model Result**

![Lung Baseline Result](images/lung_baseline_result.png)

**Final Segmentation Examples**

![Lung Segmentation Examples](images/lung_segmentation_examples.png)

## Project 2: Skin Lesion Classification

**Objective:** Develop a deep learning model to classify skin lesions into two categories: benign and melanoma.

**Dataset:** SIIM-ISIC 2020 Melanoma Classification Dataset (resized 256 × 256 JPEG version).

**Dataset Information:**
- Total labelled images: 33,126
- Benign images: 32,542
- Melanoma images: 584
- Significant class imbalance.

**Methodology:**
- Image preprocessing and resizing.
- Patient-level data splitting.
- Transfer Learning using MobileNetV3Small.
- Frozen ImageNet-pretrained backbone.
- Dropout and sigmoid output layer.
- Validation-based threshold selection.
- Confusion matrix and prediction evaluation.

**Model:** MobileNetV3Small

**Final Test Results:**
- Melanoma Recall: 57.3%
- Melanoma Precision: 8.6%
- Average Precision: 0.1005

### Skin Lesion Classification Results

**Dataset Examples**

![Skin Lesion Examples](images/skin_examples.png)

**Confusion Matrix**

![Skin Confusion Matrix](images/skin_confusion_matrix.png)

**Prediction Examples**

![Skin Prediction Examples](images/skin_prediction_examples.png)

## Technologies and Tools

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenCV
- Medical Image Processing
- Google Colab
- Jupyter Notebook

## Key Learning Outcomes

- Understanding medical image datasets and preprocessing.
- Applying Convolutional Neural Networks (CNNs).
- Implementing Transfer Learning.
- Building and training a U-Net segmentation model.
- Handling imbalanced medical image datasets.
- Evaluating models using appropriate performance metrics.
- Visualizing predictions and analyzing model limitations.

## Repository Structure

```text
medical-image-analysis/
│
├── README.md
├── 01_lung_tumor_ct.ipynb
├── 02_skin_lesion_classification.ipynb
│
└── images/
    ├── lung_ct_mask_alignment.png
    ├── lung_baseline_result.png
    ├── lung_segmentation_examples.png
    ├── skin_examples.png
    ├── skin_confusion_matrix.png
    └── skin_prediction_examples.png
```

## Important Note

This project was developed for academic and educational purposes as part of a Computer Vision course. The models are experimental and are not intended for clinical diagnosis or medical decision-making.

---
**Course:** BSCS 4388 – Computer Vision  
**Project:** Medical Image Analysis
