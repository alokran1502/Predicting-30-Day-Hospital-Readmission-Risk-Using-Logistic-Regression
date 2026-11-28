# Predicting 30-Day Hospital Readmission Risk Using Logistic Regression in SAS

## Overview

Hospital readmissions are a major concern for healthcare organizations because they increase treatment costs, affect patient outcomes, and influence hospital performance metrics. This project uses SAS to analyze hospital readmission patterns among diabetic patients and build a predictive model to identify patients at risk of being readmitted within 30 days of discharge.

The project focuses on the complete analytics lifecycle including data preparation, exploratory analysis, statistical testing, logistic regression modeling, odds ratio interpretation, model diagnostics, and business recommendations.

---

## Project Objectives

- Analyze hospital readmission trends among diabetic patients.
- Identify significant patient and clinical characteristics associated with readmission.
- Build a Logistic Regression model using PROC LOGISTIC.
- Interpret Odds Ratios for significant predictors.
- Evaluate model performance using ROC-AUC and goodness-of-fit measures.
- Generate risk scores to identify high-risk patients.
- Provide actionable recommendations to reduce avoidable hospital readmissions.

---

## Dataset Information

### Dataset
**Diabetes 130-US Hospitals for Years 1999–2008**

### Source
UCI Machine Learning Repository

### Download Link
https://archive.ics.uci.edu/dataset/296/diabetic+readmission

### Dataset Summary

- 101,766 patient encounters
- 130 U.S. hospitals
- 47 variables
- 10 years of clinical data (1999–2008)
- Focus on diabetic patient hospital encounters

### Target Variable

The original variable:

```text
readmitted
```

Values:

```text
<30   = Readmitted within 30 days
>30   = Readmitted after 30 days
NO    = No readmission
```

For modeling purposes:

```text
1 = Readmitted within 30 days
0 = Not readmitted within 30 days
```

---

## SAS Procedures Used

| Purpose | SAS Procedure |
|----------|-----------|
| Data Exploration | PROC CONTENTS |
| Frequency Analysis | PROC FREQ |
| Summary Statistics | PROC MEANS |
| Statistical Testing | PROC TTEST |
| Correlation Analysis | PROC CORR |
| Visualization | PROC SGPLOT |
| Logistic Regression | PROC LOGISTIC |
| Odds Ratio Analysis | ODDSRATIO Statement |
| ROC Curve Analysis | PROC LOGISTIC PLOTS=ROC |
| Model Scoring | OUTPUT Statement |

---

## Project Questions

### Dataset Understanding

1. What is the source of the dataset?
2. How many observations and variables are available?
3. What does a patient encounter represent?
4. What is the meaning of the readmitted variable?
5. Which variables may influence readmission risk?

### Data Quality

6. Import the dataset into SAS.
7. Examine data structure using PROC CONTENTS.
8. Identify missing values.
9. Check for duplicate records.
10. Create a binary 30-day readmission target.

### Exploratory Data Analysis

11. What percentage of patients were readmitted within 30 days?
12. How does readmission vary by age?
13. How does readmission vary by gender?
14. How does readmission vary by race?
15. Compare key metrics between readmitted and non-readmitted patients.

### Healthcare Utilization Analysis

16. Do prior inpatient visits increase readmission risk?
17. Do emergency visits increase readmission risk?
18. Do outpatient visits influence readmission?
19. Does hospital stay length affect readmission?
20. Which utilization variable is most influential?

### Statistical Analysis

21. Which categorical variables are significantly associated with readmission?
22. Which continuous variables differ significantly between groups?
23. Are predictor variables correlated?
24. Which variables should be selected for modeling?
25. Create the final modeling dataset.

### Logistic Regression & Diagnostics

26. Build a logistic regression model.
27. Which predictors are statistically significant?
28. Interpret Odds Ratios.
29. Evaluate model performance using ROC-AUC and Hosmer-Lemeshow statistics.
30. Identify high-risk patients using predicted probabilities.

---

## Model Evaluation

The Logistic Regression model will be evaluated using:

- Likelihood Ratio Test
- Wald Chi-Square Test
- Odds Ratios
- ROC Curve
- Area Under Curve (AUC)
- Hosmer-Lemeshow Goodness-of-Fit Test
- Classification Accuracy
- Sensitivity
- Specificity

---

## Expected Deliverables

### Technical Deliverables

- Cleaned SAS Dataset
