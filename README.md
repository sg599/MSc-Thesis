# Understanding Transaction Characteristics in Card Fraud Detection: A Comparative Machine Learning Approach
Contains all the materials related to the thesis.

## Project Overview
This research investigates how different machine learning models identify and utilize transaction characteristics to detect card-not-present (CNP) credit card fraud.
Three models were compared: Regularized Logistic Regression, XGBoost, Feedforward Neural Network.
The analysis focuses on predictive performance, feature importance, and the consistency and interpretability of influential transaction characteristics across models.

## Dataset
The research uses the IEEE-CIS Fraud Detection dataset, containing anonymized e-commerce transaction data.
The dataset is split chronologically into 80% training and 20% held-out testing data to evaluate performance on later transactions.

## Methodology
The notebooks cover:
- Data exploration and preprocessing
- Hyperparameter tuning and five-fold cross-validation
- Model training and evaluation
- Permutation feature importance analysis
- Bootstrap confidence intervals and model comparisons
- Classification error and subgroup analyses
Main evaluation metric: Average Precision (AP), supplemented by ROC–AUC, precision, recall, F1 score, and other classification metrics.

## Repository Content
The Jupyter notebooks document the complete analytical workflow, from data preparation to final model comparison and interpretation.

## Author
Sofia Georgieva, MSc Data Science and Society
Tilburg University, 2026
