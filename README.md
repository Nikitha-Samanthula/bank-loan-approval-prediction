
# Loan Approval Prediction Using K-Nearest Neighbors (KNN) Classification

## Project Overview

This project implements a K-Nearest Neighbors (KNN) Classification model to predict loan approval status based on applicant details and financial information using Python and Scikit-learn.

## Objective

To build a Machine Learning classification model that predicts whether a loan application will be **Approved or Rejected** based on applicant details, income, loan information, credit score, and asset values.

## Dataset

- Dataset: Loan Approval Prediction Dataset
- Total Records: 4,269
- Total Features: 13
- Input Features: 12
- Target Variable: `loan_status`

**Dataset Columns:**
- `loan_id` – Unique loan application ID
- `no_of_dependents` – Number of dependents
- `education` – Applicant's education status
- `self_employed` – Whether the applicant is self-employed
- `income_annum` – Annual income of the applicant
- `loan_amount` – Requested loan amount
- `loan_term` – Loan repayment period
- `cibil_score` – Applicant's credit score
- `residential_assets_value` – Value of residential assets
- `commercial_assets_value` – Value of commercial assets
- `luxury_assets_value` – Value of luxury assets
- `bank_asset_value` – Value of bank assets
- `loan_status` – Loan approval status (Approved/Rejected)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Workflow

1. Import Libraries
2. Data Collection
3. Exploratory Data Analysis (EDA)
4. Data Cleaning and Preprocessing
5. Feature Selection
6. Encoding Categorical Variables
7. Feature Scaling
8. Train-Test Split
9. Model Building
10. Model Training
11. Model Prediction
12. Model Evaluation
13. Visualization
14. Different Distance Metrics

## Algorithm

**K-Nearest Neighbors (KNN) Classifier**

- Algorithm: KNeighborsClassifier
- Number of Neighbors (K): 3
- Random State: 42
- Training Data: 80%
- Testing Data: 20%

## Model Evaluation

The KNN classification model is evaluated using the Accuracy Score metric with different distance metrics.

## Visualizations

- Loan Status Distribution
- CIBIL Score vs Loan Status
  
## Conclusion

The K-Nearest Neighbors (KNN) Classification algorithm was implemented to predict loan approval status using applicant financial details, credit scores, and asset information.

The model classifies loan applications into Approved and Rejected categories based on the similarity between applicants.

This project demonstrates the implementation of a classification algorithm, including data preprocessing, categorical encoding, feature scaling, model training, hyperparameter experimentation, and performance evaluation using Scikit-learn.
