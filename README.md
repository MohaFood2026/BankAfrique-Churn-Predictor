# 🏦 BankAfrique Customer Churn Predictor

> **Predicting which bank customers are likely to leave — before they do.**

A full end-to-end machine learning project that analyses customer data from BankAfrique (Eastern Province) to identify churn risk, uncover actionable business insights, and deliver a predictive model with 87% accuracy and 0.88 AUC-ROC.

---

## 📌 Project Overview

Customer churn is one of the most costly challenges in banking. This project builds a supervised machine learning pipeline that:

- Analyses **10,000 customer records** across demographics, financial behaviour, and engagement
- Identifies the key drivers of churn through exploratory data analysis and statistical insights
- Trains and compares **5 machine learning models**
- Segments customers into risk tiers (Very Low → Very High) for targeted retention action
- Delivers both a **technical report** and a **plain-English executive summary**

**Best Model: Gradient Boosting — 87% Accuracy | 0.88 AUC-ROC**

---

## 📂 Project Structure

```
BankAfrique-Churn-Predictor/
│
├── BankAfrique_Churn_Analysis.ipynb   # Main notebook (full pipeline)
├── BankAfrique.csv                    # Dataset (10,000 customer records)
├── README.md
└── outputs/                           # Generated charts and figures
    ├── fig_01_churn_distribution.png
    ├── fig_02_univariate_numerical.png
    ├── ...
    └── fig_16_risk_segmentation.png
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/BankAfrique-Churn-Predictor.git
cd BankAfrique-Churn-Predictor
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Launch the notebook

```bash
jupyter notebook BankAfrique_Churn_Analysis.ipynb
```

> **Note:** Make sure `BankAfrique.csv` is in the same folder as the notebook before running.

---

## 🔍 What's Inside the Notebook

| Section | What It Does |
|---|---|
| 1. Environment Setup | Imports libraries and sets visual themes |
| 2. Data Loading & First Look | Loads dataset, checks shape, missing values, and class balance |
| 3. Exploratory Data Analysis | Univariate and bivariate analysis across all features |
| 4. Advanced EDA & Statistical Insights | Correlation heatmap, age analysis, geography/gender deep-dives |
| 5. Business Insights & Key Findings | Plain-language summary of the most important patterns found |
| 6. Data Preprocessing & Feature Engineering | Encoding, scaling, and 4 new interaction features |
| 7. Model Building | Trains 5 ML models with class imbalance handling |
| 8. Model Evaluation & Comparison | AUC-ROC, F1-score, ROC curves, confusion matrices |
| 9. Best Model Deep-Dive | Gradient Boosting feature importance and risk segmentation |
| 10. Technical Report | Full methodology write-up for data science audience |
| 11. Executive Summary | Plain-English findings for business stakeholders |
| 12. Recommendations & Next Steps | Production roadmap and future improvements |

---

## 📊 Key Findings

- **Age is the strongest predictor** — customers aged 46–55 churn at nearly double the average rate
- **Inactive members are twice as likely to leave** — engagement is the clearest early warning sign
- **Customers with 3–4 products churn more**, not less — likely a sign of over-selling or dissatisfaction
- **Tanzania shows higher churn** than Kenya — may reflect service quality or competitive gaps
- **Female customers churn at a higher rate** across all regions

---

## 🤖 Models Trained

| Model | Accuracy | AUC-ROC |
|---|---|---|
| Logistic Regression | ~75% | ~0.79 |
| Decision Tree | ~80% | ~0.84 |
| Support Vector Machine | ~83% | ~0.85 |
| Random Forest | ~85% | ~0.87 |
| **Gradient Boosting** ✅ | **~87%** | **~0.88** |

All models used `class_weight='balanced'` to handle the 80/20 class imbalance. Evaluation includes 5-fold cross-validation.

---

## 🛠️ Tech Stack

- **Python 3.x**
- **pandas** — data manipulation
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — data visualisation
- **scikit-learn** — machine learning models and preprocessing

---

## 🗺️ Recommended Next Steps

If you want to take this project further:

1. **SHAP values** — explain individual predictions (`pip install shap`)
2. **XGBoost / LightGBM** — faster and typically stronger boosting models
3. **Hyperparameter tuning** — grid search or Bayesian optimisation
4. **SMOTE** — oversample the minority class as an alternative to class weighting
5. **REST API deployment** — serve the model via Flask or FastAPI for CRM integration
6. **Survival analysis** — predict *when* a customer will churn, not just *if*

---

## 👤 Author

**Data Science Team — BankAfrique, Eastern Province**
Built as a supervised machine learning project (2025)

---

## 📄 License

This project is for educational and analytical purposes. Dataset is proprietary to BankAfrique.
