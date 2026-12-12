# predictive-financial-analytics
Financial operations analytics using Python, covering revenue forecasting, customer churn prediction, RFM segmentation and profitability analysis to support business decision-making.

# Predictive Financial Analytics

### Revenue Forecasting | Customer Churn Prediction | Profitability Analysis

## Project Overview

This project explores how financial and customer data can support revenue planning, customer retention and business decision-making in a subscription-based business.

Using Python, time series forecasting, machine learning and customer segmentation, the analysis examines historical revenue patterns, identifies customers at risk of churn and evaluates customer value across different business segments.

![Executive Dashboard](16_FINAL_EXECUTIVE_DASHBOARD.png)

## Business Objectives

- Forecast revenue for the next 12 months.
- Identify customers with a high probability of churn.
- Estimate potential revenue exposure associated with customer churn.
- Evaluate customer retention through cohort analysis.
- Segment customers based on purchasing behaviour and financial value.
- Develop data-driven recommendations for business planning.

## Dataset Overview

The project uses synthetic financial data designed to simulate a SaaS subscription-based business.

| Dataset characteristic | Details |
|---|---|
| Total customers | 5,000 |
| Total transactions | 135,218 |
| Historical period | January 2020 – December 2024 |
| Monthly observations | 60 |
| Business segments | 4 |
| Subscription plans | 4 |
| Active customers | 4,344 |
| Churned customers | 656 |

The synthetic dataset includes customer demographics, subscription plans, transaction history, engagement scores, support tickets and revenue metrics.

### Dataset Files

- [Customer Data](financial_customers.csv)
- [Financial Transactions](financial_transactions.csv)
- [Monthly Revenue](monthly_revenue.csv)
- [At-Risk Customers](at_risk_customers.csv)
- [RFM Segmentation](rfm_segmentation.csv)

## Tools and Technologies

- **Python:** Data analysis and predictive modelling
- **Pandas and NumPy:** Data manipulation and numerical analysis
- **Matplotlib and Seaborn:** Data visualisation
- **Scikit-learn:** Machine learning and customer clustering
- **Statsmodels:** Time series analysis and ARIMA forecasting
- **Jupyter Notebook:** Analysis and documentation

## Analytical Methodology

### 1. Exploratory Data Analysis

- Customer and transaction data exploration
- Revenue trend and distribution analysis
- Customer engagement and churn analysis
- Segment-level performance comparisons
- Correlation analysis and feature engineering

### 2. Revenue Forecasting

Historical monthly revenue was analysed using seasonal decomposition, stationarity testing and autocorrelation analysis.

Multiple ARIMA configurations were evaluated, with ARIMA(1,1,2) selected based on the Akaike Information Criterion (AIC).

The first 48 monthly observations were used for training and the remaining 12 for testing.

| Forecasting Metric | Result |
|---|---:|
| Selected model | ARIMA(1,1,2) |
| RMSE | $9,235.17 |
| MAPE | 0.73% |
| 12-month revenue forecast | $15,718,813.24 |
| Expected monthly average | $1,309,901.10 |

![Revenue Forecast](04_arima_forecast.png)

### 3. Customer Churn Prediction

Three classification models were evaluated to identify patterns associated with customer churn:

- Logistic Regression
- Random Forest
- Gradient Boosting

The models used customer engagement, transaction behaviour, contract information and subscription characteristics.

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 99.80% | 0.9947 |
| Random Forest | 100% | 1.0000 |
| Gradient Boosting | 100% | 1.0000 |

Random Forest was selected for customer risk stratification.

The unusually high model performance requires cautious interpretation because the synthetic data and retrospective features may introduce target leakage.

![Churn Analysis](07_churn_analysis.png)

![Model Evaluation](08_churn_model_evaluation.png)

### 4. Customer Risk Stratification

Customers were evaluated using predicted churn probabilities to identify potential revenue exposure.

| Risk Metric | Result |
|---|---:|
| Customers flagged above 50% probability | 652 |
| Monthly recurring revenue at risk | $166,748 |
| Annualised revenue exposure | $2,000,976 |

These figures represent model-based risk estimates rather than confirmed future revenue losses.

![Risk Stratification](10_risk_stratification.png)

### 5. Cohort and Retention Analysis

Customer cohorts were analysed to understand retention patterns and revenue contributions over time.

The analysis provides a basis for evaluating customer onboarding, engagement and retention strategies.

![Cohort Retention](11_cohort_retention.png)

### 6. Customer Segmentation

RFM analysis was used to evaluate customers based on:

- **Recency:** Time since the most recent transaction
- **Frequency:** Number of transactions
- **Monetary value:** Total customer spending

K-Means clustering was also applied to identify five customer groups among active customers based on financial and engagement characteristics.

![RFM Analysis](13_rfm_analysis.png)

### 7. Customer Lifetime Value and Profitability

Customer value was assessed across business segments, subscription plans and geographic markets.

Small Business generated the highest estimated total gross profit, while Mid-Market recorded the highest average customer lifetime value.

![Customer Lifetime Value](14_clv_analysis.png)

![Profitability Dashboard](15_profitability_dashboard.png)

## Key Performance Indicators

| Business Metric | Result |
|---|---:|
| Total historical revenue | $35,834,169.55 |
| Monthly recurring revenue | $1,160,806 |
| Annual recurring revenue | $13,929,672 |
| Six-month revenue growth | 13.26% |
| Overall churn rate | 13.12% |
| Average customer lifetime | 26.9 months |
| Average historical customer value | $7,166.83 |
| Median historical customer value | $2,907.19 |
| Estimated CLV-to-CAC ratio | 14.33x |
| Estimated acquisition payback period | 5 months |

The acquisition-related metrics assume a customer acquisition cost of $500.

The notebook uses cumulative historical customer revenue as a proxy for customer lifetime value rather than estimating discounted future cash flows.

[View Complete KPI Summary](kpi_summary.txt)

## Key Business Findings

- Historical revenue reached approximately $35.83 million, with revenue growth of 13.26% over the latest six-month period.
- The ARIMA model forecast approximately $15.72 million in revenue for the following 12 months.
- Customer risk scoring flagged 652 customers, representing approximately $2 million in annualised revenue exposure.
- Small Business contributed the highest estimated total gross profit, while Mid-Market showed the highest average customer value.
- Customer segmentation highlighted differences in revenue contribution, engagement and support requirements.

## Business Recommendations

- Validate churn risk scores before using them to prioritise customer retention campaigns.
- Monitor declining customer engagement and increasing support requirements.
- Develop retention strategies tailored to different customer segments.
- Incorporate revenue forecasts into budgeting and resource allocation.
- Track cohort-level retention to evaluate onboarding effectiveness.
- Regularly update forecasting and customer risk models as new data becomes available.

## Project Limitations

- The analysis uses synthetic data and does not represent the actual financial performance of a company.
- Churn model performance may be inflated by retrospective features such as customer lifetime, transaction frequency and recency.
- A time-based validation approach using only information available before churn would provide a more reliable assessment.
- Revenue forecasts were evaluated on a single historical holdout period.
- Prophet was included as an optional forecasting approach but was not executed because the library was unavailable.
- Profitability estimates assume a 70% gross margin.
- Customer acquisition metrics rely on an assumed acquisition cost rather than observed expenditure.

## Repository Structure

```text
predictive-financial-analytics/
│
├── financial_analytics.ipynb
├── financial_customers.csv
├── financial_transactions.csv
├── monthly_revenue.csv
├── at_risk_customers.csv
├── rfm_segmentation.csv
├── kpi_summary.txt
├── PNG visualisations
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/Kritidimpi1998/predictive-financial-analytics.git
cd predictive-financial-analytics
```

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

Open the notebook:

```bash
jupyter notebook financial_analytics.ipynb
```

[View the Complete Analysis Notebook](financial_analytics.ipynb)

## Future Improvements

- Implement time-based churn prediction and leakage-free feature engineering.
- Evaluate forecasting models using rolling-window validation.
- Compare ARIMA with Prophet and other forecasting methods.
- Develop a forward-looking customer lifetime value model.
- Build an interactive dashboard for financial and customer performance monitoring.

## Learning Outcomes

This project provided practical experience in connecting predictive analytics with business planning, interpreting financial performance indicators, evaluating machine learning models and translating analytical findings into business recommendations.

## Author

**Shiwangi Rai**

Business Analytics | Predictive Analytics | Customer Intelligence

[GitHub Profile](https://github.com/Kritidimpi1998)
