# Customer Spending Prediction

## Project Overview

This project predicts customers' next-month spending using supervised machine learning regression algorithms. It combines customer profiles and historical transaction data to identify purchasing patterns and estimate future customer spending.

The project was developed as part of the **AI Model Building & Development Bootcamp at Tuwaiq Academy**.

## Problem Statement

An e-commerce company aims to predict how much each customer will spend in October 2026 based on their historical purchasing behavior and customer characteristics.

These predictions can support revenue forecasting, customer segmentation, and targeted marketing strategies.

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
- **Target Variable:** `october_net_spend`

## Project Workflow

1. Data Understanding
2. Exploratory Data Analysis (EDA)
3. Data Quality Investigation
4. Data Cleaning and Preprocessing
5. Feature Engineering
6. Data Leakage Audit
7. Model Implementation
8. Baseline Evaluation
9. Hyperparameter Tuning
10. Model Comparison
11. Best Model Selection
12. Final Test Evaluation

## Regression Models

Six supervised regression algorithms were implemented and evaluated:

- Linear Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Regression (SVR)

## Training and Evaluation Strategy

- **Training Set:** 80%
- **Testing Set:** 20%
- **Random State:** 42
- **Validation:** 5-Fold Cross-Validation
- **Hyperparameter Optimization:** GridSearchCV
- **Primary Selection Metric:** MAE

All models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

## Model Comparison

The following results represent cross-validation performance before and after hyperparameter tuning.

| Model | Baseline MAE | Tuned MAE | Tuned RMSE | Tuned R² |
|---|---:|---:|---:|---:|
| **Support Vector Regression** | 283.02 | **252.62** | **394.22** | **0.2449** |
| Decision Tree | 369.54 | 262.43 | 421.42 | 0.1208 |
| Gradient Boosting | 299.10 | 264.34 | 405.15 | 0.2132 |
| Random Forest | 281.05 | 266.39 | 416.46 | 0.1562 |
| K-Nearest Neighbors | 302.02 | 269.97 | 428.49 | 0.1242 |
| Linear Regression | 289.01 | 289.01 | 411.43 | 0.1475 |

## Best Model

**Support Vector Regression (SVR)** was selected as the final model because it achieved the lowest MAE, lowest RMSE, and highest R² across the tuned models during cross-validation.

Hyperparameter tuning reduced its validation MAE by approximately **10.74%**.

### Best Hyperparameters

| Parameter | Value |
|---|---|
| Kernel | Linear |
| C | 10 |
| Epsilon | 50 |

### Final Test Results

| Metric | Result |
|---|---:|
| MAE | 169.88 SAR |
| RMSE | 236.06 SAR |
| R² | 0.5035 |

The model achieved an average absolute prediction error of approximately 170 SAR and explained 50.35% of the variance in customer spending on the test set.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Conclusion

This project demonstrates an end-to-end supervised machine learning workflow for customer spending prediction. Hyperparameter tuning improved the performance of five out of six regression models, with SVR achieving the best overall validation performance.

The results demonstrate the potential of machine learning to support data-driven business decisions while highlighting opportunities for further improvement.

Further improvements may include collecting more historical data and validating the model on future unseen months.
