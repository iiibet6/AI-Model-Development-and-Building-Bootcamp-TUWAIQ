# Customer Spending Prediction — Regression

## 1. Project Overview

This project aims to predict the amount of money each customer will spend in October 2026 based on their historical purchasing behavior.

The project applies and compares six supervised regression algorithms to identify the most suitable model for predicting customer spending.

## 2. Problem Statement

How much will each customer spend in October based on their previous purchasing behavior?

**Target Variable:** `october_net_spend`

The target represents the customer's total net spending during October, measured in SAR.

## 3. Dataset Description

The project uses two datasets:

- Customer Profiles: Contains customer demographic and profile information.
- Customer Transactions: Contains historical purchasing records.

Dataset overview:
- Customer Profiles: 420 records.
- Customer Transactions: 4,887 records.
- Final modeling sample: 401 customers.

## 4. Data Preprocessing

The preprocessing workflow includes:

- Data understanding and quality assessment.
- Handling duplicate transactions.
- Cleaning inconsistent and invalid values.
- Handling missing values.
- Validating transaction records.
- Calculating net transaction spending.

Net Spending Formula:

`Net Amount = Item Subtotal - Discount + Shipping Fee - Refund Amount`

Cancelled transactions contribute zero to spending.

## 5. Feature Engineering

Nine historical customer features were initially created.

After correlation and VIF analysis, two overlapping features were removed.

The final seven features are:

1. `recency_days`
2. `frequency`
3. `monetary`
4. `promo_rate`
5. `return_rate`
6. `september_spend`
7. `unknown_amount_count`

All model features are derived from historical transactions between June and September 2026.

## 6. Regression Algorithms

Six regression algorithms were implemented and compared:

- Linear Regression
- K-Nearest Neighbors Regressor
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regressor (SVR)

## 7. Model Optimization

- Train/Test Split
- K-Fold Cross-Validation (5 folds)
- GridSearchCV
- Hyperparameter Optimization
- Pipeline-based preprocessing

**Primary Model Selection Metric:** Mean Absolute Error (MAE).

## 8. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### Best Performing Model

**Support Vector Regression (SVR)**

| Metric | Result |
|---|---:|
| Cross-Validation MAE | 244.72 SAR |
| Test MAE | 216.50 SAR |
| Test RMSE | 312.64 SAR |
| Test R² | 0.207 |

SVR achieved the lowest cross-validation MAE among the six evaluated models.

## 9. Results Interpretation

The selected SVR model achieved a test MAE of 216.50 SAR, meaning that its predictions differed from actual recorded spending by approximately 216.50 SAR on average.

The R² score of 0.207 indicates that the model explains a limited proportion of the variation in customer spending.

Although SVR performed best among the tested models, its predictive performance leaves room for improvement.

## 10. Limitations

- The analysis uses one October holdout period.
- Historical purchasing behavior may not fully explain future spending.
- The available customer features may not capture all factors affecting purchasing decisions.
- Further validation on future months is recommended.

## 11. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 12. Project Files

- `Customer_Spending_Regression_Final.ipynb` — Complete implementation, model training, tuning, and evaluation.
- Customer Profiles Dataset.
- Customer Transactions Dataset.

## 13. Conclusion

This project demonstrates the application of supervised regression algorithms to customer spending prediction.

Six models were trained and compared using consistent evaluation procedures. SVR achieved the lowest cross-validation MAE and was selected as the best-performing model under the chosen evaluation criterion.

---

**Project Type:** Supervised Machine Learning — Regression  
**Target:** October Customer Net Spending (SAR)
