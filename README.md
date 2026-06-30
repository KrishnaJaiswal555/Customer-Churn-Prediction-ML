# Customer Churn Prediction using Machine Learning

## Project Overview

This project predicts whether a telecom customer is likely to churn (leave the service) using machine learning techniques. The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and visualization.

---

## Business Problem

Customer churn is one of the biggest challenges faced by telecom companies. Predicting customers who are likely to leave helps businesses take proactive measures to improve customer retention.

---

## Dataset

- Dataset: Telco Customer Churn Dataset
- Source: Kaggle
- Records: 7,043 customers
- Features: Customer demographics, services, billing information, tenure, and churn status.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Train-Test Split
6. Logistic Regression Model
7. Model Evaluation
8. Feature Importance
9. Model Saving

---

## Exploratory Data Analysis

The following visualizations were created:

- Customer Churn Distribution
- Gender Distribution
- Contract Type vs Churn
- Internet Service vs Churn
- Payment Method vs Churn
- Monthly Charges Distribution
- Customer Tenure Distribution
- Monthly Charges Box Plot
- Customer Tenure Box Plot
- Scatter Plot (Monthly Charges vs Tenure)
- Correlation Heatmap

---

## Machine Learning Model

Model Used:

- Logistic Regression

Evaluation Metrics:

- Accuracy Score
- Confusion Matrix
- Classification Report
- ROC Curve (optional)
- Feature Importance (Random Forest)

---

## Results

- Model Accuracy: **78.5%**
- Customers with month-to-month contracts were more likely to churn.
- Customers with higher monthly charges showed a higher churn rate.
- Long-term customers were less likely to churn.

---

## Project Structure

```
Customer-Churn-Prediction-ML/
│
├── data/
├── notebooks/
├── models/
├── screenshots/
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/KrishnaJaiswal555/Customer-Churn-Prediction-ML.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Future Improvements

- Train additional machine learning models
- Hyperparameter tuning
- Streamlit web application
- Model deployment
- Real-time prediction API

---

## Author

**Krishna Jaiswal**

B.Tech Computer Science Engineering (2026)

Interested in:
- Data Science
- Machine Learning
- Data Analytics
- Generative AI