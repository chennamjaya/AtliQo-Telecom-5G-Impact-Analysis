# AtliQo Telecom – DAX Metrics Documentation

This document provides the calculation logic and business interpretation of the DAX measures developed for the AtliQo Telecom 5G Impact Analysis Power BI project.

The measures are organised into three analytical areas:

1. Market Share Analysis
2. City Performance Analysis
3. Plan Revenue Analysis

---

# 1. Market Share Analysis

## 1.1 Weighted Market Share

**Measure Name:** `Weighted Market Share`

**DAX Formula:**

```dax
Weighted Market Share =
VAR CompanyMarketValue =
    SUMX(
        fact_market_share,
        fact_market_share[tmv_city_crores] *
        DIVIDE(fact_market_share[ms_pct], 100)
    )
VAR TotalMarketValue =
    CALCULATE(
        SUMX(
            SUMMARIZE(
                fact_market_share,
                fact_market_share[date],
                fact_market_share[city_code],
                "MarketValue",
                MAX(fact_market_share[tmv_city_crores])
            ),
            [MarketValue]
        ),
        REMOVEFILTERS(fact_market_share[company])
    )
RETURN
    DIVIDE(CompanyMarketValue, TotalMarketValue)
```

**Purpose:**

Calculates market share by weighting each city's market share according to its total market value.

**Calculation Logic:**

1. Multiply the city's total market value by the operator's market share percentage.
2. Divide the market share value by 100 because the source stores values such as 21.20 rather than 0.2120.
3. Aggregate the resulting market value across the selected context.
4. Calculate total market value across the selected cities and dates while removing the company filter.
5. Divide the operator's market value by the total market value.

**Why Weighted Market Share?**

A simple average of city-level market share percentages would give every city equal importance, regardless of market size.

Weighted market share accounts for differences in market value across cities and provides a more representative overall market share calculation.

---

## 1.2 AtliQo Market Share

**Measure Name:** `AtliQo Market Share`

```dax
AtliQo Market Share =
CALCULATE(
    [Weighted Market Share],
    fact_market_share[company] = "AtliQo"
)
```

**Purpose:**

Returns AtliQo's weighted market share by applying a company-level filter.

**Usage:**

Used to analyse AtliQo's market position across different dates and reporting periods.

---

## 1.3 Market Share Before 5G

**Measure Name:** `Market Share Before 5G`

```dax
Market Share Before 5G =
CALCULATE(
    [AtliQo Market Share],
    dim_date[before/after_5g] = "Before 5G"
)
```

**Purpose:**

Calculates AtliQo's weighted market share during the pre-5G reporting period.

**Usage:**

Provides the baseline for comparing market share before and after the 5G launch.

---

## 1.4 Market Share After 5G

**Measure Name:** `Market Share After 5G`

```dax
Market Share After 5G =
CALCULATE(
    [AtliQo Market Share],
    dim_date[before/after_5g] = "After 5G"
)
```

**Purpose:**

Calculates AtliQo's weighted market share during the post-5G reporting period.

**Usage:**

Used alongside the pre-5G measure to evaluate changes in AtliQo's market position.

---

## 1.5 Market Share Change

**Measure Name:** `Market Share Change (pp)`

```dax
Market Share Change (pp) =
[Market Share After 5G] -
[Market Share Before 5G]
```

**Purpose:**

Calculates the difference between AtliQo's post-5G and pre-5G market share.

**Interpretation:**

- Positive value: Market share increased.
- Negative value: Market share decreased.
- Zero: No change.

**Important:** This measure represents a percentage-point difference, not a percentage growth rate.

For example, a movement from 20% to 18% represents a decline of 2 percentage points.

---

## 1.6 Competitor Market Share Before 5G

**Measure Name:** `Competitor Market Share Before 5G`

```dax
Competitor Market Share Before 5G =
CALCULATE(
    [Weighted Market Share],
    REMOVEFILTERS(dim_date[before/after_5g]),
    dim_date[before/after_5g] = "Before 5G"
)
```

**Purpose:**

Calculates the weighted market share of the selected telecom operator during the pre-5G period.

**Usage:**

Used in the competitor comparison visual to compare operators before the 5G launch.

---

## 1.7 Competitor Market Share After 5G

**Measure Name:** `Competitor Market Share After 5G`

```dax
Competitor Market Share After 5G =
CALCULATE(
    [Weighted Market Share],
    REMOVEFILTERS(dim_date[before/after_5g]),
    dim_date[before/after_5g] = "After 5G"
)
```

**Purpose:**

Calculates the weighted market share of the selected telecom operator during the post-5G period.

**Usage:**

Used alongside the pre-5G competitor measure to compare market share across operators.

---

# 2. City Performance Analysis

## 2.1 Cities Losing Market Share

**Measure Name:** `Cities Losing Market Share`

```dax
Cities Losing Market Share =
VAR CityResults =
    ADDCOLUMNS(
        VALUES(dim_cities[city_code]),
        "MarketChange",
        CALCULATE([Market Share Change (pp)])
    )
RETURN
    COUNTROWS(
        FILTER(
            CityResults,
            NOT ISBLANK([MarketChange])
                && [MarketChange] < 0
        )
    )
```

**Purpose:**

Counts the number of cities where AtliQo experienced a decline in market share after the 5G launch compared with the pre-5G period.

**Calculation Logic:**

1. Retrieves the distinct city codes in the current filter context.
2. Calculates market share change for each city.
3. Excludes cities where the result is blank.
4. Filters cities with a negative market share change.
5. Counts the remaining cities.

**Interpretation:**

A higher value indicates that more cities experienced a decline in AtliQo's market share.

This measure is useful for understanding the geographical distribution of market share losses.

---

# 3. Plan Revenue Analysis

## 3.1 Total Plan Revenue

**Measure Name:** `Total Plan Revenue`

```dax
Total Plan Revenue =
SUM(fact_plan_revenue[plan_revenue_crores])
```

**Purpose:**

Calculates the total revenue generated across the available mobile plans.

**Usage:**

Used in the overall plan revenue KPI, plan ranking visual, revenue contribution chart and monthly revenue trend.

---

## 3.2 Plan Revenue Before 5G

**Measure Name:** `Plan Revenue Before 5G`

```dax
Plan Revenue Before 5G =
CALCULATE(
    [Total Plan Revenue],
    dim_date[before/after_5g] = "Before 5G"
)
```

**Purpose:**

Calculates total plan revenue for the pre-5G reporting period.

**Usage:**

Provides the baseline for comparing plan revenue before and after the 5G launch.

---

## 3.3 Plan Revenue After 5G

**Measure Name:** `Plan Revenue After 5G`

```dax
Plan Revenue After 5G =
CALCULATE(
    [Total Plan Revenue],
    dim_date[before/after_5g] = "After 5G"
)
```

**Purpose:**

Calculates total plan revenue for the post-5G reporting period.

**Usage:**

Used to understand how plan revenue changed in the post-5G reporting period.

---

## 3.4 Plan Revenue Change %

**Measure Name:** `Plan Revenue Change %`

```dax
Plan Revenue Change % =
DIVIDE(
    [Plan Revenue After 5G] -
    [Plan Revenue Before 5G],
    [Plan Revenue Before 5G]
)
```

**Purpose:**

Calculates the percentage change in plan revenue between the pre-5G and post-5G periods.

**Calculation Logic:**

1. Subtracts pre-5G revenue from post-5G revenue.
2. Divides the difference by pre-5G revenue.
3. Uses `DIVIDE()` to handle division-by-zero cases safely.

**Interpretation:**

- Positive percentage: Plan revenue increased.
- Negative percentage: Plan revenue decreased.
- Zero percentage: No change.

---

# 4. DAX Functions Used

| DAX Function | Application in the Project |
|---|---|
| `SUM()` | Aggregating total plan revenue |
| `SUMX()` | Performing row-level weighted market share calculations |
| `CALCULATE()` | Evaluating measures under specific filter conditions |
| `DIVIDE()` | Performing safe division |
| `REMOVEFILTERS()` | Removing selected filters during competitor comparisons |
| `SUMMARIZE()` | Grouping market value by date and city |
| `MAX()` | Retrieving the city-level market value within the grouped calculation |
| `VALUES()` | Retrieving distinct city codes |
| `ADDCOLUMNS()` | Adding calculated market share results to city-level data |
| `FILTER()` | Identifying cities with negative market share movement |
| `COUNTROWS()` | Counting cities that meet the specified condition |
| `ISBLANK()` | Excluding blank market share results |

---

# 5. Metric Interpretation and Data Considerations

### Market Share

Market share measures are calculated using market-value weighting. The source `ms_pct` values are stored as percentage points, so the weighted calculation divides them by 100 before multiplying by total market value.

### Percentage Points vs Percentage Change

These are different concepts:

- **Percentage-point change:** Difference between two percentage values.
- **Percentage change:** Difference divided by the original value, expressed as a percentage.

The project uses percentage-point change for market share movement and percentage change for plan revenue comparison.

### Reporting Periods

The analysis compares records classified as Before 5G and After 5G.

May 2022 is absent from the available source data. No values have been created or assumed for this missing month.

### Plan Revenue Scope

The plan revenue fact table supports revenue analysis. It does not provide a basis for calculating plan-level subscriber counts, ARPU or churn.

---

## 6. Summary

The DAX measures developed in this project support three main analytical objectives:

1. **Market Share Analysis:** Evaluate AtliQo's competitive position and compare operator market share across reporting periods.
2. **City Performance Analysis:** Identify geographical differences and count cities experiencing market share declines.
3. **Plan Revenue Analysis:** Compare revenue across mobile plans and evaluate changes between the pre-5G and post-5G periods.

Together, these measures provide the calculation layer behind the AtliQo Telecom Power BI dashboard.

**Project:** AtliQo Telecom – 5G Impact Analysis  
**Tool:** Microsoft Power BI  
**Languages:** DAX  
**Documentation:** GitHub Markdown
