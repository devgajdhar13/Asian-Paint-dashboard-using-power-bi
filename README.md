# 🎨 Asian Paints | Sales & Performance Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Calculations-17365D?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-217346?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-Portfolio-5B38B5?style=for-the-badge)

## 📌 Project Overview

An end-to-end business intelligence portfolio project designed to analyze sales and operational performance using **Microsoft Power BI**. The dashboard transforms raw CSV data into an interactive reporting experience covering revenue, profitability, regional performance, product contribution, dealer activity, inventory and business targets.

The project demonstrates data preparation, relational modeling, DAX calculations, visual storytelling and business-oriented reporting — skills relevant to Data Analyst and Business Intelligence Analyst roles.

> Educational portfolio project inspired by Asian Paints. The supplied data has not been verified as official company data. This project is not affiliated with or endorsed by Asian Paints.

## 📊 Project at a Glance

| Metric | Project scope |
| :--- | ---: |
| Original source records | **537,150** |
| Original CSV files | **9** |
| Model tables (including generated tables) | **11** |
| Model relationships | **13** |
| DAX measures | **46** |
| Dashboard pages | **5** |
| Historical data period | **2022–2025** |

The model counts refer to the supplied Power BI project definition. Report values depend on the loaded data and selected filters.

## 🎯 Business Objectives

- Monitor sales revenue, profitability, order volume and target achievement.
- Compare regional and state-level business performance.
- Identify leading products, categories and dealers.
- Analyze dealer visits, sales contribution and inventory patterns.
- Track historical trends and year-over-year growth to support business decisions.

## 🛠️ Tools & Technologies

| Technology | Application |
| --- | --- |
| Microsoft Power BI Desktop | Interactive reports and visualizations |
| Power Query (M) | Data import, cleaning and transformation |
| DAX | KPIs, rankings, ratios and time intelligence |
| Data modeling | Fact and dimension relationships |
| CSV | Source data and supporting tables |
| GitHub & Markdown | Project documentation and portfolio presentation |

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["📁 Raw CSV Data<br/>9 files · 537,150 records"] --> B["🔍 Data Profiling<br/>Missing values · duplicates · keys"]
    B --> C["🧹 Data Cleaning & Preparation<br/>Power Query · validation · standardization"]
    C --> D["🔗 Data Modeling<br/>Fact & dimension tables · relationships"]
    D --> E["🧮 DAX Measures<br/>Revenue · profit · targets · trends"]
    E --> F["📊 Interactive Power BI Dashboard"]
    F --> P1["Executive Overview"]
    F --> P2["Regional Performance"]
    F --> P3["Product Analytics"]
    F --> P4["Dealer Performance"]
    F --> P5["Trends & Executive Summary"]
    P1 --> G["💡 Business Insights & Decision Support"]
    P2 --> G
    P3 --> G
    P4 --> G
    P5 --> G
    classDef source fill:#E8F0FE,stroke:#345DA7,color:#142D58
    classDef process fill:#F2F5FA,stroke:#637A9D,color:#152943
    classDef report fill:#17365D,stroke:#17365D,color:#FFFFFF
    classDef page fill:#E8F5F1,stroke:#438875,color:#164B3D
    classDef outcome fill:#FFF1D6,stroke:#B88632,color:#66470F
    class A source
    class B,C,D,E process
    class F report
    class P1,P2,P3,P4,P5 page
    class G outcome
```

## 🖥️ Dashboard Showcase

### 01 — 🏠 Executive Overview

A consolidated view of business performance, highlighting revenue, profit, profit margin, order volume, monthly sales trends and actual-versus-target performance.

![Page 1 - Executive Overview](images/page-1.png)

**Business value:** Understand overall performance and quickly identify areas requiring attention.

### 02 — 📍 Regional Performance

Geographic analysis of revenue, profit and target achievement across regions and states, with location-based comparisons and rankings.

![Page 2 - Regional Performance](images/page-2.png)

**Business value:** Compare markets and identify opportunities for regional improvement.

### 03 — 🖌️ Product Analytics

Product and category performance analysis, including revenue contribution, profitability, units sold and inventory patterns.

![Page 3 - Product Analytics](images/page-3.png)

**Business value:** Identify leading products and support portfolio and inventory decisions.

### 04 — 🤝 Dealer Performance

Dealer revenue contribution, active dealer counts, average revenue per dealer, visits, visit types and dealer performance comparisons.

![Page 4 - Dealer Performance](images/page-4.png)

**Business value:** Understand dealer productivity and sales network performance.

### 05 — 📈 Trends & Executive Summary

Historical revenue and profit trends, year-over-year growth, year-to-date performance and executive-level target comparisons.

![Page 5 - Trends and Executive Summary](images/page-5.png)

**Business value:** Monitor changes in business performance and support strategic planning.

## 🗂️ Dataset & Data Preparation

| Source table | Records | Description |
| --- | ---: | --- |
| FactSales | 300,000 | Invoice, sales, discounts, costs and profit |
| FactInventory | 100,000 | Opening and closing stock |
| FactDealerVisits | 100,000 | Dealer visits and generated revenue |
| FactTargets | 30,000 | Revenue and profit targets |
| DimDealer | 5,000 | Dealer details and location |
| MarketingCampaigns | 1,000 | Campaign budget and spending |
| DimProduct | 500 | Product, category and subcategory |
| ProductCostMaster | 500 | Manufacturing, packaging and transportation costs |
| DimRegion | 150 | Region, zone, state and city |
| **Total** | **537,150** | **Original source records** |

Two supporting tables, `DimDate` and `DealerBands`, were added for time-based reporting and dealer segmentation.

### 🧹 Data Quality Checks

- Profiled source tables for missing values, duplicate records and invalid dates.
- Removed leading/trailing spaces from dealer city values.
- Validated available product, dealer and region keys.
- Checked net sales and profit arithmetic against source fields.
- Preserved original records and business values instead of silently changing unusual observations.

## 🔗 Data Model

A star-schema-style design connects shared dimensions to multiple fact tables. This supports cross-table filtering while keeping reporting calculations separate from raw source data.

```mermaid
flowchart LR
    DD[DimDate] --> FS[FactSales]
    DD --> FI[FactInventory]
    DD --> FT[FactTargets]
    DD --> FV[FactDealerVisits]
    DP[DimProduct] --> FS
    DP --> FI
    DP --> FT
    DP --> PC[ProductCostMaster]
    DR[DimRegion] --> FS
    DR --> FI
    DR --> FT
    DL[DimDealer] --> FS
    DL --> FV
    DB[DealerBands]
    MC[MarketingCampaigns]
    classDef dim fill:#E8F0FE,stroke:#345DA7,color:#142D58
    classDef fact fill:#E8F5F1,stroke:#438875,color:#164B3D
    classDef support fill:#FFF1D6,stroke:#B88632,color:#66470F
    class DD,DP,DR,DL dim
    class FS,FI,FT,FV fact
    class PC,DB,MC support
```

Arrows indicate logical dimension-to-related-table connections. `DealerBands` and `MarketingCampaigns` are disconnected supporting tables.

## 🧮 KPI & DAX Development

| KPI | Calculation / purpose |
| --- | --- |
| Total Revenue | Sum of net sales |
| Total Profit | Sum of profit amount |
| Profit Margin % | Profit divided by revenue |
| Total Orders | Distinct invoice count |
| Target Achievement % | Actual revenue divided by revenue target |
| Total Dealers | Distinct dealers with sales |
| Total Visits | Count of dealer visit records |
| YoY Revenue Growth | Revenue change compared with previous year |
| YTD Revenue | Revenue accumulated within the fiscal year |

### Sample DAX Measures

```dax
Total Revenue = SUM(FactSales[NetSales])
```

```dax
Total Profit = SUM(FactSales[ProfitAmount])
```

```dax
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])
```

```dax
Total Orders = DISTINCTCOUNT(FactSales[InvoiceID])
```

```dax
Target Achievement % = DIVIDE([Revenue Cr], [Revenue Target Cr])
```

## ✨ Key Features

- Five dedicated dashboard pages with consistent navigation.
- Interactive KPI cards, charts, tables and slicers.
- Revenue, profitability and target tracking.
- Product and dealer rankings.
- Time-intelligence calculations and historical comparisons.
- Business-focused layouts designed for clear visual storytelling.

## 💡 Business Questions Addressed

| Business question | Dashboard contribution |
| --- | --- |
| How is the business performing overall? | Revenue, profit, orders and target monitoring |
| Which regions perform best? | Geographic comparison and regional rankings |
| Which products drive business value? | Category and product-level analysis |
| Which dealers contribute most? | Dealer revenue and activity analysis |
| How is performance changing over time? | Monthly trends, YTD and YoY comparisons |

These are analytical use cases rather than verified company findings. Actual insights should be interpreted from the refreshed report.

## 📁 Repository Structure

Recommended layout (the screenshot paths below match the provided folder naming pattern):

```text
Asian-paint/
├── README.md
├── images/
│   ├── page-1.png
│   ├── page-2.png
│   ├── page-3.png
│   ├── page-4.png
│   └── page-5.png
├── Data/                         # CSV files, if included
└── Power BI report files         # .pbix or complete .pbip project
```

## 🚀 How to Open the Dashboard

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop on Windows.
3. Open the available `.pbix` file or the `.pbip` file with its accompanying report and semantic model folders.
4. If CSV sources require a new location, open **Transform data → Manage Parameters → DataFolder** and enter the folder containing the actual CSV files.
5. Select **Close & Apply**, refresh the report, and verify the results.
6. Explore the five pages using the navigation menu and filters.

## ⚠️ Data Limitations

- Marketing campaigns cannot be directly attributed to sales because a shared relationship key is unavailable.
- Customer and sales representative master tables, dealer satisfaction ratings and explicit product price tiers were not supplied.
- Unusual target combinations and campaign overspending were preserved for review rather than automatically altered.
- The original generated Power BI project definition was structurally checked; final report rendering and results require verification in Power BI Desktop.

## 🎓 Skills Demonstrated

`Data Cleaning` · `Power Query` · `Data Modeling` · `DAX` · `KPI Development` · `Power BI` · `Business Intelligence` · `Data Visualization` · `Analytical Thinking` · `Data Storytelling`

## 🔮 Future Enhancements

- Integrate customer and sales representative master data.
- Add deeper inventory and dealer profitability analysis.
- Introduce validated forecasting and automated refresh workflows.
- Extend reporting with campaign attribution when suitable data becomes available.

## 👤 About This Project

Created as a hands-on Data Analytics and Business Intelligence portfolio project to demonstrate the process of converting raw data into structured, decision-oriented reporting.

Thank you for exploring this project! ⭐
