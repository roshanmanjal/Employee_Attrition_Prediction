# Employee Attrition Prediction

## Overview

This project focuses on predicting employee attrition using Machine Learning techniques and identifying the key factors that influence employee turnover. The analysis was performed using the IBM HR Analytics Employee Attrition Dataset.

## Problem Statement

Employee attrition can significantly impact organizational productivity and increase hiring and training costs. The goal of this project is to build predictive models that can identify employees who are likely to leave the company and provide actionable insights for HR teams.

## Dataset

IBM HR Analytics Employee Attrition Dataset

* Total Records: 1470
* Target Variable: Attrition (Yes/No)

## Project Workflow

### Task 1: Data Loading & Exploration

* Loaded and explored the dataset
* Identified target variable
* Calculated attrition rate
* Analyzed dataset structure

### Task 2: Data Cleaning & Preprocessing

* Removed irrelevant columns
* Encoded categorical features
* Scaled numerical variables
* Prepared data for machine learning

### Task 3: Exploratory Data Analysis

* Department-wise attrition analysis
* Job role attrition analysis
* Income vs attrition analysis
* Work-life balance analysis
* Years at company analysis

### Task 4: Model Building

Built and compared:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

### Task 5: Model Evaluation

Evaluation metrics:

* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

### Task 6: Visualizations

* Department Attrition Analysis
* Job Role Attrition Analysis
* Income vs Attrition
* Work-Life Balance Analysis
* Years at Company Analysis
* Confusion Matrix
* Feature Importance
* ROC Curve Comparison

### Task 7: HR Insights & Recommendations

Generated business recommendations to improve employee retention and reduce turnover risk.

## Key Findings

* Sales department showed the highest attrition rate.
* Sales Representatives and Laboratory Technicians experienced the highest turnover.
* Overtime was one of the strongest predictors of attrition.
* Employees with lower salaries and lower work-life balance were more likely to leave.
* Employees with shorter tenure showed higher attrition rates.

## Best Model

Logistic Regression achieved the best overall performance based on Recall and ROC-AUC score, making it suitable for identifying employees at risk of leaving.

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure

Employee_Attrition_Prediction

* analysis.ipynb
* HR_Attrition.csv
* Summary.docx
* README.md
* Charts

## Author
Roshan Manjal
