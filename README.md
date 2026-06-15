# Breast Cancer Detection via MRI & DICOM Imaging

An advanced computer vision and machine learning pipeline developed to assist in the diagnostic classification of breast cancer using Magnetic Resonance Imaging (MRI). 

Developed at **Escuela Superior de Computo (ESCOM - IPN)**.

## Project Overview
This repository tackles the complex challenge of medical image classification. By processing raw DICOM (.dcm) files and standard medical images, the project extracts high-variance features and trains robust mathematical models to distinguish between benign and malignant anatomical patterns.

## Repository Architecture

### 1. Feature Extraction & SVM Optimization (proyecto2.ipynb)
Focuses on traditional computer vision workflows and mathematical boundary optimization.
* **Preprocessing:** Image standardization and vectorization using PIL and numpy.
* **Dimensionality Reduction:** Implementation of Principal Component Analysis (PCA) to isolate critical variance, remove noise, and reduce computational overhead.
* **Modeling:** Support Vector Machine (SVC) classification.
* **Optimization:** Exhaustive hyperparameter tuning across multiple kernels (Linear, RBF), C regularization parameters, and gamma scales to maximize diagnostic accuracy.

### 2. Deep Learning & Medical Format Processing (proyecto3.ipynb)
Focuses on handling clinical data formats and implementing artificial neural networks.
* **Medical Format Parsing:** Reading, decoding, and extracting metadata/pixel arrays from raw .dcm files using pydicom.
* **Advanced Preprocessing:** Pixel normalization and standardization for medical-grade machine learning inputs.
* **Neural Networks:** Design, training, and evaluation of a Multilayer Perceptron (MLP) tailored for high-dimensional image arrays.

## Technology Stack
* **Language:** Python 3.x
* **Medical Imaging:** pydicom, PIL (Pillow)
* **Machine Learning:** scikit-learn (PCA, SVC, MLPClassifier)
* **Data Science:** pandas, numpy, matplotlib, seaborn

## Methodology & Evaluation
* **Validation:** Models are evaluated using strict classification metrics, analyzing the trade-off between Precision and Recall (crucial in medical diagnostics to minimize false negatives).
* **Visual Diagnostics:** Automated generation of Confusion Matrices, classification reports, and PCA scatter plots to interpret model decisions and feature separability.
