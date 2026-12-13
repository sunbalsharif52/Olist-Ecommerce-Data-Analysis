# Olist Brazilian E-Commerce Data Analysis

An end-to-end Python data analytics project exploring sales performance, customer behaviour, product demand, payment preferences, logistics, seller performance, and customer satisfaction across the Brazilian Olist marketplace.

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626) ![RFM](https://img.shields.io/badge/RFM-Customer%20Segmentation-008080)

## Project Overview

This project transforms nine relational e-commerce datasets into validated analytical tables and actionable business insights. It covers the complete analytics workflow, from data quality assessment and relational joins to feature engineering, exploratory data analysis (EDA), executive reporting, and rule-based RFM customer segmentation.

## Executive Dashboard

![Olist Executive Dashboard]<img width="6430" height="5256" alt="olist_executive_dashboard_final" src="https://github.com/user-attachments/assets/8e27354d-3319-4bcd-88ce-e386eb17fc16" />


## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total orders | 99,441 |
| Delivered orders | 96,478 |
| Order completion rate | 97.02% |
| Order cancellation rate | 0.63% |
| Completed merchandise sales | R$13,221,498.11 |
| Freight value | R$2,198,275.64 |
| Total completed order value | R$15,419,773.75 |
| Average completed order value | R$159.83 |
| Purchasing customers | 93,358 |
| Repeat customer rate | 3.00% |
| Active sellers | 2,970 |
| Units sold | 110,197 |
| Average delivery duration | 12.62 days |
| Delivered by estimated date | 93.15% |
| Average review score | 4.07/5 |
| Review-based customer satisfaction | 76.62% |

Financial metrics refer to delivered transactions; delivery metrics refer to 95,097 evaluated orders; satisfaction metrics refer to 100,000 submitted reviews.

## Dataset

Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

The nine source tables contain orders, order items, payments, reviews, customers, products, sellers, geolocation observations, and product category translations. The completed-sales analysis covers observed purchases from September 2016 through August 2018, with unequal reporting coverage across years.

## Analytical Workflow

| Stage | Methods |
|---|---|
| Data inspection | Dataset dimensions, descriptive statistics, missing values, duplicate detection |
| Data cleaning | Removed 261,831 exact geolocation duplicates; handled missing values, invalid measurements and installment counts; standardized dates and ZIP codes; added three category mappings |
| Data validation | Primary and foreign key checks, chronological consistency, coordinate validation, IQR-based outlier detection |
| Data integration | Validated relational joins with separate order-, item-, payment- and review-level tables to prevent row multiplication |
| Feature engineering | Time features, order values, delivery durations, customer purchase history, seller and product metrics, Haversine distance |
| Exploratory analysis | Sales trends, seasonal patterns, category demand, customer behaviour, regional sales, payments, logistics, satisfaction and seller concentration |
| Statistical analysis | Spearman correlation and Pareto analysis |
| Customer segmentation | Customized Recency, Frequency and Monetary scoring with eight rule-based segments |
| Business reporting | Executive KPI dashboard, summary tables and strategic recommendations |

## Key Business Insights

- **Sales performance:** November 2017 was the highest-performing month, with R$987,765.37 in merchandise sales across 7,289 delivered orders.
- **Product performance:** Health and Beauty led merchandise sales, while Bed, Bath and Table led units sold.
- **Customer behaviour:** Approximately 97% of purchasing customers made only one completed purchase during the observation period. Average customer spending was R$165.17, compared with a median of R$107.78.
- **Regional markets:** São Paulo and Rio de Janeiro were the leading city-level markets by merchandise sales.
- **Payments:** Credit cards were the most frequently recorded payment method; higher installment counts were associated with some higher-value payments.
- **Logistics:** 93.15% of evaluated orders arrived on or before their estimated delivery date. Shipping distance was positively associated with freight charges and delivery duration.
- **Customer experience:** Longer delivery durations were negatively associated with order-level review scores (Spearman correlation = -0.238).
- **Seller concentration:** The top 20% of active sellers generated 82.29% of merchandise sales. Just 533 sellers (17.95%) accounted for approximately 80% of sales.

## RFM Customer Segmentation

RFM analysis was performed on 93,358 purchasing customers. Recency and Monetary scores use relative quintiles, while Frequency scores use actual completed purchase counts because 97% of customers purchased only once.

| Customer segment | Customers | Customer share | Spending share |
|---|---:|---:|---:|
| Inactive Customers | 22,426 | 24.02% | 10.57% |
| New Customers | 21,836 | 23.39% | 10.32% |
| Potential Customers | 18,118 | 19.41% | 17.77% |
| High-Value Recent Customers | 14,509 | 15.54% | 28.42% |
| High-Value Inactive Customers | 13,668 | 14.64% | 27.31% |
| Champions | 995 | 1.07% | 2.40% |
| At-Risk Customers | 982 | 1.05% | 1.86% |
| Loyal Customers | 824 | 0.88% | 1.34% |

The two high-value segments comprise 28,177 customers (approximately 30.18%) and contribute approximately 55.73% of total customer spending, including freight. This concentration is partly expected because spending is used to define these segments.

All customers were assigned exactly one segment, and validation confirmed that total spending was preserved.

## Strategic Recommendations

| Business area | Recommended action |
|---|---|
| Customer retention | Test personalized second-purchase incentives |
| Customer reactivation | Prioritize win-back campaigns for high-value inactive customers |
| Customer loyalty | Develop exclusive rewards for Champions and repeat customers |
| Logistics | Investigate late deliveries and regional distribution efficiency |
| Seller performance | Support smaller sellers and retain high-performing sellers |
| Product strategy | Improve availability of high-demand categories |
| Customer satisfaction | Investigate negative reviews and improve complaint resolution |

## Tools and Technologies

- Python 3.12
- Pandas and NumPy — data manipulation, validation and numerical analysis
- Matplotlib and Seaborn — statistical visualization and executive dashboard
- Jupyter Notebook and Visual Studio Code — analytical development
- Jinja2 — formatted Pandas tables

## Repository Structure

```text
olist-ecommerce-data-analysis/
├── olist_ecommerce_analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── outputs/
    ├── figures/
    │   └── olist_executive_dashboard_final.png
    ├── reports/                 # 14 summary CSV files
    └── analytical_datasets/     # 10 generated CSV files (local)
```

The notebook generates 25 output files: 10 analytical datasets, 14 summary reports, and one executive dashboard. Original datasets and large analytical exports can be stored locally rather than committed to GitHub.

## How to Run

1. Clone or download this repository.
2. Download the nine original CSV files from the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and place them alongside the notebook.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open `olist_ecommerce_analysis.ipynb` in Jupyter Notebook or VS Code and select the configured Python kernel.
5. Run all cells sequentially to reproduce the analysis and generate the output files.

Required packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipykernel`, `jinja2`, and `scipy` (for KDE visualizations).

## Data Quality and Validation

The saved notebook results confirm that financial totals were preserved across seller, product, category, customer and geographical aggregations. The final analytical key checks passed with zero missing or duplicate keys in the seven tested tables. RFM validation confirmed 93,358 assigned customers, zero duplicate customer IDs and preserved total spending.

## Analytical Limitations

- Historical data may not reflect current market conditions, and incomplete reporting periods limit annual comparisons.
- Merchandise sales and order values are not measures of platform revenue or profit.
- Missing or inconsistent delivery timestamps limit the delivery evaluation population.
- ZIP-based geographical distances are approximate rather than actual transportation distances.
- Repeat purchases are measured within the observed period, not as a long-term retention or churn rate.
- RFM classifications are custom business rules, not machine-learning predictions.
- Review-based satisfaction represents submitted reviews rather than all customers.
- Statistical associations do not establish causation.

## Future Enhancements

- Customer cohort and retention analysis
- Sales forecasting
- Portuguese-language review sentiment analysis
- Interactive Power BI dashboards
- Predictive customer analytics

## Author

**Sunbal Sharif** — Economics | Data Analytics | Business Intelligence

[GitHub](https://github.com/sunbalsharif52) · [LinkedIn](https://www.linkedin.com/in/sunbal-sharif)
