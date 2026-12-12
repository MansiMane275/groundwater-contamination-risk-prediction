GROUNDWATER QUALITY PORTFOLIO DATASET
========================================

Files:
- groundwater_india_synthetic_portfolio.csv: 6,000 synthetic sample records across 10 Indian states.
- groundwater_tamil_nadu_synthetic_portfolio.csv: Tamil Nadu subset.

IMPORTANT DATA PROVENANCE:
These records are synthetically generated for coding practice and portfolio prototyping.
They are NOT measured CGWB observations, are NOT an official government dataset, and
must NOT be described on a resume as real-world field data.

Target:
BIS_Exceedance_Screening = 1 if one or more selected parameter values exceed the
screening thresholds used in this synthetic generator; otherwise 0.
This target is rule-derived from the same water-quality variables. A model trained
on these features will learn the rule, not discover independently validated risk.
For a scientifically valid final study, replace this dataset with raw CGWB records
and clearly describe the target as BIS-based screening unless independent labels
are available.

Selected screening thresholds used in generator (mg/L unless noted):
pH outside 6.5-8.5; TDS > 2000; chloride > 1000; fluoride > 1.5;
nitrate (as NO3 ion) > 45; sulphate > 400; total hardness > 600;
iron > 0.3; arsenic > 0.01.
These are illustrative screening thresholds, not a complete legal compliance engine.
Verify the applicable BIS IS 10500 version and parameter units before formal use.

Coordinates are approximate state-region centroids with random jitter, not actual
sampling station coordinates. Do not use them for precise GIS claims.

Suggested use:
- EDA, missing-value analysis, preprocessing pipelines
- Train/test split and baseline Logistic Regression
- Compare Random Forest / Gradient Boosting
- Confusion matrix, ROC-AUC, precision, recall, F1
- Streamlit dashboard prototype
