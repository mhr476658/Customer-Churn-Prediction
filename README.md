# Customer Churn Prediction

## Project Overview
Customer churn prediction is a machine learning project that identifies customers who are likely to stop using a service. Businesses use churn prediction models to improve customer retention and reduce revenue loss.

This project builds a classification model using Python and machine learning techniques to predict whether a customer will leave a telecom service.

---

## Dataset Source
Dataset: Telco Customer Churn Dataset  
Platform: Kaggle

Link: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Dataset Information:
- Total Records: 7043
- Features: 21
- Target Variable: Churn

Target Column:
- 0 → Customer stays
- 1 → Customer leaves

---

## Technologies Used

Programming Language:
- Python

Libraries:
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

Tools:
- google colab

---

## Machine Learning Model Used

The following machine learning model was implemented:

Logistic Regression

The model was trained using the Scikit-learn library to classify customers based on their likelihood of churning.

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Feature Engineering
6. Model Training
7. Model Evaluation
8. Prediction

---

## Evaluation Metrics

The model performance was evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1 Score

## Project Structure
Customer-Churn-Prediction
│
├── dataset
│ └── Telco-Customer-Churn.csv
│
├── notebook
│ └── churn_prediction.ipynb
│
├── src
│ └── model.py
│
├── README.md
└── requirements.txt
