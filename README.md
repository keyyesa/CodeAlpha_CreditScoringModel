# CodeAlpha_CreditScoringModel
Credit Scoring Model - Machine Learning Internship at CodeAlpha
# Credit Scoring Model 🏦

## Overview
A machine learning project that predicts whether
a person will default on their credit card payment
using real world financial data. This project was
completed as part of the Machine Learning Internship
at CodeAlpha.

## Problem Statement
Banks and financial institutions need to assess
the creditworthiness of their customers before
giving loans or credit cards. Manual assessment
is slow and error prone. This model automates
the process using machine learning to predict
credit default with 81.22% accuracy!

## Dataset
- Name    : UCI Default of Credit Card Clients
- Source  : UCI Machine Learning Repository
- Records : 30,000 real credit card clients
- Features: 23 financial features
- Target  : Default payment (Yes=1 / No=0)

## Features Used
- LIMIT_BAL : Credit limit amount
- SEX       : Gender of client
- EDUCATION : Education level
- MARRIAGE  : Marital status
- AGE       : Age of client
- PAY_0 to PAY_6  : Payment history (6 months)
- BILL_AMT1 to 6  : Bill amounts (6 months)
- PAY_AMT1 to 6   : Payment amounts (6 months)

## Models Built and Compared
| Model               | AUC Score |
|---------------------|-----------|
| Logistic Regression | 0.7076    |
| Decision Tree       | 0.7418    |
| Random Forest       | 0.7665 🏆 |

## Final Results
| Metric      | Score          |
|-------------|----------------|
| Accuracy    | 81.22%         |
| ROC-AUC     | 0.7665         |
| Best Model  | Random Forest  |
| Test Size   | 6,000 samples  |
| Train Size  | 24,000 samples |

## Key Findings
🔑 Most Important Features:
1. PAY_0  - Most recent payment status
2. PAY_2  - 2 months ago payment
3. PAY_4  - 4 months ago payment
4. PAY_3  - 3 months ago payment
5. PAY_6  - 6 months ago payment

💡 Key Insight: Recent payment history is the
strongest predictor of credit default — exactly
what real banks use in their models!

## Project Workflow
1. Data Loading and Exploration (EDA)
2. Data Preprocessing and Cleaning
3. Feature Engineering
4. Train Test Split (80/20)
5. Model Training (3 models)
6. Model Evaluation and Comparison
7. Feature Importance Analysis
8. Model Saving with Pickle

## Evaluation Metrics Used
- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report
- ROC Curve Comparison

## Libraries Used
| Library     | Purpose                    |
|-------------|----------------------------|
| Python      | Programming language       |
| Pandas      | Data manipulation          |
| NumPy       | Numerical operations       |
| Scikit-learn| ML models and evaluation   |
| Matplotlib  | Data visualization         |
| Seaborn     | Statistical visualization  |
| Pickle      | Model saving and loading   |

## How to Run
1. Open Google Colab
2. Upload the notebook
3. Run all cells in order
4. Model will train and evaluate automatically
## Files in Repository
- Project_1.ipynb          → Main notebook
- credit_scoring_model.pkl → Saved ML model
- scaler.pkl               → Saved data scaler
- README.md                → Project description
## Real World Application
This model can be used by:
🏦 Banks → Assess loan applications
💳 Credit card companies → Approve/reject cards
📊 Financial analysts → Risk assessment
🏢 Insurance companies → Premium calculation
## Internship
This project was completed as Task 1 of the
Machine Learning Internship at CodeAlpha.
## Author
GitHub: keyyesa
Internship: CodeAlpha Machine Learning
