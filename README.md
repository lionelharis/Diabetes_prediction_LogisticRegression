# 🩺 Diabetes Prediction using Logistic Regression

## 📌 Project Overview

This project aims to predict whether a patient has diabetes using medical attributes such as glucose level, blood pressure, BMI, insulin level, age, and other health indicators. A Logistic Regression model is built to classify patients into diabetic and non-diabetic categories.

The project demonstrates an end-to-end machine learning workflow, including data preprocessing, exploratory data analysis, feature scaling, model training, evaluation, and visualization.

---

## 🎯 Problem Statement

Early detection of diabetes can help healthcare professionals provide timely treatment and reduce complications. The objective of this project is to build a machine learning model that can predict the likelihood of diabetes based on patient health data.

---

## 📂 Dataset Information

**Dataset:** Pima Indians Diabetes Dataset

### Features

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

### Target Variable

* **0** → No Diabetes
* **1** → Diabetes

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Streamlit (Optional Deployment)

---

## 🔄 Project Workflow

Data Collection
↓
Exploratory Data Analysis (EDA)
↓
Data Cleaning and Missing Value Handling
↓
Feature Scaling using StandardScaler
↓
Train-Test Split
↓
Logistic Regression Model Training
↓
Prediction on Unseen Data
↓
Model Evaluation
↓
Visualization and Business Insights

---

## 📊 Exploratory Data Analysis

The dataset was analyzed to understand:

* Data dimensions and structure
* Missing values and invalid entries
* Distribution of diabetic and non-diabetic patients
* Relationships between features and the target variable
* Correlation among medical attributes

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

* Replaced impossible zero values in:

  * Glucose
  * BloodPressure
  * SkinThickness
  * Insulin
  * BMI

* Filled missing values using median imputation.

* Applied feature scaling using StandardScaler to normalize feature ranges for Logistic Regression.

---

## 🤖 Model Development

### Algorithm Used

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for binary classification problems. It estimates the probability that a patient belongs to one of two classes:

* No Diabetes (0)
* Diabetes (1)

---

## 📈 Model Evaluation

### Accuracy

**75%**

### Classification Report

#### Class 0 – No Diabetes

* Precision: 80%
* Recall: 83%
* F1-Score: 81%

#### Class 1 – Diabetes

* Precision: 67%
* Recall: 62%
* F1-Score: 64%

---

## 📊 Visualizations Included

* Outcome Distribution Plot
* Correlation Heatmap
* Confusion Matrix Heatmap
* Actual vs Predicted Distribution
* Logistic Regression Feature Importance Plot

---

## 🔍 Key Insights

* Glucose was one of the most influential features for predicting diabetes.
* BMI and Age also contributed significantly to the prediction.
* The model achieved an overall accuracy of 75%.
* The model successfully identified most non-diabetic patients.
* The recall for diabetic patients was 62%, indicating that some diabetic cases were missed and further optimization is possible.

---

## 🚀 Future Improvements

* Hyperparameter Tuning
* Threshold Optimization
* Class Balancing Techniques
* Random Forest Classifier
* XGBoost Classifier
* Streamlit Web Application Deployment
* Model Monitoring and Retraining Pipeline

---

## 💡 Conclusion

This project demonstrates an end-to-end machine learning pipeline for disease prediction using Logistic Regression. The model achieved promising results and provides valuable insights into the factors influencing diabetes. The project also highlights the importance of data preprocessing, feature scaling, evaluation metrics, and model interpretation in building real-world machine learning applications.

---

**Author:** Lionel Leo
**Degree:** B.Tech – Artificial Intelligence and Data Science
**Year:** 2026

