# MSCS 634 – Project Deliverable 2

## Regression Modeling and Performance Evaluation

**Student:** Kevin Chemutai  
**Course:** MSCS-634 Advanced Big Data and Data Mining  
**Semester:** Spring 2026

---

# Project Overview

This deliverable focuses on building regression models to predict a continuous outcome variable using the Adult Census dataset. The goal is to apply feature engineering, preprocessing, and model evaluation techniques to assess model performance.

Due to inconsistencies in the original income column, the variable **hours_per_week** was selected as the target for regression analysis.

---

# Dataset Description

**Dataset Name:** Adult Census Income Dataset  
**Source:** UCI Machine Learning Repository

The dataset contains demographic and work-related attributes such as age, education, occupation, and working hours.

- Total Records: 32,561
- Features: Mixed (Numerical and Categorical)
- Target Variable: hours_per_week

---

# Feature Engineering

The following preprocessing steps were applied:

- Removed the corrupted income column
- Converted data types to ensure compatibility
- Separated categorical and numerical features
- Applied one-hot encoding to categorical variables
- Standardized numerical features using scaling

---

# Models Implemented

The following regression models were developed:

- Linear Regression
- Ridge Regression

---

# Model Evaluation Metrics

The models were evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R2 Score)

Cross-validation was also used to assess model generalization.

---

# Results Summary

- Ridge Regression performed slightly better than Linear Regression
- Regularization helped reduce overfitting
- Model performance was moderate, indicating that predicting working hours is influenced by multiple complex factors

---

# Key Insights

- Features such as age, education level, and capital gain influence working hours
- Regularization improves model stability
- Proper preprocessing is critical for model performance

---

# Challenges Encountered

- The original target variable (income) contained missing values and could not be used
- Required redefining a suitable regression target
- Handling categorical variables required encoding techniques
- Ensuring compatibility with newer versions of pandas required dtype adjustments

---

# Repository Structure

MSCS_634_ProjectDeliverable_2
│
├── notebooks  
│ └── regression_modeling.ipynb  
│
├── data  
│ └── clean_adult_dataset.csv  
│
├── screenshots  
│
├── README.md  
└── .gitignore

---

# How to Run the Project

1. Clone the repository
2. Navigate into the project folder
3. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```
