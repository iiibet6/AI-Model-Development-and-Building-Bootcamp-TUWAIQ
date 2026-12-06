
# Customer Spending Classification

## 1. Project Overview

This project aims to classify customers based on whether they will be high spenders in October 2026, using their historical purchasing behavior from June to September 2026.

Seven supervised classification algorithms are implemented and compared to identify the best-performing model.

## 2. Problem Statement

Will a customer be classified as a high spender in October?

**Target Variable:** `high_spender`

The target is defined using a fixed spending threshold:

- `1`: High Spender — October net spending is greater than or equal to SAR 250.
- `0`: Not High Spender — October net spending is below SAR 250.

## 3. Dataset Description

The project uses two datasets:

- **Customer Profiles:** Customer demographic and profile information.
- **Customer Transactions:** Historical customer purchasing transactions.

Dataset overview:

| Dataset | Records | Columns |
|---|---:|---:|
| Customer Profiles | 420 | 11 |
| Customer Transactions | 4,887 | 13 |

- Unique transaction IDs: 4,861
- Duplicate transaction ID groups: 26
- Customers with complete October targets: 401
- Final modeling sample after feature preparation: 320 customers

## 4. Data Preprocessing

The preprocessing workflow includes:

- Data understanding and quality assessment.
- Normalizing categorical labels.
- Handling inconsistent values.
- Parsing transaction dates.
- Identifying duplicate transaction IDs.
- Handling invalid financial values.
- Treating cancelled transactions as zero spending.
- Preserving uncertain transaction amounts as unknown rather than inventing values.

### Net Spending Formula

`Net Amount = Item Subtotal - Discount + Shipping Fee - Refund Amount`

## 5. Feature Engineering

Nine historical customer features were initially created:

1. `recency_days`
2. `frequency`
3. `monetary`
4. `total_quantity`
5. `promo_rate`
6. `return_rate`
7. `category_diversity`
8. `september_spend`
9. `unknown_amount_count`

After correlation and VIF analysis, two overlapping features were removed:

- `total_quantity`
- `category_diversity`

### Final Seven Features

- `recency_days`
- `frequency`
- `monetary`
- `promo_rate`
- `return_rate`
- `september_spend`
- `unknown_amount_count`

All model inputs are derived from historical transactions between June and September 2026. October data is used only to construct the target variable.

## 6. Classification Algorithms

Seven supervised classification algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- Support Vector Classifier (SVC)
- Gaussian Naive Bayes

## 7. Model Optimization

The following techniques were used:

- Train/Test Split
- Stratified K-Fold Cross-Validation (5 folds)
- GridSearchCV
- Hyperparameter Optimization
- Pipeline-based preprocessing
- Feature Scaling where required

**Primary Model Selection Metric:** F1-Score.

## 8. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

### Model Comparison

| Model | CV F1 | Accuracy | Precision | Recall | Test F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Decision Tree | 0.662 | 0.679 | 0.660 | 0.814 | 0.729 | 0.732 |
| Gradient Boosting | 0.642 | 0.704 | 0.757 | 0.651 | 0.700 | 0.781 |
| Random Forest | 0.636 | 0.691 | 0.737 | 0.651 | 0.691 | 0.774 |
| KNN | 0.626 | 0.679 | 0.758 | 0.581 | 0.658 | 0.697 |
| Logistic Regression | 0.623 | 0.679 | 0.730 | 0.628 | 0.675 | 0.753 |
| SVC | 0.592 | 0.679 | 0.758 | 0.581 | 0.658 | 0.736 |
| Gaussian Naive Bayes | 0.538 | 0.667 | 0.767 | 0.535 | 0.630 | 0.737 |

## 9. Best Performing Model

**Decision Tree Classifier**

The Decision Tree Classifier achieved the highest five-fold cross-validation F1-score among the seven evaluated models.

| Metric | Result |
|---|---:|
| CV F1-Score | 0.662 |
| Test Accuracy | 67.90% |
| Test Precision | 66.04% |
| Test Recall | 81.40% |
| Test F1-Score | 72.92% |
| Test ROC-AUC | 0.732 |

### Results Interpretation

The Decision Tree achieved the highest cross-validation F1-score and test F1-score.

Its recall of 81.40% indicates that it successfully identified a large proportion of actual high-spending customers.

Gradient Boosting achieved the highest test ROC-AUC of 0.781, indicating stronger overall ranking ability across classification thresholds.

The Decision Tree was selected based on the predefined model-selection criterion: highest cross-validation F1-score.

## 10. Limitations

- The classification threshold of SAR 250 is a fixed project definition.
- The final modeling sample is limited to 320 customers.
- Results are based on one October holdout period.
- Future customer spending patterns may differ from the observed period.
- Further validation on additional months is recommended.

## 11. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 12. Project Files

- `Customer_Spending_Classification.ipynb` — Complete implementation, feature engineering, model training, hyperparameter tuning, and evaluation.
- Customer Profiles Dataset.
- Customer Transactions Dataset.

## 13. Conclusion

This project demonstrates the application and comparison of seven supervised classification algorithms for identifying high-spending customers.

The Decision Tree Classifier achieved the highest cross-validation F1-score and was selected as the best model based on the chosen evaluation criterion.

---

**Project Type:** Supervised Machine Learning — Classification  
**Target:** High-Spending Customer Prediction  
**Threshold:** SAR 250
