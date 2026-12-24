<div align="center">

# 🎨 Asian Paints Sales Performance Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black&style=for-the-badge) ![DAX](https://img.shields.io/badge/DAX-40%20Measures-0078D4?style=for-the-badge) ![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge) ![CSV](https://img.shields.io/badge/Data-CSV%2011%20files-orange?style=for-the-badge) ![Pages](https://img.shields.io/badge/Report%20Pages-5-8A2BE2?style=for-the-badge) ![Period](https://img.shields.io/badge/Data%20Period-2022--2025-1F6FEB?style=for-the-badge) ![Portfolio](https://img.shields.io/badge/Project-Portfolio-E91E63?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

### 📥 [Download the Power BI File](https://drive.google.com/file/d/1b43T61nORAhuhZNVYBvlVcA7AVclTm_5/view?usp=sharing)

</div>

---

An interactive **Power BI** report that analyses sales, profit, targets, products, dealers and inventory across India.

👤 **Author:** [Vishakha Maisuriya](https://github.com/vishakhamaisuriya17-hub)

🛠️ **Tools:** Power BI Desktop, Power Query, DAX

📂 **Data:** CSV files, 2022 to 2025

> Academic / portfolio project built on sample data. It is not official Asian Paints data and is not affiliated with the company.

---

## 📚 Contents

- [🎯 Objective](#-objective)
- [📌 Headline KPIs](#-headline-kpis)
- [📈 Key Results](#-key-results)
- [📊 Dashboard Pages](#-dashboard-pages)
  - [1. Executive Overview](#1-executive-overview)
  - [2. Regional Performance](#2-regional-performance)
  - [3. Product Analytics](#3-product-analytics)
  - [4. Dealer Performance](#4-dealer-performance)
  - [5. Trends & Forecasting](#5-trends--forecasting)
- [🧹 Data Preparation (Power Query)](#-data-preparation-power-query)
- [🧩 Data Model](#-data-model)
- [📖 Data Dictionary](#-data-dictionary)
- [🔗 Relationships](#-relationships)
- [🧮 Calculated Tables and Columns](#-calculated-tables-and-columns)
- [📐 DAX Measures](#-dax-measures)
  - [Core Sales & Profit](#core-sales--profit)
  - [Targets & Achievement](#targets--achievement)
  - [Year to Date (financial year ending 31 March)](#year-to-date-financial-year-ending-31-march)
  - [Growth (vs same period last year)](#growth-vs-same-period-last-year)
  - [Regional Ranking & Contribution](#regional-ranking--contribution)
  - [Dealer Analysis](#dealer-analysis)
  - [Product & Inventory](#product--inventory)
  - [Dynamic Scorecard](#dynamic-scorecard)
- [🚀 How to Run](#-how-to-run)
- [📝 Data Notes and Limitations](#-data-notes-and-limitations)
- [👤 Author](#-author)
- [🌐 Repository Link](#-repository-link)

---

## 🎯 Objective

To give one place to answer these questions:

- How much revenue and profit is the business making, and how does it compare with target?
- Which regions, states, categories and products contribute the most?
- How are dealers performing, and what do their visits look like?
- How do results change month to month and year to year?

---

## 📌 Headline KPIs

All dates, no filters applied.

| Total Revenue | Total Profit | Profit Margin | Orders | Dealers | Products | Target Achievement |
|---:|---:|---:|---:|---:|---:|---:|
| ₹701.66 Cr | ₹228.03 Cr | 32.50% | 3,00,000 | 5,000 | 500 | 9.29% |

---

## 📈 Key Results

Calculated from the CSV data, all years unless stated.

### By Year

| Year | Revenue (₹ Cr) | Profit (₹ Cr) | Margin | Share of revenue |
|---|---:|---:|---:|---:|
| 2022 | 174.42 | 56.64 | 32.47% | 24.9% |
| 2023 | 175.27 | 56.99 | 32.52% | 25.0% |
| 2024 | 175.80 | 57.17 | 32.52% | 25.1% |
| 2025 | 176.17 | 57.23 | 32.48% | 25.1% |

### By Category

| Category | Revenue (₹ Cr) | Profit (₹ Cr) | Margin | Share of revenue |
|---|---:|---:|---:|---:|
| Putty | 115.45 | 37.51 | 32.49% | 16.5% |
| Interior Emulsion | 113.83 | 37.03 | 32.53% | 16.2% |
| Wood Finish | 102.16 | 33.18 | 32.48% | 14.6% |
| Industrial Coating | 102.04 | 33.18 | 32.51% | 14.5% |
| Primer | 98.96 | 32.11 | 32.45% | 14.1% |
| Exterior Emulsion | 89.11 | 28.99 | 32.54% | 12.7% |
| Waterproofing | 80.12 | 26.02 | 32.48% | 11.4% |

### By Region

| Region | Revenue (₹ Cr) | Profit (₹ Cr) | Margin | Share of revenue |
|---|---:|---:|---:|---:|
| West | 171.98 | 55.88 | 32.50% | 24.5% |
| Central | 135.86 | 44.18 | 32.52% | 19.4% |
| East | 135.81 | 44.16 | 32.51% | 19.4% |
| North | 131.92 | 42.89 | 32.51% | 18.8% |
| South | 126.09 | 40.92 | 32.45% | 18.0% |

Revenue is almost flat from 2022 to 2025. Profit margin stays close to 32.5% across categories and regions.

---

## 📊 Dashboard Pages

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

---

## 🧹 Data Preparation (Power Query)

1. Each of the 11 CSV files is loaded as its own table.
2. The first row is promoted to column headers.
3. Data types are set for the columns.
4. `Revenuesort` is entered inside Power BI to sort the dealer revenue ranges.

---

## 🧩 Data Model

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

---

## 📖 Data Dictionary

What each table and column means, in simple words.

### FactSales

Every sale made. This is the main table.

| Column | Type | Meaning |
|---|---|---|
| `InvoiceID` | Text | Unique number of each sale |
| `DateKey` | Whole number | Date written as YYYYMMDD |
| `ProductID` | Text | Code of the product |
| `DealerID` | Text | Code of the dealer |
| `CustomerID` | Text | Code of the customer |
| `RegionID` | Whole number | Code of the location |
| `Quantity` | Whole number | Number of units sold |
| `SalesAmount` | Whole number | Sale value before discount (₹) |
| `DiscountAmount` | Decimal | Discount given (₹) |
| `NetSales` | Decimal | Sale value after discount (₹) |
| `CostAmount` | Decimal | Cost of the goods sold (₹) |
| `ProfitAmount` | Decimal | Net sales minus cost (₹) |

### FactTargets

What the business planned to achieve.

| Column | Type | Meaning |
|---|---|---|
| `DateKey` | Whole number | Date written as YYYYMMDD |
| `RegionID` | Whole number | Code of the location |
| `ProductID` | Text | Code of the product |
| `RevenueTarget` | Whole number | Planned revenue (₹) |
| `ProfitTarget` | Whole number | Planned profit (₹) |

### FactInventory

How much stock was available.

| Column | Type | Meaning |
|---|---|---|
| `InventoryID` | Text | Unique number of each stock record |
| `DateKey` | Whole number | Date written as YYYYMMDD |
| `ProductID` | Text | Code of the product |
| `RegionID` | Whole number | Code of the location |
| `OpeningStock` | Whole number | Units at the start |
| `ClosingStock` | Whole number | Units at the end |

### FactDealerVisits

Visits made to dealers.

| Column | Type | Meaning |
|---|---|---|
| `VisitID` | Text | Unique number of each dealer visit |
| `DateKey` | Whole number | Date written as YYYYMMDD |
| `DealerID` | Text | Code of the dealer |
| `SalesRepID` | Whole number | Code of the sales representative |
| `VisitType` | Text | Purpose of the visit |
| `RevenueGenerated` | Whole number | Revenue recorded for the visit (₹) |

### DimDate

Calendar used to filter by date.

| Column | Type | Meaning |
|---|---|---|
| `DateKey` | Whole number | Date written as YYYYMMDD |
| `Date` | Date | Calendar date |
| `Year` | Whole number | Calendar year |
| `Quarter` | Whole number | Quarter of the year (1 to 4) |
| `Month` | Whole number | Month number (1 to 12) |
| `MonthName` | Text | Name of the month |

### DimProduct

Details of each product.

| Column | Type | Meaning |
|---|---|---|
| `ProductID` | Text | Code of the product |
| `ProductName` | Text | Name of the product |
| `Category` | Text | Product group |
| `SubCategory` | Text | Economy, Standard or Premium |

### ProductCostMaster

Cost details of each product.

| Column | Type | Meaning |
|---|---|---|
| `ProductID` | Text | Code of the product |
| `ManufacturingCost` | Whole number | Cost to make the product (₹) |
| `PackagingCost` | Whole number | Cost to pack the product (₹) |
| `TransportationCost` | Whole number | Cost to transport the product (₹) |

### DimDealer

Details of each dealer.

| Column | Type | Meaning |
|---|---|---|
| `DealerID` | Text | Code of the dealer |
| `DealerName` | Text | Name of the dealer |
| `DealerType` | Text | Retail, Distributor, Silver, Gold or Premium |
| `City` | Text | City name |
| `State` | Text | State name |

### DimCustomer

Details of each customer.

| Column | Type | Meaning |
|---|---|---|
| `CustomerID` | Text | Code of the customer |
| `CustomerName` | Text | Name of the customer |
| `CustomerType` | Text | Individual, Corporate, Builder, Contractor or Architect |

### DimRegion

Details of each location.

| Column | Type | Meaning |
|---|---|---|
| `RegionID` | Whole number | Code of the location |
| `Region` | Text | North, South, East, West or Central |
| `Zone` | Text | Zone A, B or C |
| `State` | Text | State name |
| `City` | Text | City name |

### MarketingCampaigns

Campaign budgets and spending.

| Column | Type | Meaning |
|---|---|---|
| `CampaignID` | Text | Code of the campaign |
| `CampaignName` | Text | Name of the campaign |
| `Budget` | Whole number | Planned campaign amount (₹) |
| `Spend` | Whole number | Amount actually spent (₹) |

---

## 🔗 Relationships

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

---

## 🧮 Calculated Tables and Columns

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

---

## 📐 DAX Measures

The model has **40 measures** in 8 groups. Each one is shown with its table, purpose and formula.

### Core Sales & Profit

#### 1. Total Revenue (Cr)

**Table:** `FactSales` · **Purpose:** Net sales in ₹ crore

```dax
Total Revenue (Cr) =
DIVIDE(SUM(FactSales[NetSales]), 10000000)
```

#### 2. Total Profit (Cr)

**Table:** `FactSales` · **Purpose:** Profit in ₹ crore

```dax
Total Profit (Cr) =
DIVIDE(SUM(FactSales[ProfitAmount]), 10000000)
```

#### 3. Profit Margin %

**Table:** `FactSales` · **Purpose:** Profit as a share of revenue

```dax
Profit Margin % =
DIVIDE([Total Profit (Cr)], [Total Revenue (Cr)], 0)
```

#### 4. Total Orders

**Table:** `FactSales` · **Purpose:** Count of unique invoices

```dax
Total Orders =
DISTINCTCOUNT(FactSales[InvoiceID])
```

#### 5. Total Cost Amount

**Table:** `FactSales` · **Purpose:** Total cost of goods sold, in rupees

```dax
Total Cost Amount =
SUM(FactSales[CostAmount])
```

### Targets & Achievement

#### 6. Total Revenue Target (Cr)

**Table:** `FactTargets` · **Purpose:** Revenue target in ₹ crore

```dax
Total Revenue Target (Cr) =
DIVIDE(SUM(FactTargets[RevenueTarget]), 10000000)
```

#### 7. Total Profit Target (Cr)

**Table:** `FactTargets` · **Purpose:** Profit target in ₹ crore

```dax
Total Profit Target (Cr) =
DIVIDE(SUM(FactTargets[ProfitTarget]), 10000000)
```

#### 8. Target Achievement %

**Table:** `FactTargets` · **Purpose:** Revenue as a share of revenue target

```dax
Target Achievement % =
DIVIDE([Total Revenue (Cr)], [Total Revenue Target (Cr)], 0)
```

#### 9. Profit Achievement %

**Table:** `FactTargets` · **Purpose:** Profit as a share of profit target

```dax
Profit Achievement % =
DIVIDE(
    [Total Profit (Cr)],
    [Total Profit Target (Cr)],
    0
)
```

#### 10. YoY Growth %

**Table:** `FactTargets` · **Purpose:** Latest calendar year revenue vs the year before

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

### Year to Date (financial year ending 31 March)

#### 11. YTD Revenue (Cr)

**Table:** `FactSales` · **Purpose:** Revenue from 1 April to the latest date in context

```dax
YTD Revenue (Cr) =
CALCULATE(
    [Total Revenue (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 12. YTD Profit (Cr)

**Table:** `FactSales` · **Purpose:** Profit for the financial year to date

```dax
YTD Profit (Cr) =
CALCULATE(
    [Total Profit (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 13. YTD Profit Margin %

**Table:** `FactSales` · **Purpose:** YTD profit as a share of YTD revenue

```dax
YTD Profit Margin % =
DIVIDE(
    [YTD Profit (Cr)],
    [YTD Revenue (Cr)],
    0
)
```

#### 14. YTD Orders

**Table:** `FactSales` · **Purpose:** Orders for the financial year to date

```dax
YTD Orders =
CALCULATE(
    [Total Orders],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 15. YTD Revenue Cumulative (Cr)

**Table:** `FactSales` · **Purpose:** YTD revenue used in the area chart

```dax
YTD Revenue Cumulative (Cr) =
CALCULATE(
    [Total Revenue (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 16. YTD Revenue Target (Cr)

**Table:** `FactTargets` · **Purpose:** Revenue target for the financial year to date

```dax
YTD Revenue Target (Cr) =
CALCULATE(
    [Total Revenue Target (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 17. YTD Profit Target (Cr)

**Table:** `FactSales` · **Purpose:** Profit target for the financial year to date

```dax
YTD Profit Target (Cr) =
CALCULATE(
    [Total Profit Target (Cr)],
    DATESYTD(DimDate[Date], "3/31")
)
```

#### 18. YTD Target Achievement %

**Table:** `FactTargets` · **Purpose:** YTD revenue as a share of YTD target

```dax
YTD Target Achievement % =
DIVIDE(
    [YTD Revenue (Cr)],
    [YTD Revenue Target (Cr)],
    0
)
```

#### 19. YTD Revenue per Dealer (Lakh)

**Table:** `DimDealer` · **Purpose:** YTD revenue divided by dealer count

```dax
YTD Revenue per Dealer (Lakh) =
DIVIDE(
    [YTD Revenue (Cr)] * 100,
    [Total Dealers],
    0
)
```

### Growth (vs same period last year)

#### 20. Monthly YoY Revenue Growth %

**Table:** `FactSales` · **Purpose:** Revenue vs the same period last year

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

#### 21. Monthly YoY Profit Growth %

**Table:** `FactSales` · **Purpose:** Profit vs the same period last year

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

#### 22. YTD YoY Revenue Growth %

**Table:** `FactSales` · **Purpose:** YTD revenue vs last year's YTD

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

#### 23. YTD YoY Profit Growth %

**Table:** `FactSales` · **Purpose:** YTD profit vs last year's YTD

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

### Regional Ranking & Contribution

#### 24. Revenue Rank

**Table:** `FactSales` · **Purpose:** Ranks selected regions by revenue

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

#### 25. Revenue Contribution %

**Table:** `FactSales` · **Purpose:** Region share of selected revenue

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

#### 26. State Revenue Rank

**Table:** `DimRegion` · **Purpose:** Ranks selected states by revenue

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

#### 27. State Revenue Contribution %

**Table:** `DimRegion` · **Purpose:** State share of the selected states' revenue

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

### Dealer Analysis

#### 28. Total Dealers

**Table:** `DimDealer` · **Purpose:** Count of unique dealers

```dax
Total Dealers =
DISTINCTCOUNT(DimDealer[DealerID])
```

#### 29. Dealer Revenue (Lakh)

**Table:** `DimDealer` · **Purpose:** Revenue per dealer in ₹ lakh, used for revenue ranges

```dax
Dealer Revenue (Lakh) =
CALCULATE(
    DIVIDE(SUM(FactSales[NetSales]), 100000),
    ALLEXCEPT(DimDealer, DimDealer[DealerID])
)
```

#### 30. Avg Revenue per Dealer (Lakh)

**Table:** `DimDealer` · **Purpose:** Average revenue per dealer in ₹ lakh

```dax
Avg Revenue per Dealer (Lakh) =
DIVIDE(
    [Total Revenue (Cr)] * 100,
    [Total Dealers]
)
```

#### 31. Dealer Revenue Rank

**Table:** `DimDealer` · **Purpose:** Ranks selected dealers by revenue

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

#### 32. Total Dealer Visits

**Table:** `FactDealerVisits` · **Purpose:** Count of unique visits

```dax
Total Dealer Visits =
DISTINCTCOUNT(FactDealerVisits[VisitID])
```

#### 33. Total Visit Revenue (Cr)

**Table:** `FactDealerVisits` · **Purpose:** Revenue recorded on dealer visits, in ₹ crore

```dax
Total Visit Revenue (Cr) =
DIVIDE(
    SUM(FactDealerVisits[RevenueGenerated]),
    10000000
)
```

### Product & Inventory

#### 34. Total Products

**Table:** `DimProduct` · **Purpose:** Count of unique products

```dax
Total Products =
DISTINCTCOUNT(DimProduct[ProductID])
```

#### 35. Product Revenue Rank

**Table:** `DimProduct` · **Purpose:** Overall product rank by revenue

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

#### 36. Revenue Contribution product %

**Table:** `DimProduct` · **Purpose:** Category share of revenue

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

#### 37. Average Inventory

**Table:** `FactInventory` · **Purpose:** (Opening stock + closing stock) ÷ 2, summed over rows

```dax
Average Inventory =
DIVIDE(
    SUM(FactInventory[OpeningStock]) +
    SUM(FactInventory[ClosingStock]),
    2
)
```

#### 38. Avg Inventory Turnover

**Table:** `FactInventory` · **Purpose:** Cost amount divided by average inventory

```dax
Avg Inventory Turnover =
DIVIDE(
    [Total Cost Amount],
    [Average Inventory],
    0
)
```

#### 39. Category Inventory Turnover Check

**Table:** `FactInventory` · **Purpose:** Same logic, used in the category chart

```dax
Category Inventory Turnover Check =
DIVIDE(
    [Total Cost Amount],
    [Average Inventory],
    0
)
```

### Dynamic Scorecard

#### 40. Matrix Scorecard Value

**Table:** `Scorecard Column` · **Purpose:** Returns Actual, Target, Ach % or vs PY for each scorecard metric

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

---

## 🚀 How to Run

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

---

## 📝 Data Notes and Limitations

- **Target achievement is low (9.29%)** because targets in `FactTargets` total about ₹7,550 Cr against ₹701.66 Cr of sales. The sample targets are not on the same scale as sales.
- **YoY Growth % in the Executive Scorecard** compares the latest calendar year in the selection with the year before (0.22% for 2025 vs 2024). YTD measures use the April to March financial year, so their figures differ.
- **Inventory turnover** divides cost in rupees by average stock in units. Treat it as a relative indicator, not a standard turnover ratio.
- **State contribution %** is calculated within the states shown in the Top 10 table, not across all states.

---

## 👤 Author

**Vishakha Maisuriya**

🐙 GitHub: [vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)

📧 Email: [vishakhamaisuriya17@gmail.com](mailto:vishakhamaisuriya17@gmail.com)

💼 LinkedIn: [vishakha-maisuriya](https://www.linkedin.com/in/vishakha-maisuriya-a41250454)

---

## 🌐 Repository Link

🔗 [https://github.com/vishakhamaisuriya17-hub/ASIAN-PAINTS-SALES-PERFORMANCE-DASHBOARD](https://github.com/vishakhamaisuriya17-hub/ASIAN-PAINTS-SALES-PERFORMANCE-DASHBOARD)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
