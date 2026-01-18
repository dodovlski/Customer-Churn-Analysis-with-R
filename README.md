# Customer Churn Analysis - Final Project Report

**Course:** CENG4515 - Data Science and Analytics  
**Semester:** 2025-2026 Fall  
**Instructor:** Assist. Prof. Dr. Zeynep Filiz EREN

---

## Project Overview

This project focuses on constructing an integrated analytical dataset derived from multiple customer-related data sources, with the objective of predicting **customer status** (Onboarding, Churn, or Retained) using machine learning classification techniques.

The dataset provides a multidimensional view of each customer, including:
- Product interaction patterns
- Financial indicators (MRR, Total Revenue)
- Support activities
- Satisfaction metrics
- Demographic information
- Engagement behavior

---

## Authors

| Name | Student ID |
|------|------------|
| Dogukan Taha Tiras | 210709004 |
| Yusuf Koksal | 210709043 |
| Seyfullah Korkmaz | 210709076 |

---

## Project Structure

```
Ceng4515_/
├── CENG4515_Project.Rmd      # Main R Markdown source file
├── CENG4515_Project.html     # Rendered HTML report
├── README.md                 # This file (English)
├── README_tr.md              # Turkish version
└── data/                     # Dataset directory
    ├── directions.md         # Project instructions
    ├── customer_status_level_train.csv
    ├── customer_status_level_test.csv
    ├── customer_demographics_train.csv
    ├── customer_demographics_test.csv
    ├── customer_monthly_recurring_revenue_train.csv
    ├── customer_monthly_recurring_revenue_test.csv
    ├── customer_revenue_history_train.csv
    ├── customer_revenue_history_test.csv
    ├── customer_satisfaction_scores_train.csv
    ├── customer_satisfaction_scores_test.csv
    ├── support_ticket_activity_train.csv
    ├── support_ticket_activity_test.csv
    ├── newsletter_engagement_train.csv
    ├── newsletter_engagement_test.csv
    ├── product_bug_reports_train.csv
    ├── product_bug_reports_test.csv
    ├── customer_region_and_industry_train.csv
    └── customer_region_and_industry_test.csv
```

---

## Dataset Description

The project uses 9 different data sources, each representing a distinct dimension of customer information:

| Dataset | Description | Key Columns |
|---------|-------------|-------------|
| **customer_status_level** | Target variable file | Customer ID, Status, Customer Level |
| **customer_demographics** | Customer tenure data | CUS ID, Customer Age (Months) |
| **customer_monthly_recurring_revenue** | Monthly subscription revenue | Customer ID, MRR |
| **customer_revenue_history** | Total lifetime revenue | Customer ID, Total Revenue |
| **customer_satisfaction_scores** | Survey responses over time | Multiple satisfaction metrics |
| **support_ticket_activity** | Support interaction data | Ticket Count, Lead Time |
| **newsletter_engagement** | Email engagement metrics | Interaction Count |
| **product_bug_reports** | Issue reporting history | Bug Task Count |
| **customer_region_and_industry** | Geographic/industry info | Region, Vertical, Subvertical |

---

## Methodology

### 1. Data Exploration and Visualization
- Comprehensive exploratory data analysis (EDA)
- Target variable distribution analysis
- Feature correlation heatmaps
- Financial and demographic visualizations

### 2. Data Cleaning and Preprocessing
- Data leakage prevention (removing overlapping IDs between train/test)
- Missing value handling with imputation
- Currency formatting cleanup
- Column name standardization

### 3. Feature Engineering
- Satisfaction score trend analysis (temporal features)
- Revenue-based metrics
- Support activity aggregations
- Categorical encoding (one-hot encoding)

### 4. Modeling
Three machine learning models were implemented and compared:

| Model | Description |
|-------|-------------|
| **Logistic Regression** | Baseline linear classifier |
| **Random Forest** | Ensemble tree-based method |
| **XGBoost** | Gradient boosting (state-of-the-art) |

Additional techniques applied:
- **SMOTE** (Synthetic Minority Over-sampling Technique) for class imbalance
- **5-Fold Cross-Validation** with Grid Search for hyperparameter tuning

### 5. Performance Evaluation
- Accuracy, Precision, Recall, F1-Score metrics
- Confusion matrices
- ROC curves and AUC scores
- **SHAP** (SHapley Additive exPlanations) for model interpretability

### 6. Reporting
- Interactive HTML report with Table of Contents
- Professional visualizations using ggplot2
- Business insights and recommendations

---

## Requirements

### R Packages
```r
# Core
tidyverse, readr, janitor

# Visualization
ggplot2, corrplot, scales, gridExtra, knitr, reshape2

# Modeling
caret, randomForest, e1071, rpart, rpart.plot, xgboost

# Class Imbalance
themis

# Model Interpretability
fastshap, shapviz

# Performance Metrics
pROC, PRROC
```

### Installation
```r
install.packages(c(
  "tidyverse", "readr", "janitor", "ggplot2", "corrplot", 
  "scales", "gridExtra", "knitr", "reshape2", "caret", 
  "randomForest", "e1071", "rpart", "rpart.plot", "xgboost",
  "themis", "fastshap", "shapviz", "pROC", "PRROC"
))
```

---

## How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Ceng4515_.git
   cd Ceng4515_
   ```

2. **Open in RStudio:**
   - Open `CENG4515_Project.Rmd` in RStudio

3. **Install required packages** (if not already installed)

4. **Render the report:**
   ```r
   rmarkdown::render("CENG4515_Project.Rmd")
   ```
   Or click the "Knit" button in RStudio.

5. **View the output:**
   - Open `CENG4515_Project.html` in your browser

---

## Key Findings

1. **Class Imbalance:** The dataset shows significant imbalance with Churn representing the largest class, requiring SMOTE for fair model training.

2. **Feature Importance:** Customer Age (tenure) and Customer Level are among the most predictive features for status classification.

3. **Model Performance:** Random Forest achieved the best overall performance with high accuracy and balanced precision/recall across all classes.

4. **Business Insights:**
   - Higher-tier customers show better retention rates
   - Early engagement is critical for new customers
   - Support ticket resolution time correlates with churn risk

---

## License

This project was developed for academic purposes as part of the CENG4515 course at the university.

---

## Contact

For questions or collaboration, please contact the project authors.
