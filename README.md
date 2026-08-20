# Non-Invasive Diabetes Detection

## 📌 Project Overview

This project is a Machine Learning-based Non-Invasive Diabetes Detection System. The objective is to predict whether a person is non-diabetic, prediabetic, or diabetic using health and lifestyle indicators without requiring invasive blood tests.

## 📊 Dataset

The project uses the Diabetes Health Indicators dataset from Kaggle containing more than 253,000 records.

The target variable is `Diabetes_012`:

- 0 → Non-diabetic
- 1 → Prediabetic
- 2 → Diabetic

## 🔍 Features Used

The final model uses 10 health and lifestyle features:

- HighBP
- HighChol
- BMI
- Smoker
- Stroke
- HeartDiseaseorAttack
- PhysActivity
- GenHlth
- Sex
- Age

## 🧹 Data Processing

The project includes:

- Data cleaning
- Missing-value checking
- Duplicate checking
- Feature selection
- Exploratory Data Analysis
- Train-test split
- Feature scaling using StandardScaler
- Handling class imbalance using SMOTE

## 📈 Exploratory Data Analysis

EDA was performed using:

- Histograms
- Count plots
- Box plots
- Correlation heatmaps
- Distribution analysis

The analysis showed that the dataset was highly imbalanced, with the majority of observations belonging to the non-diabetic class.

## 🤖 Machine Learning Models

The following algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- K-Means Clustering for exploratory analysis

## 📏 Model Evaluation

The classification models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

Random Forest achieved approximately 84% accuracy on the test data.

## 🌐 Web Application

The trained model was deployed using Flask.

The web application allows users to enter their health and lifestyle information and receive a diabetes prediction.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Flask
- Jupyter Notebook
- VS Code
