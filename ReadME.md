# Customer Churn Prediction 📉

This project predicts whether a customer is likely to churn using Machine Learning techniques.  
It is based on the Telco Customer Churn dataset and handles class imbalance, feature encoding, and model evaluation.

---

## 📌 Project Overview
Customer churn prediction helps businesses retain customers by identifying users who are likely to leave the service.

This project:
- Performs data cleaning & preprocessing
- Handles class imbalance using SMOTE
- Trains multiple ML models
- Selects the best-performing model
- Saves the trained model for real-time predictions

---

## 🛠 Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Seaborn & Matplotlib
- Pickle / Joblib

---

## 📂 Dataset
**Telco Customer Churn Dataset**
- Customer demographics
- Subscription details
- Billing information
- Churn label (Yes / No)

---

## 🔍 Key Steps
1. Data Cleaning (handling missing values & type conversion)
2. Exploratory Data Analysis (EDA)
3. Label Encoding of categorical features
4. Handling class imbalance using **SMOTE**
5. Model training:
   - Decision Tree
   - Random Forest
   - XGBoost
6. Model evaluation using:
   - Accuracy
   - Confusion Matrix
   - Classification Report
7. Model persistence using Pickle & Joblib

---

## 🏆 Best Model
**Random Forest Classifier**
- Selected based on cross-validation accuracy
- Saved for future predictions

---

## ▶️ How to Run the Project

```bash
pip install -r requirements.txt
python churn_prediction.py
