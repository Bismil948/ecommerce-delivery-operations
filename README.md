# E-commerce Delivery Operations Analysis

An exploratory data analysis and business intelligence project investigating delivery performance, operational bottlenecks, and customer satisfaction in an e-commerce business.

## Project Overview

Reliable delivery is essential to customer satisfaction and operational efficiency. This project analyses approximately 100,000 orders from the Brazilian E-Commerce Public Dataset (Olist) to identify delivery delays, evaluate operational performance, and uncover opportunities for improvement.

The analysis uses Python for data cleaning and exploration and Power BI for interactive performance reporting.

## Business Objectives

- Evaluate overall delivery performance and late delivery rates.
- Identify geographical and monthly patterns in delivery delays.
- Investigate bottlenecks across different delivery stages.
- Understand the relationship between delivery reliability and customer satisfaction.
- Develop actionable recommendations to improve operations.

## Tools & Technologies

- **Python:** Data analysis and manipulation
- **Pandas, NumPy:** Data cleaning and transformation
- **Power BI:** Interactive dashboard and data visualisation
- **Jupyter Notebook:** Exploratory analysis

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains approximately 100,000 orders from 2016–2018, covering orders, customers, sellers, payments, products, delivery information, and reviews.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Delivered orders | 96,478 |
| Late delivery rate | 8.12% |
| Average delivery time | 12.56 days |
| Average approval time | 0.40 days |
| Average dispatch time | 2.85 days |
| Average transportation time | 9.36 days |
| Average review score (late orders) | 2.56 / 5 |
| Average review score (on-time orders) | 4.29 / 5 |

## Key Findings

### 1. Transportation is the primary operational bottleneck

Transportation accounts for the largest share of average delivery time, at 9.36 days, compared with 2.85 days for dispatch and 0.40 days for approval.

### 2. Delivery performance varies geographically

Some states experience considerably higher late delivery rates than others. Alagoas (AL) recorded a late delivery rate of approximately 23.93%, while São Paulo (SP), despite its much larger order volume, recorded approximately 5.91%.

### 3. Significant monthly fluctuations in delivery performance

March 2018 recorded a late delivery rate of 21.36%, indicating a period of particularly poor delivery performance.

### 4. Late deliveries are associated with lower customer satisfaction

Orders delivered late received an average review score of 2.56, compared with 4.29 for orders delivered on time.

## Management Recommendations

- Investigate transportation delays and carrier performance.
- Improve dispatch coordination and order handover efficiency.
- Prioritise operational improvements in states with consistently high late delivery rates.
- Monitor monthly delivery KPIs to identify performance deterioration early.
- Track customer satisfaction alongside delivery reliability.

## Dashboard

The Power BI dashboard provides an overview of delivery operations through:

- Monthly late delivery trends.
- State-wise late delivery rates.
- Average time across delivery stages.
- Customer satisfaction by delivery status.
- Delivered order volume by state.

**Dashboard screenshot:** Add your Power BI dashboard image here.

## Project Structure

```text
Ecommerce_Operations_Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_data_exploration.ipynb
│
├── sql/
│
├── dashboard/
│
├── reports/
│
└── README.md
```

## Limitations

- The dataset represents historical transactions from 2016–2018.
- Invalid timestamps were excluded from delivery-stage duration analysis.
- The relationship between delivery performance and review scores indicates an association, not necessarily causation.

## Conclusion

This project demonstrates how e-commerce operational data can be transformed into actionable business insights. By identifying delivery bottlenecks, geographical variations, and customer satisfaction patterns, the analysis provides a foundation for improving delivery reliability and operational performance.

## Dashboard Preview

## Dashboard

![E-commerce Delivery Dashboard](reports/dashboard.png)
