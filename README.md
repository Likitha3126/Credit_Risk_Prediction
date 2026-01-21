# Credit Risk Prediction System using Machine Learning

## Project Overview
This project focuses on building a machine learning-based credit risk prediction system to determine whether a loan applicant is likely to be approved or rejected. The goal is to assist financial institutions in minimizing loan default risks by making data-driven decisions.

## Problem Statement
Loan defaults cause significant financial losses to banks and lending institutions. By analyzing applicant details such as income, credit history, and loan amount, this project predicts loan approval status using classification algorithms.

## Dataset
- Dataset Name: Loan Prediction Dataset
- Source: Publicly available dataset (Kaggle)
- Each row represents a loan applicant

### Features:
- Gender
- Married
- Dependents
- Education
- Self_Employed
- ApplicantIncome
- CoapplicantIncome
- LoanAmount
- Loan_Amount_Term
- Credit_History
- Property_Area

### Target Variable:
- Loan_Status  
  - 1 → Loan Approved (Low Risk)  
  - 0 → Loan Rejected (High Risk)

## Data Preprocessing
- Handled missing values using median (numerical) and mode (categorical)
- Converted categorical variables using one-hot encoding
- Engineered new features:
  - Total Income
  - Loan to Income Ratio
- Scaled numerical features using StandardScaler
- Applied stratified train-test split

## Machine Learning Models Used
- Logistic Regression
- Random Forest Classifier

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Results
Random Forest performed better compared to Logistic Regression in terms of overall accuracy and recall, making it more suitable for identifying risky loan applicants.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion
The project successfully demonstrates an end-to-end machine learning pipeline for credit risk prediction. This system can be further extended with hyperparameter tuning and deployment as a web application.

