ML_CLASSIFICATION_PROBLEM

This repository contains machine learning projects focused on solving
real-world **classification and regression problems** using different algorithms.

## Classification Project: Customer Churn Prediction
- Problem Type: Supervised Binary Classification
- Objective: Predict whether a customer will churn or not
- Algorithm Used: Logistic Regression
- Techniques:
  - Class imbalance handling (class weights)
  - Feature scaling and encoding
  - Threshold tuning
  - ROC–AUC evaluation

### Model Performance
- Accuracy: ~76%
- Weighted F1-score: ~77%
- Churn Recall (Class 1): ~72%
- ROC–AUC: ~0.75

The model was optimized to balance performance while prioritizing churn detection.

## Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

## Repository Structure
- `classification/` – Classification models and results
- `regression/` – Regression models (to be added)
- `results/` – Evaluation outputs (ROC curve, reports)
- `model/` – Saved trained models

This repository is designed to grow with multiple predictive modeling use cases.
