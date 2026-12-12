# Groundwater Contamination Risk Prediction Using Logistic Regression

## Project Overview

Groundwater contamination is a significant environmental challenge that affects drinking water quality, public health, and sustainable water management.

This project focuses on predicting groundwater contamination risk across India, with a special geographical focus on Tamil Nadu, using Machine Learning.

A Logistic Regression classification model is developed to classify groundwater samples into three contamination risk categories: **Low, Moderate, and High**, based on important water quality parameters.

The project combines Exploratory Data Analysis (EDA), data preprocessing, visualization, and predictive modelling to understand groundwater quality patterns and assess contamination risks.

## Project Objectives

- Analyse groundwater quality data across India.
- Focus on geographical groundwater patterns in Tamil Nadu.
- Identify variations in important water quality parameters.
- Perform Exploratory Data Analysis using statistical methods and visualizations.
- Develop a Logistic Regression classification model.
- Predict groundwater contamination risk.
- Evaluate model performance using classification metrics.

## Dataset Information

The dataset contains groundwater quality records with geographical information and contamination risk categories.

**Dataset features used for prediction:**

| Feature | Description |
|---|---|
| State | Indian state |
| District | District location |
| pH | Acidity or alkalinity level |
| TDS_mg_L | Total Dissolved Solids |
| EC_uS_cm | Electrical Conductivity |
| Fluoride_mg_L | Fluoride concentration |
| Nitrate_mg_L | Nitrate concentration |
| Chloride_mg_L | Chloride concentration |

**Target Variable:** `Contamination_Risk`

**Target Classes:**
- Low
- Moderate
- High

**Dataset size used for modelling:** 2,965 records.

## Exploratory Data Analysis (EDA)

Performed 10 visual analyses to understand groundwater quality and contamination patterns.

1. State-wise groundwater sample distribution.
2. Top 15 Tamil Nadu districts by sample count.
3. Groundwater contamination risk distribution.
4. Groundwater pH distribution.
5. TDS distribution across contamination risk categories.
6. Electrical conductivity distribution by risk category.
7. Relationship between TDS and electrical conductivity.
8. Correlation heatmap of groundwater quality parameters.
9. State-wise high contamination risk percentage.
10. Average TDS across Tamil Nadu districts.

## Machine Learning Workflow

1. Dataset loading and inspection.
2. Data cleaning and duplicate removal.
3. Missing value analysis.
4. Exploratory Data Analysis.
5. Feature selection.
6. Numerical and categorical feature identification.
7. Missing value imputation.
8. Feature scaling using StandardScaler.
9. Categorical encoding using OneHotEncoder.
10. Train-test splitting (80:20).
11. Logistic Regression model development.
12. Model training and prediction.
13. Model performance evaluation.

## Model Development

**Algorithm:** Logistic Regression

The model is implemented using Scikit-learn with a preprocessing pipeline.

**Preprocessing techniques:**
- SimpleImputer for missing values.
- StandardScaler for numerical feature scaling.
- OneHotEncoder for categorical feature encoding.
- ColumnTransformer for combining preprocessing operations.
- Pipeline for integrating preprocessing and model training.

**Train-Test Split:**
- Training data: 80%
- Testing data: 20%
- Random State: 42
- Stratified sampling.

## Model Performance

The Logistic Regression model was evaluated using the test dataset containing 593 records.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 71.67% |
| Precision (Weighted) | 72.19% |
| Recall (Weighted) | 71.67% |
| F1-Score (Weighted) | 71.82% |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| High | 0.83 | 0.77 | 0.80 |
| Low | 0.68 | 0.77 | 0.72 |
| Moderate | 0.63 | 0.63 | 0.63 |

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
groundwater-contamination-risk-prediction/
│
├── dataset/
│   └── india_tamilnadu_groundwater_contamination_risk.xlsx
│
├── notebooks/
│   └── groundwater_contamination_logistic.ipynb
│
├── README.md
│
└── requirements.txt
```

## Installation and Execution

**1. Clone the repository**

```bash
git clone https://github.com/your-username/groundwater-contamination-risk-prediction.git
```

**2. Navigate to the project folder**

```bash
cd groundwater-contamination-risk-prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Open Jupyter Notebook**

```bash
jupyter notebook
```

**5. Execute the notebook**

Open the project notebook and execute the cells sequentially.

Make sure the dataset path in the notebook points to the correct Excel file.

## Key Findings

- Tamil Nadu has the highest number of groundwater samples in the analysed dataset, with 2,047 records.
- High contamination risk is the most common category, representing 40.61% of the samples.
- The average groundwater pH is 7.47.
- The analysis highlights variations in TDS and electrical conductivity across contamination risk categories.
- The Logistic Regression model achieved 71.67% accuracy on the test dataset.

## Future Scope

- Incorporate additional groundwater quality parameters.
- Expand the dataset using verified real-world groundwater monitoring records.
- Compare Logistic Regression with Random Forest, Decision Tree, and other classification algorithms.
- Apply hyperparameter optimization and cross-validation.
- Develop an interactive groundwater contamination dashboard.
- Integrate geographical visualization using GIS.
- Explore real-time groundwater quality monitoring.

## Conclusion

This project demonstrates the application of Machine Learning in environmental data analysis and groundwater contamination risk classification.

By combining geographical analysis, water quality parameters, and Logistic Regression, the project provides a data-driven approach to understanding groundwater contamination patterns across India, particularly Tamil Nadu.

**Disclaimer:** This project is intended for educational and research purposes. Model predictions are not a substitute for laboratory testing or official groundwater quality assessments.

## Author

**Mansi Mane**

Aspiring Data Analyst | Machine Learning Enthusiast | Python Developer
