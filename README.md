## Cancer Prediction System
# Project Overview
The Cancer Prediction System is a Machine Learning project designed to predict whether a tumor is malignant or benign based on clinical features.
The system applies supervised learning techniques, data preprocessing pipelines, cross-validation, and hyperparameter tuning to build a reliable predictive model.
This project demonstrates practical implementation of:
- Data Cleaning & Preprocessing
- Feature Engineering
- Model Building
- Cross-Validation
- Performance Evaluation
  
# Problem Statement
Early detection of cancer significantly increases the chances of successful treatment.
The objective of this project is to build a machine learning model that can accurately classify tumors as:
Malignant (Cancerous)
Benign (Non-Cancerous)
based on diagnostic features.

# Dataset Information
Dataset contains medical diagnostic features of tumors
Includes numerical predictors such as:
- Radius
-Texture
- Perimeter
-Area
-Smoothness
-Target Variable:
0 → Benign
1 → Malignant

# Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
  
# Machine Learning Workflow
1️. Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Feature scaling
- Removing data leakage columns

2️. Pipeline Implementation
- Implemented Scikit-learn Pipeline to:
- Automate preprocessing
- Prevent data leakage
- Improve reproducibility

3️. Model Used
- Logistic Regression (Primary Model)
- Cross Validation applied

4️. Model Evaluation Metrics
- Accuracy
- Precision

 # Model Performance
- Cross-validation accuracy: ~0.97+
- Balanced precision and recall
- Low overfitting due to proper validation strategy

# Key Learning Outcomes
- Implementing end-to-end ML workflow
- Avoiding data leakage
- Understanding evaluation metrics deeply
- Using cross-validation effectively
- Writing production-ready ML code structure
