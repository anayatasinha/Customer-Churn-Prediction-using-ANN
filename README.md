# 💳 Credit Card Customer Churn Prediction

A Machine Learning project that predicts whether a bank customer is likely to **churn (leave)** or **stay** based on their demographic, financial, and banking-related information.

## 📌 Project Overview

This project includes:

- Exploratory Data Analysis (EDA)
- Data preprocessing & feature encoding
- Feature scaling using StandardScaler
- Artificial Neural Network (ANN) model
- Model evaluation and visualization

## 📊 Features

The model uses features such as:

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

**Target:** `Exited`

- `0` → Customer stayed
- `1` → Customer churned

## 🤖 Model

**Artificial Neural Network (ANN)**

- Activation: ReLU & Sigmoid
- Optimizer: Adam
- Loss: Binary Crossentropy
- Metric: Accuracy

## 📈 Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

## 🛠️ Tech Stack

`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Seaborn` • `Scikit-learn` • `TensorFlow/Keras`

## 📂 Project Structure

```text
Credit-Card-Churn-Prediction/
│
├── Credit_Card_Churn_Prediction.ipynb
├── README.md
└── requirements.txt
