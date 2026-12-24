# 🎨 Asian Paints Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black&style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-40%20Measures-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![CSV](https://img.shields.io/badge/Data-CSV%2011%20files-orange?style=for-the-badge)
![Pages](https://img.shields.io/badge/Report%20Pages-5-8A2BE2?style=for-the-badge)
![Period](https://img.shields.io/badge/Data%20Period-2022--2025-1F6FEB?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Project-Portfolio-E91E63?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

An interactive **Power BI** report that analyses sales, profit, targets, products, dealers and inventory across India.

**Author:** [Vishakha Maisuriya](https://github.com/vishakhamaisuriya17-hub) · **Tools:** Power BI Desktop, Power Query, DAX · **Data:** CSV files, 2022 to 2025

> Academic / portfolio project built on sample data. It is not official Asian Paints data and is not affiliated with the company.

📥 **[Download the Power BI file (Google Drive)](https://drive.google.com/file/d/1b43T61nORAhuhZNVYBvlVcA7AVclTm_5/view?usp=sharing)**

🔗 **[GitHub Repository](https://github.com/vishakhamaisuriya17-hub/ASIAN-PAINTS-SALES-PERFORMANCE-DASHBOARD)**

## Contents

- [Objective](#objective)
- [Headline KPIs](#headline-kpis)
- [Dashboard Pages](#dashboard-pages)
- [Data Model](#data-model)
- [Relationships](#relationships)
- [Calculated Tables and Columns](#calculated-tables-and-columns)
- [DAX Measures](#dax-measures)
- [How to Run](#how-to-run)
- [Data Notes and Limitations](#data-notes-and-limitations)

## Objective

To give one place to answer these questions:

- How much revenue and profit is the business making, and how does it compare with target?
- Which regions, states, categories and products contribute the most?
- How are dealers performing, and what do their visits look like?
- How do results change month to month and year to year?

## Headline KPIs

All dates, no filters applied.

| Total Revenue | Total Profit | Profit Margin | Orders | Dealers | Products | Target Achievement |
|---:|---:|---:|---:|---:|---:|---:|
| ₹701.66 Cr | ₹228.03 Cr | 32.50% | 3,00,000 | 5,000 | 500 | 9.29% |

## Dashboard Pages

The report has five pages, linked by navigation buttons.

### 1. Executive Overview

A one-page summary of sales performance.

![Executive Overview](Sceenshots/Executive-Overview.png)

- KPI cards: Revenue, Profit, Profit Margin %, Orders, Target Achievement %
- Monthly revenue trend and revenue vs target combo chart
- Revenue by category (treemap) and by region (map)
- Executive scorecard by product category
- Slicers: Product Category, Dealer Type, State, Zone, Region, Date Range

### 2. Regional Performance

Compares performance across Region, Zone, State and City.

![Regional Performance](Sceenshots/Regional-Performance.png)

- KPI cards for revenue, profit, margin, orders and target achievement
- Filled map and region ranking with contribution %
- Top 10 states by revenue
- Revenue vs target by region
- Profit margin % heatmap by state and region
- Slicers: Region, Zone, State, City, Date Range

### 3. Product Analytics

Looks at categories, sub-categories and individual products.

![Product Analytics](Sceenshots/Product-Analytics.png)

- KPI cards: Revenue, Profit, Margin %, Total Products, Avg Inventory Turnover
- Top 10 products by revenue and by profit
- Category revenue and contribution table, plus donut chart
- Inventory turnover by category
- Revenue vs profit scatter by category
- Slicers: Category, Sub Category, Product Name, Date Range

### 4. Dealer Performance

Tracks dealer revenue, visits and locations.

![Dealer Performance](Sceenshots/Dealer-Performance.png)

- KPI cards: Revenue, Profit, Total Dealers, Orders, Avg Revenue per Dealer
- Top 10 dealers and revenue range distribution
- Monthly orders vs dealer visits
- Visit revenue by visit type
- Revenue, profit and margin by dealer type
- Dealer location map and top 5 cities
- Slicers: Dealer Type, Region, Zone, State, City, Date Range

### 5. Trends & Forecasting

Shows year-to-date results, growth and a short forecast.

![Trends & Forecasting](Sceenshots/Trends-Executive-Overview.png)

- KPI cards: YTD Revenue, YTD Profit, YTD Margin %, YoY Revenue and Profit Growth, Orders
- Monthly revenue and profit trends, FY 2022-23 vs FY 2023-24
- Scorecard matrix: Actual, Target, Ach %, vs PY
- YTD revenue view by financial year
- 6-month revenue forecast
- Monthly YoY revenue and profit growth
- Slicers: Region, Zone, Category, Dealer Type, Date Range

## Data Model

The model has four fact tables that share common dimension tables (a fact constellation, or galaxy schema).

```mermaid
erDiagram
    DimDate ||--o{ FactSales : DateKey
    ProductCostMaster ||--o{ FactSales : ProductID
    DimDealer ||--o{ FactSales : DealerID
    DimCustomer ||--o{ FactSales : CustomerID
    DimRegion ||--o{ FactSales : RegionID
    DimDate ||--o{ FactTargets : DateKey
    DimRegion ||--o{ FactTargets : RegionID
    ProductCostMaster ||--o{ FactTargets : ProductID
    DimDate ||--o{ FactInventory : DateKey
    DimRegion ||--o{ FactInventory : RegionID
    ProductCostMaster ||--o{ FactInventory : ProductID
    DimDate ||--o{ FactDealerVisits : DateKey
    DimDealer ||--o{ FactDealerVisits : DealerID
    DimProduct ||--|| ProductCostMaster : ProductID
    Revenuesort ||--o{ DimDealer : RevenueRange
```

| Table | Type | Rows | Description | Columns in CSV |
|---|---|---:|---|---|
| `FactSales` | Fact | 300,000 | One row per invoice | InvoiceID, DateKey, ProductID, DealerID, CustomerID, RegionID, Quantity, SalesAmount, DiscountAmount, NetSales, CostAmount, ProfitAmount |
| `FactTargets` | Fact | 30,000 | Revenue and profit targets by date, region and product | DateKey, RegionID, ProductID, RevenueTarget, ProfitTarget |
| `FactInventory` | Fact | 100,000 | Opening and closing stock by date, product and region | InventoryID, DateKey, ProductID, RegionID, OpeningStock, ClosingStock |
| `FactDealerVisits` | Fact | 100,000 | One row per dealer visit | VisitID, DateKey, DealerID, SalesRepID, VisitType, RevenueGenerated |
| `DimDate` | Dimension | 1,461 | Calendar, 2022 to 2025 | DateKey, Date, Year, Quarter, Month, MonthName |
| `DimProduct` | Dimension | 500 | Product, category and sub-category | ProductID, ProductName, Category, SubCategory |
| `ProductCostMaster` | Dimension | 500 | Manufacturing, packaging and transport cost per product | ProductID, ManufacturingCost, PackagingCost, TransportationCost |
| `DimDealer` | Dimension | 5,000 | Dealer name, type, city and state | DealerID, DealerName, DealerType, City, State |
| `DimCustomer` | Dimension | 100,000 | Customer name and type | CustomerID, CustomerName, CustomerType |
| `DimRegion` | Dimension | 150 | Region, zone, state and city | RegionID, Region, Zone, State, City |
| `MarketingCampaigns` | Standalone | 1,000 | Campaign budget and spend (no relationship, not used in report visuals) | CampaignID, CampaignName, Budget, Spend |

## Relationships

| # | From | To | Cardinality | Filter direction | Active |
|--:|---|---|---|---|---|
| 1 | `FactSales[DateKey]` | `DimDate[DateKey]` | Many to one | Single | Yes |
| 2 | `FactSales[ProductID]` | `ProductCostMaster[ProductID]` | Many to one | Single | Yes |
| 3 | `FactSales[DealerID]` | `DimDealer[DealerID]` | Many to one | Single | Yes |
| 4 | `FactSales[CustomerID]` | `DimCustomer[CustomerID]` | Many to one | Single | Yes |
| 5 | `FactSales[RegionID]` | `DimRegion[RegionID]` | Many to one | Single | Yes |
| 6 | `FactTargets[DateKey]` | `DimDate[DateKey]` | Many to one | Single | Yes |
| 7 | `FactTargets[RegionID]` | `DimRegion[RegionID]` | Many to one | Single | Yes |
| 8 | `FactTargets[ProductID]` | `ProductCostMaster[ProductID]` | Many to one | Single | Yes |
| 9 | `FactInventory[DateKey]` | `DimDate[DateKey]` | Many to one | Single | Yes |
| 10 | `FactInventory[RegionID]` | `DimRegion[RegionID]` | Many to one | Single | Yes |
| 11 | `FactInventory[ProductID]` | `ProductCostMaster[ProductID]` | Many to one | Single | Yes |
| 12 | `FactDealerVisits[DateKey]` | `DimDate[DateKey]` | Many to one | Single | Yes |
| 13 | `FactDealerVisits[DealerID]` | `DimDealer[DealerID]` | Many to one | Single | Yes |
| 14 | `DimProduct[ProductID]` | `ProductCostMaster[ProductID]` | One to one | Both | Yes |
| 15 | `DimDealer[Revenue Range]` | `Revenuesort[Revenue Range]` | Many to one | Single | Yes |

Power BI's auto date/time feature also adds hidden date tables for `DimDate[Date]` and `DimDate[Month Start]`.

## Calculated Tables and Columns

| Table | How it is made | Purpose |
|---|---|---|
| `Metric` | DAX `DATATABLE` | Row labels for the scorecard matrix |
| `Scorecard Column` | DAX `DATATABLE` | Column labels: Actual, Target, Ach %, vs PY |
| `Revenuesort` | Entered data | Sort order for dealer revenue ranges |

**DimDealer[Revenue Range]**

```dax
Revenue Range =
VAR Revenue = [Dealer Revenue (Lakh)]
RETURN
SWITCH(
    TRUE(),
    Revenue < 5, "<5 Lakh",
    Revenue < 10, "5-10 Lakh",
    Revenue < 15, "10-15 Lakh",
    Revenue < 20, "15-20 Lakh",
    Revenue < 25, "20-25 Lakh",
    Revenue <= 30, "25-30 Lakh",
    ">30 Lakh"
)
```

**DimDealer[Sort Order]**

```dax
Sort Order =
RELATED(RevenueSort[Sort Order])
```

**DimDate[FY]**

```dax
FY =
"FY " &
FORMAT(
    YEAR(DimDate[Date]) - IF(MONTH(DimDate[Date]) < 4, 1, 0),
    "0000"
)
& "-" &
RIGHT(
    FORMAT(
        YEAR(DimDate[Date]) + IF(MONTH(DimDate[Date]) >= 4, 1, 0),
        "0000"
    ),
    2
)
```

**DimDate[Month Start]**

```dax
Month Start =
DATE(
    YEAR(DimDate[Date]),
    MONTH(DimDate[Date]),
    1
)
```

## DAX Measures

The model has **40 measures** in 8 groups. Each group has a summary table followed by the code.

### Core Sales & Profit

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 1 | **Total Revenue (Cr)** | `FactSales` | Net sales in ₹ crore |
| 2 | **Total Profit (Cr)** | `FactSales` | Profit in ₹ crore |
| 3 | **Profit Margin %** | `FactSales` | Profit as a share of revenue |
| 4 | **Total Orders** | `FactSales` | Count of unique invoices |
| 5 | **Total Cost Amount** | `FactSales` | Total cost of goods sold, in rupees |

<details>
<summary><b>View DAX code</b></summary>

**Total Revenue (Cr)** · `FactSales`

```dax
Total Revenue (Cr) =
DIVIDE(SUM(FactSales[NetSales]), 10000000)
```

**Total Profit (Cr)** · `FactSales`

```dax
Total Profit (Cr) =
DIVIDE(SUM(FactSales[ProfitAmount]), 10000000)
```

**Profit Margin %** · `FactSales`

```dax
Profit Margin % =
DIVIDE([Total Profit (Cr)], [Total Revenue (Cr)], 0)
```

**Total Orders** · `FactSales`

```dax
Total Orders =
DISTINCTCOUNT(FactSales[InvoiceID])
```

**Total Cost Amount** · `FactSales`

```dax
Total Cost Amount =
SUM(FactSales[CostAmount])
```

</details>

### Targets & Achievement

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 6 | **Total Revenue Target (Cr)** | `FactTargets` | Revenue target in ₹ crore |
| 7 | **Total Profit Target (Cr)** | `FactTargets` | Profit target in ₹ crore |
| 8 | **Target Achievement %** | `FactTargets` | Revenue as a share of revenue target |
| 9 | **Profit Achievement %** | `FactTargets` | Profit as a share of profit target |
| 10 | **YoY Growth %** | `FactTargets` | Latest calendar year revenue vs the year before |

<details>
<summary><b>View DAX code</b></summary>

**Total Revenue Target (Cr)** · `FactTargets`

```dax
Total Revenue Target (Cr) =
DIVIDE(SUM(FactTargets[RevenueTarget]), 10000000)
```

**Total Profit Target (Cr)** · `FactTargets`

```dax
Total Profit Target (Cr) =
DIVIDE(SUM(FactTargets[ProfitTarget]), 10000000)
```

**Target Achievement %** · `FactTargets`

```dax
Target Achievement % =
DIVIDE([Total Revenue (Cr)], [Total Revenue Target (Cr)], 0)
```

**Profit Achievement %** · `FactTargets`

```dax
Profit Achievement % =
DIVIDE(
    [Total Profit (Cr)],
    [Total Profit Target (Cr)],
    0
)
```

**YoY Growth %** · `FactTargets`

```dax
YoY Growth % =
VAR LastYear = MAX(DimDate[Year])
VAR CurrentSales =
    CALCULATE([Total Revenue (Cr)], DimDate[Year] = LastYear)
VAR PreviousSales =
    CALCULATE(
        [Total Revenue (Cr)],
        REMOVEFILTERS(DimDate[Date]),
        DimDate[Year] = LastYear - 1
    )
RETURN
    DIVIDE(CurrentSales - PreviousSales, PreviousSales)
```

</details>

### Year to Date (financial year ending 31 March)

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 11 | **YTD Revenue (Cr)** | `FactSales` | Revenue from 1 April to the latest date in context |
| 12 | **YTD Profit (Cr)** | `FactSales` | Profit for the financial year to date |
| 13 | **YTD Profit Margin %** | `FactSales` | YTD profit as a share of YTD revenue |
| 14 | **YTD Orders** | `FactSales` | Orders for the financial year to date |
| 15 | **YTD Revenue Cumulative (Cr)** | `FactSales` | YTD revenue used in the area chart |
| 16 | **YTD Revenue Target (Cr)** | `FactTargets` | Revenue target for the financial year to date |
| 17 | **YTD Profit Target (Cr)** | `FactSales` | Profit target for the financial year to date |
| 18 | **YTD Target Achievement %** | `FactTargets` | YTD revenue as a share of YTD target |
| 19 | **YTD Revenue per Dealer (Lakh)** | `DimDealer` | YTD revenue divided by dealer count |

<details>
<summary><b>View DAX code</b></summary>

**YTD Revenue (Cr)** · `FactSales`

```dax
YTD Revenue (Cr) =
CALCULATE(
    [Total Revenue (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Profit (Cr)** · `FactSales`

```dax
YTD Profit (Cr) =
CALCULATE(
    [Total Profit (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Profit Margin %** · `FactSales`

```dax
YTD Profit Margin % =
DIVIDE(
    [YTD Profit (Cr)],
    [YTD Revenue (Cr)],
    0
)
```

**YTD Orders** · `FactSales`

```dax
YTD Orders =
CALCULATE(
    [Total Orders],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Revenue Cumulative (Cr)** · `FactSales`

```dax
YTD Revenue Cumulative (Cr) =
CALCULATE(
    [Total Revenue (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Revenue Target (Cr)** · `FactTargets`

```dax
YTD Revenue Target (Cr) =
CALCULATE(
    [Total Revenue Target (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Profit Target (Cr)** · `FactSales`

```dax
YTD Profit Target (Cr) =
CALCULATE(
    [Total Profit Target (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

**YTD Target Achievement %** · `FactTargets`

```dax
YTD Target Achievement % =
DIVIDE(
    [YTD Revenue (Cr)],
    [YTD Revenue Target (Cr)],
    0
)
```

**YTD Revenue per Dealer (Lakh)** · `DimDealer`

```dax
YTD Revenue per Dealer (Lakh) =
DIVIDE(
    [YTD Revenue (Cr)] * 100,
    [Total Dealers],
    0
)
```

</details>

### Growth (vs same period last year)

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 20 | **Monthly YoY Revenue Growth %** | `FactSales` | Revenue vs the same period last year |
| 21 | **Monthly YoY Profit Growth %** | `FactSales` | Profit vs the same period last year |
| 22 | **YTD YoY Revenue Growth %** | `FactSales` | YTD revenue vs last year's YTD |
| 23 | **YTD YoY Profit Growth %** | `FactSales` | YTD profit vs last year's YTD |

<details>
<summary><b>View DAX code</b></summary>

**Monthly YoY Revenue Growth %** · `FactSales`

```dax
Monthly YoY Revenue Growth % =
VAR CurrentRevenue = [Total Revenue (Cr)]
VAR PreviousRevenue =
    CALCULATE(
        [Total Revenue (Cr)],
        SAMEPERIODLASTYEAR(DimDate[Date]),
        REMOVEFILTERS(DimDate)
    )
RETURN
    DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue)
```

**Monthly YoY Profit Growth %** · `FactSales`

```dax
Monthly YoY Profit Growth % =
VAR CurrentProfit = [Total Profit (Cr)]
VAR PreviousProfit =
    CALCULATE(
        [Total Profit (Cr)],
        SAMEPERIODLASTYEAR(DimDate[Date]),
        REMOVEFILTERS(DimDate)
    )
RETURN
    DIVIDE(CurrentProfit - PreviousProfit, PreviousProfit)
```

**YTD YoY Revenue Growth %** · `FactSales`

```dax
YTD YoY Revenue Growth % =
VAR CurrentSales = [YTD Revenue (Cr)]
VAR PreviousSales =
    CALCULATE(
        [YTD Revenue (Cr)],
        SAMEPERIODLASTYEAR(DimDate[Date])
    )
RETURN
    DIVIDE(CurrentSales - PreviousSales, PreviousSales, 0)
```

**YTD YoY Profit Growth %** · `FactSales`

```dax
YTD YoY Profit Growth % =
VAR CurrentProfit = [YTD Profit (Cr)]
VAR PreviousProfit =
    CALCULATE(
        [YTD Profit (Cr)],
        SAMEPERIODLASTYEAR(DimDate[Date])
    )
RETURN
    DIVIDE(CurrentProfit - PreviousProfit, PreviousProfit, 0)
```

</details>

### Regional Ranking & Contribution

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 24 | **Revenue Rank** | `FactSales` | Ranks selected regions by revenue |
| 25 | **Revenue Contribution %** | `FactSales` | Region share of selected revenue |
| 26 | **State Revenue Rank** | `DimRegion` | Ranks selected states by revenue |
| 27 | **State Revenue Contribution %** | `DimRegion` | State share of the selected states' revenue |

<details>
<summary><b>View DAX code</b></summary>

**Revenue Rank** · `FactSales`

```dax
Revenue Rank =
RANKX(
    ALLSELECTED(DimRegion[Region]),
    [Total Revenue (Cr)],
    ,
    DESC,
    DENSE
)
```

**Revenue Contribution %** · `FactSales`

```dax
Revenue Contribution % =
DIVIDE(
    [Total Revenue (Cr)],
    CALCULATE(
        [Total Revenue (Cr)],
        ALLSELECTED(DimRegion[Region])
    ),
    0
)
```

**State Revenue Rank** · `DimRegion`

```dax
State Revenue Rank =
RANKX(
    ALLSELECTED(DimRegion[State]),
    [Total Revenue (Cr)],
    ,
    DESC,
    DENSE
)
```

**State Revenue Contribution %** · `DimRegion`

```dax
State Revenue Contribution % =
DIVIDE(
    [Total Revenue (Cr)],
    CALCULATE(
        [Total Revenue (Cr)],
        ALLSELECTED(DimRegion[State])
    ),
    0
)
```

</details>

### Dealer Analysis

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 28 | **Total Dealers** | `DimDealer` | Count of unique dealers |
| 29 | **Dealer Revenue (Lakh)** | `DimDealer` | Revenue per dealer in ₹ lakh, used for revenue ranges |
| 30 | **Avg Revenue per Dealer (Lakh)** | `DimDealer` | Average revenue per dealer in ₹ lakh |
| 31 | **Dealer Revenue Rank** | `DimDealer` | Ranks selected dealers by revenue |
| 32 | **Total Dealer Visits** | `FactDealerVisits` | Count of unique visits |
| 33 | **Total Visit Revenue (Cr)** | `FactDealerVisits` | Revenue recorded on dealer visits, in ₹ crore |

<details>
<summary><b>View DAX code</b></summary>

**Total Dealers** · `DimDealer`

```dax
Total Dealers =
DISTINCTCOUNT(DimDealer[DealerID])
```

**Dealer Revenue (Lakh)** · `DimDealer`

```dax
Dealer Revenue (Lakh) =
CALCULATE(
    DIVIDE(SUM(FactSales[NetSales]), 100000),
    ALLEXCEPT(DimDealer, DimDealer[DealerID])
)
```

**Avg Revenue per Dealer (Lakh)** · `DimDealer`

```dax
Avg Revenue per Dealer (Lakh) =
DIVIDE(
    [Total Revenue (Cr)] * 100,
    [Total Dealers]
)
```

**Dealer Revenue Rank** · `DimDealer`

```dax
Dealer Revenue Rank =
RANKX(
    ALLSELECTED(DimDealer[DealerName]),
    [Total Revenue (Cr)],
    ,
    DESC,
    DENSE
)
```

**Total Dealer Visits** · `FactDealerVisits`

```dax
Total Dealer Visits =
DISTINCTCOUNT(FactDealerVisits[VisitID])
```

**Total Visit Revenue (Cr)** · `FactDealerVisits`

```dax
Total Visit Revenue (Cr) =
DIVIDE(
    SUM(FactDealerVisits[RevenueGenerated]),
    10000000
)
```

</details>

### Product & Inventory

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 34 | **Total Products** | `DimProduct` | Count of unique products |
| 35 | **Product Revenue Rank** | `DimProduct` | Overall product rank by revenue |
| 36 | **Revenue Contribution product %** | `DimProduct` | Category share of revenue |
| 37 | **Average Inventory** | `FactInventory` | (Opening stock + closing stock) ÷ 2, summed over rows |
| 38 | **Avg Inventory Turnover** | `FactInventory` | Cost amount divided by average inventory |
| 39 | **Category Inventory Turnover Check** | `FactInventory` | Same logic, used in the category chart |

<details>
<summary><b>View DAX code</b></summary>

**Total Products** · `DimProduct`

```dax
Total Products =
DISTINCTCOUNT(DimProduct[ProductID])
```

**Product Revenue Rank** · `DimProduct`

```dax
Product Revenue Rank =
RANKX(
    ALL(DimProduct),
    [Total Revenue (Cr)],
    ,
    DESC,
    DENSE
)
```

**Revenue Contribution product %** · `DimProduct`

```dax
Revenue Contribution product % =
DIVIDE(
    [Total Revenue (Cr)],
    CALCULATE(
        [Total Revenue (Cr)],
        ALL(DimProduct[Category])
    ),
    0
)
```

**Average Inventory** · `FactInventory`

```dax
Average Inventory =
DIVIDE(
    SUM(FactInventory[OpeningStock]) +
    SUM(FactInventory[ClosingStock]),
    2
)
```

**Avg Inventory Turnover** · `FactInventory`

```dax
Avg Inventory Turnover =
DIVIDE(
    [Total Cost Amount],
    [Average Inventory],
    0
)
```

**Category Inventory Turnover Check** · `FactInventory`

```dax
Category Inventory Turnover Check =
DIVIDE(
    [Total Cost Amount],
    [Average Inventory],
    0
)
```

</details>

### Dynamic Scorecard

| # | Measure | Table | What it shows |
|--:|---|---|---|
| 40 | **Matrix Scorecard Value** | `Scorecard Column` | Returns Actual, Target, Ach % or vs PY for each scorecard metric |

<details>
<summary><b>View DAX code</b></summary>

**Matrix Scorecard Value** · `Scorecard Column`

```dax
Matrix Scorecard Value =
VAR M = SELECTEDVALUE(Metric[Metric])
VAR C = SELECTEDVALUE('Scorecard Column'[Column])

VAR Actual =
    SWITCH(M,
        "Revenue (Cr)", [YTD Revenue (Cr)],
        "Profit (Cr)", [YTD Profit (Cr)],
        "Profit Margin %", [YTD Profit Margin %],
        "Orders", [YTD Orders],
        "Revenue / Dealer (Lakh)", [YTD Revenue per Dealer (Lakh)],
        "Inventory Turnover", [Avg Inventory Turnover],
        "Target Achievement %", [YTD Target Achievement %]
    )

VAR Target =
    SWITCH(M,
        "Revenue (Cr)", [YTD Revenue Target (Cr)],
        "Profit (Cr)", [YTD Profit Target (Cr)],
        "Target Achievement %", 1
    )

VAR Ach =
    SWITCH(M,
        "Revenue (Cr)", DIVIDE([YTD Revenue (Cr)], [YTD Revenue Target (Cr)]),
        "Profit (Cr)", DIVIDE([YTD Profit (Cr)], [YTD Profit Target (Cr)]),
        "Target Achievement %", [YTD Target Achievement %]
    )

VAR PY =
    SWITCH(M,
        "Revenue (Cr)", [YTD YoY Revenue Growth %],
        "Profit (Cr)", [YTD YoY Profit Growth %],
        "Profit Margin %",
            DIVIDE(Actual - CALCULATE([YTD Profit Margin %], SAMEPERIODLASTYEAR(DimDate[Date])),
            CALCULATE([YTD Profit Margin %], SAMEPERIODLASTYEAR(DimDate[Date]))),
        "Orders",
            DIVIDE(Actual - CALCULATE([YTD Orders], SAMEPERIODLASTYEAR(DimDate[Date])),
            CALCULATE([YTD Orders], SAMEPERIODLASTYEAR(DimDate[Date]))),
        "Revenue / Dealer (Lakh)",
            DIVIDE(Actual - CALCULATE([YTD Revenue per Dealer (Lakh)], SAMEPERIODLASTYEAR(DimDate[Date])),
            CALCULATE([YTD Revenue per Dealer (Lakh)], SAMEPERIODLASTYEAR(DimDate[Date]))),
        "Inventory Turnover",
            DIVIDE(Actual - CALCULATE([Avg Inventory Turnover], SAMEPERIODLASTYEAR(DimDate[Date])),
            CALCULATE([Avg Inventory Turnover], SAMEPERIODLASTYEAR(DimDate[Date])))
    )

VAR Result =
    SWITCH(C,
        "Actual", Actual,
        "Target", Target,
        "Ach %", Ach,
        "vs PY", PY
    )

VAR F =
    SWITCH(TRUE(),
        C = "Ach %" || C = "vs PY", "0.0%",
        M = "Profit Margin %" || M = "Target Achievement %", "0.0%",
        M = "Orders", "#,##0",
        "#,##0.00"
    )

RETURN
    IF(ISBLANK(Result), BLANK(), FORMAT(Result, F))
```

</details>

## How to Run

1. Clone or download this repository:

   ```bash
   git clone https://github.com/vishakhamaisuriya17-hub/ASIAN-PAINTS-SALES-PERFORMANCE-DASHBOARD.git
   ```

2. Download the `.pbix` file from [Google Drive](https://drive.google.com/file/d/1b43T61nORAhuhZNVYBvlVcA7AVclTm_5/view?usp=sharing).
3. Open `Asianpaints_Project.pbix` in **Power BI Desktop**.
4. To refresh the data, unzip `All csv files/FactSales.zip` to get `FactSales.csv`. Then go to **Transform data → Data source settings** and point each CSV to your local folder.
5. Click **Refresh**.

Suggested repository layout:

```text
├── README.md
├── All csv files/ (10 CSV files + FactSales.zip)
└── Sceenshots/ (5 dashboard screenshots)
```

## Data Notes and Limitations

- **Target achievement is low (9.29%)** because targets in `FactTargets` total about ₹7,550 Cr against ₹701.66 Cr of sales. The sample targets are not on the same scale as sales.
- **YoY Growth % in the Executive Scorecard** compares the latest calendar year in the selection with the year before (0.22% for 2025 vs 2024). YTD measures use the April to March financial year, so their figures differ.
- **Inventory turnover** divides cost in rupees by average stock in units. Treat it as a relative indicator, not a standard turnover ratio.
- **State contribution %** is calculated within the states shown in the Top 10 table, not across all states.

---

## Author

**Vishakha Maisuriya**

GitHub: [vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)
