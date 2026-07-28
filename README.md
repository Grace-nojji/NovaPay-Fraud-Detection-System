
# 🚨 NovaPay Fraud Detection System

## Ensemble prediction models for fraud detection 

An end-to-end machine learning project for detecting fraudulent financial transactions using supervised learning and explainable AI.

## 📌 Project Overview

This project develops a fraud detection system capable of identifying fraudulent transactions while minimizing false positives. The workflow covers data cleaning, feature engineering, model development, evaluation, and model explainability.

---

## 📊 Dataset

- **Transactions:** 10,731+
- **Fraud Cases:** 981 (~9%)
- **Period:** 2022–2025
- **Countries:** 7
- **Original Features:** 26

> **Note:** The dataset is proprietary and is not included in this repository.

- <img src="images/fraud_count_plot.png" alt="App Screenshot" width="400">

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- SHAP

---

## 🔧 Data Preparation

- Missing value treatment
- Data cleaning and validation
- Feature engineering
- Train-test split
- Data imbalance handling (SMOTE vs Under-sampling)
- Hyperparameter tuning using RandomizedSearchCV

---

## 📈 Model Performance

| Model | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------:|--------:|---------:|--------:|
| Logistic Regression | 0.94 | 0.81 | 0.87 | 0.981 |
| Random Forest | 0.99 | 0.92 | 0.95 | 0.976 |
| XGBoost | **1.00** | **0.92** | **0.96** | 0.976 |
| LightGBM | **1.00** | **0.92** | **0.96** | 0.975 |

🏆 **Best Models:** XGBoost & LightGBM

- 100% Precision (Zero False Positives)
- 92% Recall
- ROC-AUC ≈ 0.98

---

## 🔍 Top Fraud Indicators

- Transaction Velocity (24 hours)
- Transaction Velocity (1 hour)
- IP Risk Score
- Internal Risk Score
- Location Mismatch

- <img src="images/feature.png" alt="App Screenshot" width="800">


---

## 💡 Key Business Insights

- High transaction velocity is the strongest fraud predictor.
- High-value transactions ($1k–$5k) have elevated fraud risk.
- Low device trust scores are associated with fraudulent behaviour.
- Early morning transactions (4 AM–8 AM) have higher fraud rates.
- High IP risk scores strongly predict fraud.
- New accounts (<100 days) are more susceptible to fraud.

---

## 📦 Project Highlights

- Data cleaning & preprocessing
- Feature engineering
- Exploratory Data Analysis
- Fraud imbalance handling
- Four machine learning models evaluated
- Hyperparameter tuning
- SHAP explainability
- Business recommendations

---

## 🚀 Results

- 🎯 100% Precision
- 🎯 92% Recall
- 🎯 Explainable AI using SHAP
- 🎯 Business-ready fraud detection insights
