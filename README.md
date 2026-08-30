# 💳 Credit Card Customer Churn Prediction

>  💻 **This project was developed and executed on Kaggle Notebook.**

This project predicts whether a bank customer is likely to **churn (leave)** or **stay** based on their demographic, financial, and banking-related information.

## 📌 Overview

Customer churn is an important challenge for banks. This project analyzes customer data, performs exploratory data analysis, preprocesses the data, and builds an Artificial Neural Network (ANN) to predict customer churn.

## 🔍 Key Steps

- Exploratory Data Analysis (EDA)
- Data preprocessing
- Categorical feature encoding
- Feature scaling
- Artificial Neural Network (ANN) model
- Model evaluation and visualization

## 📊 Dataset

The dataset contains customer information such as:

- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Credit Card Status
- Active Membership
- Estimated Salary

**Target Variable:** `Exited`

- `0` → Customer stayed
- `1` → Customer churned

## 🤖 Model

**Artificial Neural Network (ANN)**

- Activation: ReLU & Sigmoid
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metric: Accuracy

Training and validation **loss and accuracy curves** are also used to visualize model performance.

## 🛠️ Technologies

`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Seaborn` • `Scikit-learn` • `TensorFlow/Keras` • `Kaggle`
