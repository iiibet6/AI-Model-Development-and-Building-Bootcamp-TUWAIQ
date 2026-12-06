# Heart Disease — Exploratory Data Analysis (EDA)

## 1. Project Overview

This project presents an Exploratory Data Analysis (EDA) of a Heart Disease dataset. The goal is to investigate data quality, explore relationships between medical attributes, identify meaningful patterns, and generate evidence-based insights.

This is a descriptive analysis project, not a medical diagnostic or predictive system.

## 2. Dataset Description

- **Source:** [Kaggle – Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- **Original Records:** 1,025
- **Original Columns:** 14
- **Input Features:** 13
- **Target:** 1

Target variable:
- `0`: No Heart Disease
- `1`: Heart Disease

## 3. Project Workflow

### 3.1 Data Understanding
- Dataset structure and dimensions
- Data types and feature descriptions
- Descriptive statistics
- Initial observations

### 3.2 Data Quality Assessment
- Missing values inspection
- Duplicate detection
- Data type validation
- Invalid categorical values identification
- Inconsistent category checks
- Outlier detection using the IQR method
- Class distribution analysis

### 3.3 Data Preprocessing
- Removed 723 duplicate records, retaining 302 unique records.
- Identified invalid categorical codes (`ca = 4` and `thal = 0`).
- Converted invalid codes into missing values.
- Imputed `ca` using the median.
- Imputed `thal` using the mode.
- Retained numerical outliers after reviewing their potential validity.

### 3.4 Exploratory Data Analysis
- Univariate analysis
- Bivariate analysis
- Numerical and categorical distributions
- Correlation analysis
- Group-based comparisons
- Target-based analysis

### 3.5 Data Visualization
- Histograms
- Box plots
- Count plots
- Scatter plots
- Correlation heatmaps

### 3.6 Feature Engineering

**Numerical Transformations**
- Applied logarithmic transformation to `chol`.
- Applied `log1p` transformation to `oldpeak`.

**Categorical Encoding**
- Applied One-Hot Encoding to `cp`, `restecg`, `slope`, and `thal`.

**New Feature Creation**
- `st_exang_flag`: Combines elevated ST depression (`oldpeak > 2`) with exercise-induced angina (`exang = 1`).
- `ex_abn_count`: Counts exercise-related abnormal indicators using `exang` and `oldpeak > 1`.

Additional candidate features were explored and evaluated before deciding whether to retain them.

## 4. Key Findings

The analysis produced 10 evidence-based insights, including:

- Chest pain categories showed substantial differences in target rates.
- Exercise-induced angina showed different target distributions.
- Age distributions varied between target groups.
- Differences were observed between male and female records.
- Maximum heart rate showed different patterns across target groups.
- ST depression values varied between target groups.
- Major vessel categories showed different target rates.
- Thal categories showed substantial differences in target distribution.
- ST slope categories showed distinct associations.
- Combined exercise-related indicators revealed an interesting joint pattern.

These findings represent associations within the dataset and do not establish causation or clinical conclusions.

## 5. Final Dataset Summary

| Description | Result |
|---|---:|
| Original Records | 1,025 |
| Unique Records After Cleaning | 302 |
| Original Columns | 14 |
| Final Columns After Feature Engineering | 27 |
| Retained Engineered Features | 4 |
| Missing Values After Preprocessing | 0 |
| Duplicate Rows After Cleaning | 0 |

## 6. Recommendations

Five recommendations were developed based on the findings:

1. Prioritize exercise-test indicators in future predictive analyses.
2. Preserve detailed chest pain categories.
3. Evaluate multiple cardiovascular indicators together.
4. Investigate demographic differences using larger datasets.
5. Strengthen data quality checks and target-label validation.

## 7. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 8. Project Files

- `Heart_Disease_Albatul.ipynb` — Complete analysis and implementation.
- `heart.csv` — Original dataset, subject to redistribution permissions.
- `README.md` — Project documentation.

## 9. Key Takeaways

This project provided practical experience in data understanding, data quality assessment, preprocessing, exploratory analysis, feature engineering, data visualization, and evidence-based interpretation.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Healthcare Data Analysis
