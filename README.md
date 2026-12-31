# 💳 Credit Card Fraud Detection

## 📌 Project Overview

Credit Card Fraud Detection is a Machine Learning project that identifies fraudulent credit card transactions using classification algorithms.

The main objective is to detect fraudulent transactions while minimizing false alarms. This project focuses on handling imbalanced datasets using SMOTE and evaluating models using Precision, Recall, F1 Score, and Confusion Matrix.

## 🎯 Project Objectives

- Analyze credit card transaction data.
- Understand and handle imbalanced data.
- Perform Exploratory Data Analysis (EDA).
- Apply feature scaling.
- Balance training data using SMOTE.
- Train and compare multiple Machine Learning models.
- Identify the best-performing model.

## 📂 Dataset

**Dataset:** Credit Card Fraud Detection

**Source:** Kaggle – MLG-ULB Credit Card Fraud Detection

Dataset Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Dataset Information:

- Original Transactions: 284,807
- Transactions After Duplicate Removal: 283,726
- Total Features: 30
- Target Column: Class

Class Distribution:

| Class | Description | Transactions |
|---|---|---:|
| 0 | Normal | 283,253 |
| 1 | Fraud | 473 |

The dataset is highly imbalanced, with fraudulent transactions representing approximately 0.17% of the cleaned dataset.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Loaded the credit card transaction dataset.
- Examined dataset shape, columns, and data types.
- Checked missing values and duplicate records.

### 2. Data Cleaning
- Removed 1,081 duplicate rows.
- Checked missing values.
- Prepared the cleaned dataset for analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed Normal vs Fraud transactions.
- Visualized transaction time distribution.
- Analyzed transaction amount distribution.
- Compared transaction amounts using boxplots.
- Performed correlation analysis.

### 4. Data Preprocessing
- Separated features (X) and target (y).
- Split data into training and testing sets.
- Used stratified sampling to preserve class distribution.
- Applied StandardScaler to Time and Amount features.

### 5. Handling Imbalanced Data

Used **SMOTE (Synthetic Minority Over-sampling Technique)** to balance the training dataset.

Before SMOTE:

| Class | Transactions |
|---|---:|
| Normal | 226,602 |
| Fraud | 378 |

After SMOTE:

| Class | Transactions |
|---|---:|
| Normal | 226,602 |
| Fraud | 226,602 |

SMOTE was applied only to the training dataset. The testing dataset remained unchanged.

### 6. Machine Learning Models

Trained and evaluated three classification algorithms:

1. Logistic Regression
2. Random Forest Classifier
3. XGBoost Classifier

### 7. Model Evaluation

Evaluated models using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

## 📊 Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 97.37% | 5.30% | 87.37% | 10.00% |
| Random Forest | **99.95%** | **91.14%** | 75.79% | **82.76%** |
| XGBoost | 99.31% | 17.61% | 85.26% | 29.19% |

## 🏆 Best Model: Random Forest

Random Forest achieved the best F1 Score and Precision among the three evaluated models.

**Performance:**

- Accuracy: 99.95%
- Precision: 91.14%
- Recall: 75.79%
- F1 Score: 82.76%

### Confusion Matrix

```text
[[56644     7]
 [   23    72]]
```

Interpretation:

- True Negative: 56,644
- False Positive: 7
- False Negative: 23
- True Positive: 72

The model correctly identified 72 out of 95 fraudulent transactions in the test dataset.

## 🔍 Feature Importance Analysis

The Random Forest model identified the following top 10 important features:

| Rank | Feature | Importance |
|---|---|---:|
| 1 | V14 | 0.195575 |
| 2 | V10 | 0.113930 |
| 3 | V12 | 0.099809 |
| 4 | V4 | 0.092863 |
| 5 | V17 | 0.090137 |
| 6 | V11 | 0.058609 |
| 7 | V3 | 0.056193 |
| 8 | V16 | 0.055951 |
| 9 | V2 | 0.038128 |
| 10 | V9 | 0.026224 |

V14 was the most important feature according to the Random Forest model.

## 💡 Key Learnings

Through this project, I learned:

- How to perform EDA on real-world financial data.
- How to handle highly imbalanced datasets.
- How to apply SMOTE for oversampling.
- How to use StandardScaler.
- How to train classification models.
- How to evaluate models using Precision, Recall, and F1 Score.
- How to compare Logistic Regression, Random Forest, and XGBoost.
- How to interpret feature importance.

## 🚀 Conclusion

This project demonstrates how Machine Learning can be used to identify fraudulent credit card transactions.

Among the three evaluated models, Random Forest achieved the best overall balance of Precision and Recall based on its F1 Score.

The project also demonstrates the importance of handling imbalanced datasets and selecting appropriate evaluation metrics instead of relying only on Accuracy.
---

## 👨‍💻 Author

**Meet Patel**
