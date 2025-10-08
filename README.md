# Workforce Attrition Prediction

## 📊 Overview
This project applies **data science and machine learning** to predict **employee attrition** and uncover the key drivers of turnover within an organization.

Using the open-source **IBM HR Analytics Employee Attrition & Performance** dataset, the goal is to:
- Identify employees at risk of leaving.
- Quantify the impact of job, compensation, and satisfaction factors.
- Provide explainable insights to support HR and business leaders in workforce planning.

This repository demonstrates **end-to-end model development**, from data ingestion and preprocessing to model interpretability, fairness analysis, and deployment via a Streamlit app.

---

## 🎯 Business Objective
Employee turnover is a costly challenge for organizations.  
By predicting attrition risk, HR teams can:
- Design targeted retention programs.
- Improve workforce stability.
- Reduce hiring and training costs.

**Key KPI:** Precision@Top10% (accuracy of identifying high-risk employees).

---

## 🧩 Dataset
**Dataset:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

- 📦 **Rows:** 1,470 employees  
- 🧾 **Columns:** 35 features  
- 🧠 **Target:** `Attrition` (Yes/No → converted to 1/0)
- 🕵️ **License:** Public dataset available for educational and non-commercial use via Kaggle.

### ⚙️ Download Instructions
1. Create a free Kaggle account.  
2. Install Kaggle CLI and run:
   ```bash
   pip install kaggle
   kaggle datasets download -d pavansubhasht/ibm-hr-analytics-attrition-dataset
   unzip ibm-hr-analytics-attrition-dataset.zip -d data/raw/
