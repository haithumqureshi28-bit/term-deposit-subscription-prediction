# Term Deposit Subscription Prediction

## Overview

This project predicts whether a bank customer will subscribe to a term deposit based on data collected during a marketing campaign. The project includes data preprocessing, feature encoding, classification model training, performance evaluation, and model explainability using SHAP or LIME.

## Dataset

* **Dataset:** Bank Marketing Dataset
* **Source:** UCI Machine Learning Repository
* **Target Variable:** `y` (Term Deposit Subscription)

## Project Objectives

* Load and explore the dataset.
* Clean and preprocess the data.
* Encode categorical features.
* Train multiple classification models.
* Evaluate model performance using:

  * Confusion Matrix
  * F1-Score
  * ROC Curve
* Explain model predictions using SHAP or LIME.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SHAP / LIME
* Jupyter Notebook

## Machine Learning Models

* Logistic Regression
* Random Forest Classifier

## Workflow

1. Load the dataset.
2. Perform Exploratory Data Analysis (EDA).
3. Handle missing values (if any).
4. Encode categorical features.
5. Split the data into training and testing sets.
6. Train classification models.
7. Evaluate model performance using Confusion Matrix, F1-Score, and ROC Curve.
8. Interpret predictions using SHAP or LIME.
9. Compare model performance and summarize findings.

## Results

* Successfully trained and evaluated classification models.
* Compared model performance using standard classification metrics.
* Visualized ROC Curve for performance analysis.
* Used SHAP or LIME to explain individual model predictions and understand feature importance.

## Skills Demonstrated

* Data Preprocessing
* Feature Encoding
* Classification Modeling
* Model Evaluation
* Explainable AI (XAI)
* Customer Behavior Analysis

## Repository Structure

```
Term-Deposit-Subscription-Prediction/
│
├── data/
│   └── bank.csv
│
├── notebooks/
│   └── Term_Deposit_Prediction.ipynb
│
├── images/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── shap_summary.png
│
├── README.md
└── requirements.txt
