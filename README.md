# Credit Risk Assessment using Machine Learning

## Project Overview
Credit Risk Assessment is a crucial task for financial institutions to evaluate the probability of a borrower defaulting on a loan.  
This project builds a Machine Learning model to predict **default risk**, generate **credit scores**, and assist in better financial decision-making.

The project focuses on **data analysis, feature engineering, model training, and interpretability** rather than UI deployment.

---

## Problem Statement
Given borrower financial and demographic information, predict whether the borrower is likely to **default on a loan**.

---

## Objectives
- Analyze and preprocess financial datasets
- Handle imbalanced classification problems
- Train and evaluate multiple ML models
- Select the best performing model
- Provide explainability using SHAP and LIME
- Generate actionable business insights

---

## Dataset
- Imbalanced dataset with approximately **10% default cases**
- Includes borrower income, credit history, loan amount, and other financial indicators

---

## Techniques Used

### Data Preprocessing
- Missing value handling
- Outlier detection
- Feature scaling
- Encoding categorical variables

### Feature Engineering
- Domain-based feature selection
- Correlation analysis
- Statistical filtering

### Imbalance Handling
- SMOTE (Oversampling)
- Undersampling

---

## Models Evaluated
- Logistic Regression
- Random Forest
- XGBoost

---

## Final Selected Model
**XGBoost with Optuna Hyperparameter Tuning**

### Performance Metrics
- **AUC:** 0.98
- **Gini Coefficient:** 0.97
- **KS Statistic:** 86%
- High Precision & Recall for default class

---

## Model Interpretability
To ensure transparency and regulatory alignment:

- **SHAP** – Global feature importance
- **LIME** – Local prediction explanations

---

## Key Results
- Excellent separation of high-risk vs low-risk borrowers
- Strong predictive accuracy on unseen data
- Decile analysis confirms strong model performance

---

