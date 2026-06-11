# Customer Churn Prediction & Retention Analytics

## Overview

Customer retention is a critical challenge for subscription-based businesses. This project develops an end-to-end analytics pipeline to predict customer churn and provide actionable business insights for retention strategies.

The solution combines SQL-based data extraction, machine learning models, experiment tracking, and Power BI dashboards to support data-driven decision making.

---

## Business Problem

Customer churn directly impacts revenue and long-term business growth.

The objective of this project is to:

* Identify customers likely to churn.
* Understand factors contributing to churn.
* Enable proactive retention strategies.
* Provide stakeholders with interactive business intelligence dashboards.

---

## Project Architecture

1. Data Extraction from SQL Server
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Class Balancing using SMOTE
5. Model Training and Hyperparameter Tuning
6. Experiment Tracking with MLflow
7. Prediction Generation
8. Power BI Dashboard Development

---

## Dataset Processing

### Data Sources

* vw_ChurnData
* vw_JoinData

### Preprocessing Steps

* Missing value handling
* Categorical encoding
* Feature transformation
* Outlier inspection
* Feature selection
* Train-test splitting

### Class Imbalance Handling

SMOTE (Synthetic Minority Oversampling Technique) was used to address class imbalance and improve model performance on churn prediction.

---

## Machine Learning Models

The following models were trained and evaluated:

* Logistic Regression
* Random Forest
* XGBoost
* LightGBM
* K-Nearest Neighbors (KNN)

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score

---

## Best Model

### LightGBM

LightGBM achieved the best performance among all evaluated models and was selected for final deployment.

Key advantages:

* High predictive accuracy
* Faster training time
* Strong handling of large datasets
* Excellent performance on imbalanced classification problems

---

## Experiment Tracking

MLflow was used for:

* Experiment management
* Hyperparameter tracking
* Model comparison
* Performance monitoring

This enabled systematic evaluation of multiple machine learning approaches.

---

## Business Intelligence Dashboard

Power BI dashboards were developed to provide:

### Churn Summary Dashboard

* Customer distribution
* Churn trends
* Service utilization
* Demographic insights

### Prediction Dashboard

* Predicted churn customers
* Risk segmentation
* Retention opportunity analysis
* Business KPIs

---

## Technology Stack

### Programming

* Python
* SQL

### Machine Learning

* Scikit-Learn
* XGBoost
* LightGBM
* SMOTE

### Data Analysis

* Pandas
* NumPy

### Experiment Tracking

* MLflow
* LIME

### Visualization

* Power BI
* Matplotlib

### Data Versioning

* DVC

---

## Key Outcomes

* Built a complete churn prediction pipeline.
* Compared multiple machine learning models.
* Improved prediction quality through SMOTE balancing.
* Delivered actionable business insights through Power BI dashboards.
* Enabled proactive customer retention planning.

---

## Future Improvements

* Real-time churn prediction API
* Automated retraining pipeline
* Customer lifetime value prediction
* Deep learning-based churn forecasting
* Cloud deployment using Azure or AWS


