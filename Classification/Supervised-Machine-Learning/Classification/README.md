# Customer Spending Prediction

## Project Overview

This project predicts whether customers will become high spenders in the following month using supervised machine learning classification algorithms. It combines customer profiles and historical transaction data to identify purchasing patterns and classify customers based on their expected spending behavior.

The project was developed as part of the **AI Model Building & Development Bootcamp at Tuwaiq Academy**.

## Problem Statement

An e-commerce company aims to predict whether each customer will become a high spender in October 2026 based on their historical purchasing behavior and customer characteristics.

Customers are classified into two categories:

- **High Spender (1):** Monthly net spending of 250 SAR or more.
- **Not High Spender (0):** Monthly net spending below 250 SAR.

These predictions can support customer segmentation, targeted marketing, and personalized customer engagement strategies.

## Dataset Description

The project uses two related datasets:

| Dataset | Rows | Columns |
|---|---:|---:|
| Customer Profiles | 420 | 11 |
| Customer Transactions | 4,887 | 13 |

Both datasets are linked using `customer_id`.

- **Historical Period:** June – September 2026
- **Prediction Cutoff:** September 30, 2026
- **Target Period:** October 2026
- **Target Variable:** `high_spender_next_month`

## Project Workflow

1. Data Understanding
2. Exploratory Data Analysis (EDA)
3. Data Quality Investigation
4. Data Cleaning and Preprocessing
5. Target Engineering
6. Feature Engineering
7. Data Leakage Audit
8. Model Implementation
9. Baseline Evaluation
10. Hyperparameter Tuning
11. Model Comparison
12. Best Model Selection
13. Final Test Evaluation

## Classification Models

Seven supervised classification algorithms were implemented and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Classifier (SVC)
- Gaussian Naive Bayes

## Training and Evaluation Strategy

- **Training Set:** 80%
- **Testing Set:** 20%
- **Random State:** 42
- **Validation:** Stratified 5-Fold Cross-Validation
- **Hyperparameter Optimization:** GridSearchCV
- **Primary Selection Metric:** F1-Score

All models were evaluated using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

Confusion matrices were also used to analyze classification errors across all seven tuned models.

## Model Comparison

The following results represent cross-validation performance before and after hyperparameter tuning.

| Model | Baseline F1 | Tuned F1 | Tuned Accuracy | Tuned Precision | Tuned Recall | Tuned ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| **Logistic Regression** | 0.5966 | **0.6800** | **0.6785** | 0.6559 | **0.7106** | **0.7357** |
| Support Vector Classifier | 0.6261 | 0.6534 | 0.6666 | 0.6565 | 0.6549 | 0.7062 |
| Gradient Boosting | 0.5706 | 0.6403 | 0.6637 | 0.6583 | 0.6309 | 0.7281 |
| Random Forest | 0.5805 | 0.6348 | 0.6576 | 0.6566 | 0.6244 | 0.7281 |
| K-Nearest Neighbors | 0.5929 | 0.6266 | 0.6490 | 0.6441 | 0.6116 | 0.6724 |
| Decision Tree | 0.5335 | 0.5945 | 0.6281 | 0.6173 | 0.5873 | 0.6668 |
| Naive Bayes | 0.5560 | 0.5848 | 0.6487 | **0.6971** | 0.5189 | 0.7192 |

## Best Model

**Logistic Regression** was selected as the final model because it achieved the highest F1-Score, Accuracy, Recall, and ROC-AUC across the tuned models during cross-validation.

Hyperparameter tuning improved its validation F1-Score from 0.5966 to 0.6800, representing an improvement of approximately **13.98%**.

### Best Hyperparameters

| Parameter | Value |
|---|---|
| C | 0.1 |
| Penalty | L1 |
| Solver | liblinear |
| Class Weight | balanced |

### Final Test Results

| Metric | Result |
|---|---:|
| Accuracy | 0.6071 |
| Precision | 0.5909 |
| Recall | 0.6341 |
| F1-Score | 0.6118 |
| ROC-AUC | 0.7226 |

The model correctly classified 51 out of 84 customers and successfully identified 26 out of 41 actual high-spending customers.

The test ROC-AUC of 0.7226 indicates a reasonable ability to distinguish between high-spending and non-high-spending customers.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Conclusion

This project demonstrates an end-to-end supervised machine learning workflow for customer spending classification. Hyperparameter tuning improved the validation F1-Score of all seven classification models, with Logistic Regression achieving the best overall validation performance.

The results demonstrate the potential of machine learning to support customer segmentation and data-driven marketing decisions while highlighting opportunities for further improvement.

The model achieved moderate predictive performance. The limited dataset size, short historical period, and reuse of a previously evaluated test split should be considered when interpreting the results.

Further improvements may include collecting more historical data, exploring additional behavioral features, optimizing the classification threshold using validation data, and evaluating the model on new, independent customer data.
