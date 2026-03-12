# Brain Tumor Classification using MobileNetV2

## Overview

This project implements a **Deep Learning model for Brain Tumor Classification from MRI images** using **MobileNetV2 with Transfer Learning**. The model classifies MRI scans into four categories: **Glioma Tumor, Meningioma Tumor, Pituitary Tumor, and No Tumor**.

The project also includes **Grad-CAM visualization** to highlight the important regions in MRI images that influence the model’s predictions, improving interpretability in medical imaging tasks.

The entire pipeline including **training, evaluation, and testing** is implemented in a **Google Colab notebook**.

---

## Tech Stack

* Python
* TensorFlow (Keras API)
* MobileNetV2 (Transfer Learning)
* OpenCV
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Dataset

The model is trained using a **Brain MRI Tumor Dataset from Kaggle**.

Classes included in the dataset:

* Glioma Tumor
* Meningioma Tumor
* No Tumor
* Pituitary Tumor

All MRI images are resized to **224 × 224 pixels** before training.

---

## Project Workflow

### Data Preprocessing

* Image resizing to **224 × 224**
* Pixel normalization
* Data augmentation (rotation, zoom, shift, horizontal flip)
* Training and validation split

### Model Architecture

* **MobileNetV2** used as the base CNN model
* Transfer learning with fine-tuning
* Global Average Pooling layer
* Dense layers with dropout and L2 regularization
* Softmax output layer for multi-class classification

### Training

The model is trained using:

* **Optimizer:** Adam
* **Loss Function:** Categorical Crossentropy
* **Epochs:** 50
* **Batch Size:** 32

Training improvements include:

* EarlyStopping
* ReduceLROnPlateau
* Learning Rate Scheduler
* Class weighting for handling class imbalance

---

## Model Evaluation

The model performance is evaluated using multiple metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

Generated visualizations include:

* Training vs Validation Accuracy
* Training vs Validation Loss
* Performance Metrics Chart
* Confusion Matrix

---

## Grad-CAM Visualization

Grad-CAM (Gradient-weighted Class Activation Mapping) is used to visualize the regions of MRI images that influence the model's prediction.

This improves **model interpretability**, which is important in medical imaging applications.

---

## Project Structure

```text
brain-tumor-classification/
│
├── Brain_Tumor_Classification.ipynb
├── brain_tumor_detector_4class.keras
└── README.md
```

---

## How to Run

1. Open the notebook:

Brain_Tumor_Classification.ipynb

2. Run all cells to:

* Train the model
* Evaluate performance
* Generate graphs
* Test predictions
* Visualize Grad-CAM results

---

## Features

* Brain tumor classification using deep learning
* Transfer learning with MobileNetV2
* Data augmentation for improved generalization
* Class imbalance handling using class weights
* Multiple evaluation metrics
* Grad-CAM visualization for explainable AI

---

## Future Improvements

* Deploy the model as a web application
* Train with larger MRI datasets
* Experiment with advanced architectures such as EfficientNet
* Implement cross-validation

---

## Author

**Navya Saravanan**
AIML Student

LinkedIn
https://www.linkedin.com/in/navya-saravanan-8aa481311/
