# 🏠 California Housing Price Prediction

This project focuses on predicting house prices in California using **Linear Regression and its regularized variants**.  
The main objective is to understand the limitations of linear models and when it becomes necessary to move to more complex algorithms.

---

## 📌 Project Objectives

- Build a baseline regression model for house price prediction  
- Apply proper **data preprocessing** (imputation, scaling, encoding)  
- Use **regularization techniques** (ElasticNet)  
- Evaluate models using appropriate **regression metrics**  
- Analyze **residuals** and model assumptions  
- Understand when Linear Regression reaches its performance limit  

---

## 📊 Dataset

- **Source**: California Housing Dataset  
- **Target Variable**: `median_house_value`  
- **Features**:
  - Numerical: latitude, longitude, population, households, median_income, etc.
  - Categorical: ocean_proximity  

Special note:  
The target variable is **capped at $500,000**, which affects model performance and residual distribution.

---

## 🛠️ Preprocessing Pipeline

Implemented using `sklearn.pipeline` and `ColumnTransformer`:

- **Numerical features**
  - Median imputation
  - Standardization (StandardScaler)
- **Categorical features**
  - One-hot encoding (`drop='first'`)
- End-to-end pipeline to avoid data leakage

---

## 🤖 Models Used

- Linear Regression (baseline)
- ElasticNet (L1 + L2)
- Linear Regression with **log-transformed target**

---

## 📈 Evaluation Metrics

Since this is a **regression problem**, the following metrics were used:

- **R² (Coefficient of Determination)**
- **MSE (Mean Squared Error)**
- **RMSE (Root Mean Squared Error)**

---

## ✅ Results Summary

| Model | R² (Test) | RMSE |
|-----|----------|------|
| Linear Regression | ~0.64 | ~70,000 |
| ElasticNet | ~0.64 | ~70,000 |
| ElasticNet + log(y) | ~0.65 | ~0.34 (log-scale) |

Key observation:
- Regularization improves stability but **does not significantly increase R²**
- Linear models reach a natural performance ceiling on this dataset

---

## 🔍 Residual Analysis

- Residuals are centered around zero
- Distribution is approximately normal
- Long right tail caused by capped house prices
- Confirms that model assumptions are mostly satisfied

---

## 🧠 Key Learnings

- Linear Regression is excellent as a **baseline and interpretability tool**
- Regularization helps with multicollinearity and stability
- Feature scaling is critical when using L1/L2 penalties
- Log-transforming the target can improve residual behavior
- To significantly improve R², **non-linear models are required**

---

## 📦 Tech Stack

- Python
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn


---


