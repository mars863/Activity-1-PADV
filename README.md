# Predicting Product Returns in E-Commerce

A classification-based analysis that predicts whether an e-commerce order will be
returned, using product, pricing, delivery, and customer attributes. Built as a
Decision Tree / SVM classification project, benchmarked against Logistic
Regression, Random Forest, and XGBoost.

## Overview

E-commerce companies lose significant revenue and operational efficiency to
product returns. This project analyzes a real-world-style order dataset to:

- Clean and preprocess raw order data
- Explore patterns behind why products get returned
- Build and evaluate classification models that predict returns
- Surface the key drivers of returns and recommend ways to reduce them

## Project Structure

```
.
├── Untitled12.ipynb                          # Main analysis notebook (code + outputs)
├── E commerce data.csv                       # Raw dataset (4,000 order records)
├── Ecommerce_Returns_Project_Report.docx      # Full written report (abstract, EDA, models, findings)
└── README.md                                  # This file
```

## Dataset

`E commerce data.csv` — 4,000 order records, 19 columns, including:

| Column | Description |
|---|---|
| `order_id`, `customer_id`, `product_id` | Identifiers (dropped before modelling) |
| `product_category`, `product_name` | Product details |
| `price_inr`, `discount_percent`, `final_price_inr` | Pricing |
| `delivery_time_days` | Delivery duration |
| `customer_purchase_count`, `customer_avg_spend_inr` | Customer purchase history |
| `product_rating` | Product rating |
| `payment_method` | How the order was paid for |
| `customer_age`, `customer_city` | Customer demographics |
| `return_rate_percent` | Historical return rate |
| `order_quantity`, `customer_satisfaction_score` | Order/experience details |
| `returned` | **Target** — 1 = returned, 0 = not returned |

## Approach

1. **Data Preparation** — loaded and inspected the data, checked and handled
   missing values (mean/mode imputation), removed duplicates, dropped
   non-predictive identifier columns.
2. **Exploratory Data Analysis (EDA)** — visualized return rate against product
   category, price, delivery time, discount, rating, purchase history, age,
   payment method, satisfaction score, and return history; computed a
   correlation matrix against the target.
3. **Feature Engineering** — one-hot encoded categorical variables, split the
   data 80/20 (stratified), and standardized numerical features.
4. **Model Development** — trained a **Decision Tree Classifier** and an
   **SVM (RBF kernel)** as the primary models, plus Logistic Regression,
   Random Forest, and XGBoost for comparison.
5. **Evaluation** — compared all models using accuracy, precision, recall,
   F1-score, and ROC-AUC; examined confusion matrices and feature importances.
6. **Insights & Recommendations** — identified delivery time, historical
   return rate, customer satisfaction, and product rating as the strongest
   return drivers, and translated them into business recommendations.

## Key Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Decision Tree | 59.3% | 62.6% | 45.2% | 52.5% | 0.621 |
| SVM | 57.9% | 57.6% | 58.5% | 58.0% | — |
| Logistic Regression | 60.3% | 59.9% | 60.8% | 60.4% | 0.651 |
| **Random Forest** | **61.4%** | 61.8% | 58.7% | 60.2% | **0.654** |
| XGBoost | 59.2% | 59.4% | 56.9% | 58.1% | 0.616 |

**Top factors associated with returns:** delivery time, historical return
rate, customer satisfaction score, and product rating.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost

Install with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

## Usage

1. Place `E commerce data.csv` in the same directory as the notebook.
2. Open `Untitled12.ipynb` in Jupyter Notebook / JupyterLab.
3. Run all cells in order — the notebook loads the data, cleans it, runs EDA,
   trains the models, and prints evaluation metrics and plots.
4. See `Ecommerce_Returns_Project_Report.docx` for the full written report
   with the same charts, findings, and recommendations formatted for
   submission.

## Recommendations Summary

- Improve delivery speed and reliability, especially for orders taking 6+ days.
- Flag customers/products with a high historical return rate for closer
  quality checks.
- Monitor customer satisfaction scores as an early-warning signal.
- Review product quality for low-rated items, particularly in Beauty,
  Fashion, and Electronics.
- Reassess deep-discount (25–40%) promotions linked to higher return rates.
- Use the trained model to score incoming orders for return risk and route
  high-risk orders to proactive quality checks before dispatch.
