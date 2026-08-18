# Revenue Cycle Performance Dashboard

An interactive Tableau dashboard analyzing healthcare revenue cycle performance from 2021–2025, with a focus on denial trends, operating margin, payer performance, claim denial causes, and payer mix.

![Revenue Cycle Performance Dashboard](revenue-cycle-dashboard.png)

## Project Overview

This project demonstrates how healthcare revenue cycle data can be transformed into an executive-level dashboard for monitoring financial and operational performance.

The dashboard was designed to answer several key questions:

- How has the overall claim denial rate changed over time?
- How does the denial rate compare with an industry benchmark?
- How has operating margin changed alongside denial performance?
- Which payer types have the highest denial rates?
- What are the primary causes of claim denials?
- How has the organization's payer mix changed over time?

## Key Performance Indicators

| KPI | 2025 Q4 |
|---|---:|
| Denial Rate | 11.2% |
| Operating Margin | 2.5% |
| Clean Claim Rate | 91.0% |

The dashboard also includes a **≤5% denial-rate benchmark** to provide context for current performance.

## Key Findings

### 1. Denial rates remain elevated

The denial rate increased substantially from 2021 through 2024 before improving during 2025. Despite the recent decline, the rate remained **11.2% in 2025 Q4**, well above the ≤5% benchmark displayed in the dashboard.

### 2. Operating margin declined

Operating margin fell considerably over the analysis period, reaching its lowest point in late 2024 before recovering to **2.5% in 2025 Q4**.

### 3. Medicare Advantage has the highest denial rate

Among payer types, **Medicare Advantage had the highest denial rate at 17%**, followed by **Medicaid at 14%**.

### 4. Coding and authorization are major denial drivers

The two largest causes of claim denials were:

- **Coding Errors — 28%**
- **Authorization Issues — 24%**

Together, these categories represent **52% of total denials**, suggesting that improvements in coding accuracy and authorization workflows could address a substantial portion of denial activity.

### 5. Payer mix shifted toward Medicare Advantage

Medicare Advantage increased from **10% of payer mix in 2021 to 22% in 2025**, while Commercial decreased from **45% to 35%** over the same period.

This shift is particularly notable because Medicare Advantage also had the highest payer-specific denial rate in the dataset.

## Dashboard Features

The Tableau dashboard includes:

- Executive KPI cards
- Quarterly denial-rate trend analysis
- Industry benchmark reference line
- Operating-margin trend analysis
- Denial rates by payer
- Primary causes of claim denials
- Five-year payer-mix analysis
- Interactive tooltips and dashboard filtering

## Business Recommendations

Based on the dashboard findings, potential revenue cycle improvement priorities include:

1. **Strengthen coding accuracy** through targeted coding audits, education, and documentation improvement.
2. **Improve prior authorization workflows** to reduce preventable authorization-related denials.
3. **Monitor Medicare Advantage performance** given its high denial rate and increasing share of payer mix.
4. **Track denial trends by payer and cause** to identify recurring issues and prioritize interventions.
5. **Continue monitoring operating margin alongside denial performance** to evaluate the financial impact of revenue cycle improvements.

## Data

This project uses a **simulated healthcare revenue cycle dataset** created for portfolio and educational purposes. The data does not represent an actual healthcare organization and does not contain protected health information (PHI).

The dataset includes quarterly performance measures from 2021–2025, including denial rates, operating margin, payer-specific denial rates, denial causes, and payer mix.

## Tools & Skills Demonstrated

- Tableau
- Healthcare revenue cycle analytics
- Data visualization and dashboard design
- KPI development
- Trend and payer analysis
- Data storytelling
- Business intelligence
- Healthcare financial performance analysis

## Repository Structure

```text
revenue-cycle-performance-dashboard/
│
├── README.md
├── Revenue Cycle Performance Dashboard.twbx
├── revenue-cycle-dashboard.png
└── data/
    └── Revenue_Cycle_Dataset.xlsx
```

## Project Purpose

This project was developed as a healthcare analytics portfolio project to demonstrate the use of Tableau for translating revenue cycle data into actionable operational and financial insights.
