# Customer Churn Prediction

## 📌 Project Overview

This project aims to predict whether a customer will leave the company (churn) based on their behavior and service usage.

## 🎯 Objective

To build a machine learning model that can identify customers at risk of churn and help businesses improve retention.

## 📊 Dataset

* Telco Customer Churn Dataset
* Contains customer demographics, services, and billing information

## 🔍 Key Insights

* Customers with low tenure are more likely to churn
* Higher monthly charges increase churn probability
* Month-to-month contracts have the highest churn rate
* Gender has no significant impact on churn

## ⚙️ Data Preprocessing

* Handled hidden missing values in `TotalCharges`
* Removed irrelevant column `customerID`
* Converted categorical variables using one-hot encoding

## 🤖 Model Used

* Logistic Regression

## 📈 Model Performance

* Accuracy: ~78%
* The model performs well for non-churn customers
* Struggles to detect churn customers due to class imbalance

## ⚠️ Limitations

* Class imbalance affects churn prediction
* Only basic model used

## 🚀 Future Improvements

* Use SMOTE for class balancing
* Try advanced models (Random Forest, XGBoost)
* Hyperparameter tuning

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
