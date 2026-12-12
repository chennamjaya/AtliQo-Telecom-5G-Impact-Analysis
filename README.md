# AtliQo Telecom – 5G Impact Analysis | Power BI

## Project Overview

This project analyses the business performance of AtliQo Telecom before and after the launch of its 5G services in May 2022.

The objective is to evaluate how the introduction of 5G relates to changes in key business performance indicators, market share, city-level performance and plan-wise revenue.

Using Power BI, I developed an interactive three-page dashboard that enables stakeholders to explore performance trends, compare pre-5G and post-5G periods, and understand differences across markets, cities and mobile plans.

The report focuses on presenting historical performance through clear KPIs, comparisons and visual analysis.

---

## Business Problem

The launch of 5G represents an important milestone for a telecommunications company. However, understanding its business impact requires looking beyond the technology launch itself.

AtliQo Telecom needed a consolidated view of its business performance to examine:

- How key business performance indicators changed after the 5G launch.
- How AtliQo's market share evolved compared with competing operators.
- Which cities experienced changes in market share.
- How plan-wise revenue was distributed across different mobile plans.
- How revenue trends differed between the pre-5G and post-5G periods.

The objective of this analysis was to organise these performance indicators into an interactive Power BI report.

---

## Project Objectives

1. Compare business performance before and after the 5G launch.
2. Analyse monthly performance trends across the available reporting period.
3. Evaluate AtliQo's market share against competing telecom operators.
4. Identify city-level market share movements.
5. Compare revenue contribution across mobile plans.
6. Build an interactive dashboard with consistent KPIs, filters and visualisations.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and reporting |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPI development |
| Data Modelling | Relationships between fact and dimension tables |
| Power BI Service | Publishing and sharing the report |

---

## Data Model

The project uses a dimensional data model with fact and dimension tables.

### Dimension Tables

- **dim_date:** Contains date-related information, including date, month name, before/after 5G classification and time period.
- **dim_cities:** Contains city-related information used for geographical analysis.
- **dim_plan:** Contains mobile plan information used for plan-level revenue analysis.

### Fact Tables

- **fact_atliqo_metrics:** Contains AtliQo's business performance metrics.
- **fact_market_share:** Contains market share and total market value information across telecom operators and cities.
- **fact_plan_revenue:** Contains plan-wise revenue information.

The model connects the fact tables to the relevant dimension tables to support filtering and cross-analysis.

### Data Modelling Approach

A dimensional modelling approach was used to organise the data and support analysis across different business dimensions.

The date, city and plan dimensions allow report users to explore performance by reporting period, geographical location and mobile plan.

---

## Dashboard Pages

The report contains three interactive pages.

### 1. Executive Summary

The Executive Summary provides an overview of AtliQo Telecom's business performance.

It brings the key performance indicators together in one place, allowing users to compare overall performance across the available reporting periods.

**Key elements:**
- High-level KPI cards.
- Before and after 5G performance comparison.
- Monthly business performance trends.
- Summary-level visualisations.
- Interactive filters for exploring the data.

**Purpose:** Provide stakeholders with a consolidated view of business performance and changes observed after the 5G launch.

### 2. Market & City Performance

This page focuses on AtliQo's competitive position and geographical market performance.

**Key elements:**
- Monthly market share trend across telecom operators.
- Competitor market share comparison before and after 5G.
- City-level performance matrix.
- City-wise market share movement.
- Cities losing market share KPI.

**Purpose:** Understand how AtliQo's market share changed over time, compare its position against competitors and examine variations across cities.

### 3. Plan Analysis

This page analyses revenue generated across different mobile plans.

**Key elements:**
- Top plans by revenue.
- Plan revenue comparison before and after 5G.
- Monthly plan revenue trend.
- Revenue contribution by plan.
- Total plan revenue KPI.
- Revenue before and after 5G KPIs.
- Plan revenue change percentage.

**Purpose:** Understand how revenue is distributed across mobile plans and compare plan revenue performance across the two reporting periods.

---

## Key DAX and Analytical Concepts

The project uses DAX measures to calculate business metrics dynamically based on report filters and selections.

Some of the analytical concepts implemented include:

- Aggregation of revenue across mobile plans.
- Before and after 5G period comparisons.
- Percentage change calculations.
- Weighted market share calculations.
- City-level market share movement.
- Competitor-level market share comparison.
- Dynamic KPI calculations based on filter context.

For detailed explanations and formulas, refer to [Metrics Documentation](Metrics_Documentation.md).

---

## Key Analytical Observations

The dashboard enables users to examine several aspects of AtliQo's performance:

- Changes in overall business KPIs between the pre-5G and post-5G periods.
- Monthly movements in market share across telecom operators.
- Differences in competitor market share between the two periods.
- Cities where AtliQo experienced a decline in market share.
- Revenue concentration across the leading mobile plans.
- Changes in plan revenue between the two reporting periods.

These observations are intended to support historical performance analysis. The dashboard presents associations and changes across the reporting periods; it does not independently establish that the 5G launch caused those changes.

---

## Important Data Considerations

- The 5G launch took place in May 2022.
- May 2022 is absent from the available source data, so the report does not create or assume values for that month.
- The `ms_pct` field in `fact_market_share` stores percentage-point values (for example, 21.20 represents 21.20%). The weighted market share calculation accounts for this by dividing the value by 100.
- The plan revenue analysis is based on the available `fact_plan_revenue` data. It should not be interpreted as a plan subscriber, ARPU or churn analysis.

---

## Interactive Features

The Power BI report includes:

- Date and month filters.
- City filters.
- Reporting-period filters.
- Cross-filtering between relevant visuals.
- KPI cards and comparative charts.
- Conditional formatting in analytical tables.
- Consistent report navigation and visual styling.

These features allow users to explore the report from different business perspectives.

---

## Project Learnings

Working on this project helped me strengthen my understanding of:

- Preparing and transforming data using Power Query.
- Designing relationships between fact and dimension tables.
- Building DAX measures for business performance analysis.
- Using filter context and `CALCULATE()` for period comparisons.
- Implementing weighted calculations for market share.
- Creating interactive dashboards with multiple analytical pages.
- Presenting business information in a structured and accessible way.

One of the important challenges was ensuring that percentage-based calculations were interpreted correctly and that market share was weighted appropriately rather than simply averaged across cities.

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | Project overview and documentation |
| `Metrics_Documentation.md` | DAX measures and metric explanations |
| `AtliQo_Telecom_Analysis.pbix` | Power BI report file, if included |
| `Screenshots/` | Dashboard screenshots |

---

## Conclusion

This project brings together business performance, competitive market analysis, city-level insights and plan revenue analysis in a single Power BI report.

It demonstrates how data modelling, Power Query and DAX can be used to transform raw telecom data into an interactive analytical solution.

**Developed using Power BI | Power Query | DAX**

