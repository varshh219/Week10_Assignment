# Customer Churn Prediction using Machine Learning

## Overview
Customer churn prediction is an important task for businesses that rely on long-term customer relationships. This project aims to predict whether a customer is likely to churn based on historical data. By identifying customers at risk, businesses can take preventive measures to improve retention.

This project implements a complete machine learning workflow including data preprocessing, feature engineering, model building, and evaluation.

---

## Objectives
- Analyze customer data to understand churn patterns  
- Perform data preprocessing (encoding, scaling, outlier detection)  
- Create meaningful features to improve prediction  
- Build a machine learning model for churn prediction  
- Evaluate model performance using appropriate metrics  
- Develop a complete preprocessing pipeline  

---

## Project Structure

customer-churn-prediction/
│
├── churn_prediction_pipeline.ipynb  
├── churn_data.csv  
├── preprocessing_report.md  
├── feature_engineering_documentation.md  
├── requirements.txt  
├── README.md  
└── screenshots/  

---

## Tech Stack
- Python  
- pandas, numpy  
- scikit-learn  
- matplotlib, seaborn  

---

## Workflow

### Data Exploration
- Checked dataset structure and data types  
- Identified categorical and numerical features  
- Observed class imbalance  

### Data Preprocessing
- Removed CustomerID column  
- Applied encoding:
  - Binary Encoding (PaperlessBilling)  
  - Ordinal Encoding (Contract)  
  - One-Hot Encoding (PaymentMethod, TenureGroup)  
- Applied StandardScaler to numerical features  
- Checked outliers using IQR and Z-score  

### Feature Engineering
Created new features:
- CLV (Customer Lifetime Value)  
- AvgMonthlySpend  
- TenureGroup  
- PaymentEfficiency  
- HighValue  
- ChargeRatio  

### Model Building
- Used Random Forest Classifier  
- Built preprocessing pipeline using ColumnTransformer and Pipeline  
- Prevented data leakage  

### Model Evaluation
- Accuracy  
- Precision, Recall, F1-score  
- Confusion Matrix  

---

## Key Insights
- Customers with lower tenure are more likely to churn  
- Higher monthly charges increase churn probability  
- Contract type plays a significant role  
- Engineered features improved model performance  

---

## Requirements
Install dependencies using:

pip install -r requirements.txt

---

## Conclusion
The model successfully predicts customer churn and provides useful insights into customer behavior. This can help businesses take proactive actions to reduce churn and improve retention.

---

## Future Enhancements
- Apply SMOTE for class imbalance  
- Try advanced models like XGBoost  
- Deploy using Flask or Streamlit  