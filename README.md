# Power BI Analytics Dashboards — Enterprise BI Portfolio

> Production Power BI dashboards built across automotive, financial services, and mobility sectors — covering risk analytics, demand forecasting, campaign ROI, and operational KPIs for Daimler Trucks, SBI Cards, and Hyundai AutoEver.

---

## Overview

This repository documents the design approach, DAX patterns, and architecture decisions behind enterprise Power BI dashboards deployed at scale. Dashboards here are used by C-level leadership, procurement teams, and credit strategy teams in live production environments.

**10+ dashboards built and maintained across 3 major clients.**

---

## Dashboards Built

### 1. Demand Forecast Dashboard — Daimler Trucks AG
**Purpose:** Show predicted vs actual parts demand by truck variant, region, and supplier

**Key Features:**
- 4-week rolling forecast with confidence intervals
- Drill-through by region → model → supplier
- Procurement alert flags (demand spike / shortage risk)
- Weekly auto-refresh via Python pipeline

**DAX Highlights:**
```dax
-- Forecast vs Actual Variance %
Variance % =
DIVIDE(
    [Actual Demand] - [Forecasted Demand],
    [Forecasted Demand],
    0
)

-- Rolling 4-week average
Rolling 4W Avg =
AVERAGEX(
    DATESINPERIOD(Calendar[Date], LASTDATE(Calendar[Date]), -28, DAY),
    [Total Demand]
)
```

---

### 2. Risk & Portfolio Dashboard — SBI Cards
**Purpose:** Track portfolio quality, delinquency trends, and cost optimization for senior credit leadership

**Key Features:**
- Delinquency bucket analysis (DPD 0–30, 30–60, 60–90, 90+)
- Portfolio quality scorecard with month-on-month trend
- Churn and retention cohort analysis
- Row Level Security (RLS) by business unit

**DAX Highlights:**
```dax
-- Delinquency Rate by Bucket
Delinquency Rate =
DIVIDE(
    CALCULATE([Total Accounts], Accounts[DPD_Bucket] = "30-60"),
    [Total Active Accounts],
    0
)

-- Month on Month Change
MoM Change % =
DIVIDE(
    [Current Month Revenue] - [Prior Month Revenue],
    [Prior Month Revenue],
    0
)
```

**Performance Optimisation:**
- Materialized views in Azure SQL reduced refresh time by **50%**
- Indexed tables on delinquency bucket + date columns
- Import mode with scheduled 6-hour refresh

---

### 3. Campaign ROI & Sales Dashboard — Hyundai AutoEver
**Purpose:** Evaluate campaign effectiveness, discount leakage, and revenue trends for sell-side analytics

**Key Features:**
- Campaign ROI by product line and region
- Discount leakage waterfall chart
- Revenue trend with YoY and MoM comparison
- Operational productivity KPIs by team

**DAX Highlights:**
```dax
-- Campaign ROI
Campaign ROI =
DIVIDE(
    [Campaign Revenue] - [Campaign Cost],
    [Campaign Cost],
    0
)

-- Discount Leakage
Discount Leakage =
[List Price Revenue] - [Actual Revenue]

-- YoY Growth
YoY Growth % =
DIVIDE(
    [Current Year Revenue] - [Prior Year Revenue],
    [Prior Year Revenue],
    0
)
```

---

## Design Principles

### 1. Performance First
- Always use Import mode over DirectQuery where data freshness allows
- Pre-aggregate in SQL/views before loading into Power BI
- Avoid calculated columns — use measures instead
- Use variables in DAX to avoid repeated evaluation

```dax
-- Good: Use VAR to avoid recalculating
Revenue Variance =
VAR CurrentRev = [Current Month Revenue]
VAR PriorRev   = [Prior Month Revenue]
RETURN
    DIVIDE(CurrentRev - PriorRev, PriorRev, 0)
```

### 2. Row Level Security (RLS)
```dax
-- Dynamic RLS by user email
[Region] = LOOKUPVALUE(
    UserRegionMap[Region],
    UserRegionMap[Email], USERPRINCIPALNAME()
)
```

### 3. Consistent Naming Conventions
```
Measures:      [Total Revenue], [Avg Order Value], [Churn Rate]
Columns:       Region, ProductID, TransactionDate
Tables:        fact_Sales, dim_Product, dim_Calendar
Hidden fields: _key columns, bridge tables
```

---

## Tech Stack

| Tool | Usage |
|------|-------|
| Power BI Desktop | Report development |
| Power BI Service | Publishing & sharing |
| DAX | Measures and calculations |
| SQL Server / Azure SQL | Data source |
| Power Automate | Refresh triggers |
| Git | Version control for .pbix files |

---

## Key Files

```
├── daimler/
│   └── demand_forecast_dashboard.pbix
├── sbi_cards/
│   └── risk_portfolio_dashboard.pbix
├── hyundai/
│   └── campaign_roi_dashboard.pbix
├── dax_patterns/
│   ├── time_intelligence.dax
│   ├── rls_patterns.dax
│   └── variance_calculations.dax
├── sql_views/
│   └── optimized_views.sql
└── README.md
```

---

## Author

**Lakshay Ahlawat** — Senior Data Analyst & Engineer
[github.com/lakshayahlawat100-bit](https://github.com/lakshayahlawat100-bit)
