# Preprocessing Report

Data preprocessing is a critical step in preparing the dataset for machine learning. In this project, several preprocessing techniques were applied to clean and transform the data for effective model training.

---

## 1. Data Cleaning

- Checked for missing values in the dataset
- No missing values were found
- Verified duplicate records and ensured data consistency
- Removed the 'CustomerID' column as it is an identifier and does not contribute to prediction

---

## 2. Encoding Techniques

Different encoding methods were applied based on the type of categorical data:

### Binary Encoding
- Applied to 'PaperlessBilling'
- Converted Yes → 1 and No → 0

### Ordinal Encoding
- Applied to 'Contract'
- Mapping used:
  - Month-to-month → 0
  - One year → 1
  - Two year → 2

### One-Hot Encoding
- Applied to:
  - PaymentMethod
  - TenureGroup
- Converted categorical values into multiple binary columns

---

## 3. Feature Scaling

- Applied StandardScaler to continuous numerical features:
  - Tenure
  - MonthlyCharges
  - TotalCharges
  - CLV
  - AvgMonthlySpend
  - PaymentEfficiency
  - ChargeRatio

- Binary and one-hot encoded features were not scaled

---

## 4. Outlier Detection

- Used two methods:
  - Interquartile Range (IQR)
  - Z-score method

- Observations:
  - No significant outliers were detected
  - Dataset was retained without removing any records

---

## 5. Feature Engineering

- Created new features to improve model performance:
  - CLV
  - AvgMonthlySpend
  - TenureGroup
  - PaymentEfficiency
  - HighValue
  - ChargeRatio

---

## 6. Feature Selection

- Used correlation analysis to identify relationships between features
- Removed redundant features where necessary
- Selected relevant features for model training

---

## 7. Pipeline Preparation

- Built a preprocessing pipeline using ColumnTransformer
- Applied scaling to numerical features
- Passed other features without transformation
- Ensured no data leakage during model training

---

## Conclusion

The preprocessing steps ensured that the dataset was clean, well-structured, and suitable for machine learning. Proper encoding, scaling, and feature engineering significantly improved the model's ability to learn meaningful patterns and predict customer churn effectively.