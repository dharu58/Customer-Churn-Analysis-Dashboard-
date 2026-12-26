# Customer Churn Analysis Dashboard

An interactive business intelligence dashboard for exploring telecom-style customer churn, pricing sensitivity, contract stickiness, payment methods, and internet service segments.

<!-- Replace the path below with your actual committed screenshot path (e.g., assets/dashboard.png) -->
![Customer Churn Analysis Dashboard](visuals/dashboard.png)

## Overview

This project visualizes customer retention and attrition across encoded categorical attributes (`Churn`, `Contract`, `PaymentMethod`, and `InternetService`) alongside monthly billing to highlight segments at higher risk of leaving.

> **Data Quality Note (From Current Preview):** The **Churn Rate** card currently renders `187K%`, which indicates a measure/aggregation or formatting issue (for example, double-counting or formatting a non-percentage sum as `%`). Categorical dimensions are also displayed as numeric codes (`0`, `1`, `2`) and should be mapped to labels in the semantic layer or report visuals.

## Key Metrics (From Preview)

| Metric | Displayed Value | Notes |
| :--- | :--- | :--- |
| **Total Customers** | `7K` | Rounded headline count |
| **Churned Customers** | `5K` (Retained) / See report | Verify KPI card labels & filters before publishing |
| **Churn Rate** | `187K%` | **Needs DAX/formula fix** (verify numerator/denominator) |

## Dashboard Breakdown

- **Average of MonthlyCharges by Churn:** Compares average monthly spend between retained (`0`) and churned (`1`) customers (higher average monthly charges appear on the churned cohort in the preview).
- **Total Customers by Contract and Churn:** Stacked horizontal bar chart comparing customer volume and churn across contract tiers (`0`, `1`, `2`), with the heaviest volume and churn concentrated in tier `0`.
- **Total Customers by PaymentMethod and Churn:** Clustered column chart breaking down churned vs. retained customers across payment methods, highlighting a pronounced churn spike in segment `2`.
- **Total Customers by InternetService:** Donut chart showing customer share across service tiers (`1`: ~44.03%, `0`: ~34.36%, `2`: ~21.62%).

## Repository Structure

> Update this tree to match the files in `dharu58/Customer-Churn-Analysis-Dashboard-`.

```text
Customer-Churn-Analysis-Dashboard-/
├── assets/
│   └── dashboard.png          # Dashboard preview image
├── data/
│   └── churn_dataset.csv      # TODO: Source dataset (if shareable)
├── dashboard/
│   └── churn_dashboard.pbix   # TODO: Power BI / Tableau / workbook file
└── README.md
