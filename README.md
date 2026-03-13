# Statistical Regression Analysis with SPSS

## Project Overview

This project applies statistical modeling techniques using **SPSS** to analyze multiple real-world datasets. The goal is to understand relationships between variables, identify significant predictors, and generate forecasts using regression and time-series models.

The project demonstrates practical applications of:

* Logistic Regression
* Multiple Linear Regression
* Time-Series Forecasting
* Statistical interpretation of model results

These analyses illustrate how statistical methods can be used to support **data-driven decision making**.

---

# Analyses Conducted

## 1. Consumer Purchase Behavior (Logistic Regression)

**Goal:**
Understand which factors influence whether consumers purchase a product.

**Dependent Variable**

* Purchase (Made Purchase)

**Independent Variables**

* Shopping Frequency (regular)
* Price Satisfaction (price)
* Variety Satisfaction (numitems)
* Organization Satisfaction (org)

**Key Findings**

* The logistic regression model was statistically significant.
* **Shopping frequency** was the only significant predictor of purchase behavior.
* Each unit increase in shopping frequency increased the odds of purchasing by approximately **30%**.
* Other variables did not significantly contribute to predicting purchasing decisions.

**Insight**

Frequent shoppers are more likely to purchase the product, suggesting customer loyalty and familiarity may influence buying behavior.

---

## 2. Daytime Sleepiness Analysis (Multiple Linear Regression)

**Goal:**
Identify factors that influence daytime sleepiness.

**Dependent Variable**

* Sleepiness and Associated Sensations Scale (totSAS)

**Independent Variables**

* Sex
* Age
* Physical Fitness Rating
* HADS Depression Score

**Key Findings**

* The model explained approximately **29% of the variance** in daytime sleepiness.
* **Depression scores** were the strongest predictor of increased sleepiness.
* Higher physical fitness was associated with **lower daytime sleepiness**.
* Age and sex showed weaker negative relationships with sleepiness.

**Insight**

Mental health and physical fitness appear to play important roles in influencing daytime fatigue.

---

## 3. Albania GDP Forecasting (Time Series Analysis)

**Goal:**
Predict Albania’s GDP for 2023 and 2024 using historical data.

**Dataset**

GDP values for Albania from **1996–2022**.

**Method**

SPSS Forecasting → Traditional Models

**Key Findings**

* The model achieved an **R² of approximately 95.5%**, indicating a very strong fit.
* Forecast results suggest continuation of historical GDP growth trends.

**Insight**

Historical GDP patterns provide a strong basis for short-term economic forecasting.

---

# Tools Used

* **SPSS**
* Logistic Regression
* Multiple Linear Regression
* Time Series Forecasting
* Statistical Model Interpretation

---

# Project Structure

```
statistics-regression-analysis-spss
│
├── data
│   ├── AL_GDP.sav
│   ├── satisf.sav
│   └── sleep4ED.sav
│
├── outputs
│   ├── AL_GDP_output.spv
│   ├── satisfOutput.spv
│   └── sleep4EDOutput.spv
│
└── report
    └── statistical_analysis_report.pdf
```

---

# Key Skills Demonstrated

* Statistical Modeling
* Data Analysis
* Regression Analysis
* Forecasting
* Data Interpretation
* Business Insights from Data

---

# Author

**AM**

Master’s in Data Science & Business Analytics
UNYT
