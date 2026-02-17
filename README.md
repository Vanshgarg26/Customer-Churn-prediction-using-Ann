# 📊 Customer Churn Prediction

This project predicts whether telecom customers are likely to leave a service using machine learning and deep learning models.

---

## 📌 Problem Statement

Customer churn leads to significant revenue loss for telecom companies.  
The goal of this project is to identify customers at risk of leaving so businesses can take preventive actions.

---

## 📁 Dataset

Telco Customer Churn Dataset  
Contains information about 7,000+ customers, including:

- tenure
- contract type
- internet service
- payment method
- monthly charges
- customer demographics

Dataset Source:  
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

---

## ⚙️ Technologies Used

- Python
- Pandas & NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- Matplotlib & Seaborn

---

## 🔍 Data Preprocessing

✔ Converted `TotalCharges` to numeric  
✔ Removed missing values  
✔ Encoded categorical variables using ColumnTransformer  
✔ Feature scaling using StandardScaler  

---

## 🤖 Models Implemented

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier
- Artificial Neural Network (ANN)

---

## 📈 Model Performance

| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~80% |
| Random Forest | ~85% |
| XGBoost | ~87% ⭐ |
| ANN | ~84% |

XGBoost achieved the best performance on this dataset.

---

## 📊 Key Insights

✔ Month-to-month contracts have higher churn rates  
✔ Customers with high monthly charges are more likely to leave  
✔ New customers churn more frequently  
✔ Fiber optic internet users show increased churn risk  

---

## 📉 Visualizations Included

- Churn distribution
- Contract type vs churn
- Monthly charges vs churn
- Feature importance
- ROC curve

---

## 💼 Business Impact

This model helps telecom companies:

✔ identify at-risk customers  
✔ improve retention strategies  
✔ reduce revenue loss  
✔ enhance customer satisfaction  

---

## 🚀 How to Run This Project

### 1️⃣ Install dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn xgboost tensorflow

