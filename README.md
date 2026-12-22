# Sales & Marketing Performance Dashboard (Power BI)

An end-to-end, 4-page **Power BI Project (`.pbip`)** analyzing 15,000 sales transactions, 2,000 B2B/B2C customers, 100 sales representatives, and 50 multi-channel marketing campaigns across **Jan 2023 – Dec 2024**.

![Sales & Marketing Performance Power BI Dashboard](assets/dashboard_preview.png)

## Executive Snapshot (2023–2024)

| KPI | Value | Benchmark / Context |
| :--- | :---: | :--- |
| **Total Revenue** | **$38.23M** | 2024: $19.38M vs 2023: $18.85M (**+2.8% YoY**) |
| **Gross Profit** | **$10.58M** | **27.68%** weighted profit margin |
| **Total Orders** | **15,000** | **$2,548.59** Average Order Value (50 SKUs) |
| **Marketing Spend** | **$1.28M** | 24,915 leads · **0.90x** avg campaign ROI |
| **Sales Team** | **100 Reps** | **85.0%** avg target attainment · **47.6%** avg conversion |
| **Top Performers** | **South · Retail · Email** | $9.73M region · $6.77M vertical · $11.53M channel |

## Architecture & Data Model

Built on a normalized **Star Schema** with zero unmatched foreign keys across all tables:

- **Fact Table:** `SalesTransactions` (15,000 rows)
- **Dimension Tables:** `CustomerData` (2,000 rows), `SalesRepData` (100 rows), `MarketingCampaignData` (50 rows), and calculated `DimDate` (`2023–2024`)
- **Relationships:** Four `*:1` single-direction relationships (`CustomerID`, `RepID`, `CampaignID`, `Date`)
- **DAX Layer (`_Measures`):** 25 measures organized into 5 display folders:
  - `01. Sales & Revenue` — Total Revenue, Total Profit, Profit Margin %, Total Orders, AOV, Revenue Share %
  - `02. Time Intelligence` — Revenue PY, Revenue YoY %, Profit PY, Profit YoY %, 2024 vs 2023 Growth %
  - `03. Marketing & ROI` — Marketing Budget, Leads Generated, Cost Per Lead, Avg Campaign ROI, ROAS, Leads per $1K Spend
  - `04. Sales Team` — Deals Closed, Avg Conversion Rate, Avg Target Achievement %, Reps Meeting Target
  - `05. Customers` — Active Customers, Avg Customer Rating, Avg Purchase Frequency, Revenue Per Customer

## Report Pages (`1280×720`)

1. **Executive Overview** — Dark navigation sidebar (`pageNavigator`), global dropdown slicers (`Year`, `Region`, `Industry`, `Channel`), 6 KPI cards, Monthly Revenue/Profit + Margin % combo chart, Channel Share donut, Industry & Region breakdowns.
2. **Marketing & ROI** — Spend/Leads/CPL/ROI/ROAS KPIs, Attributed Revenue vs Budget by Channel, Campaign ROI vs Budget bubble scatter (sized by Leads), and Campaign Leaderboard.
3. **Sales & Products** — Team attainment KPIs, Rep Efficiency Quadrant (Target % vs Conversion %), Top 12 Products (native Top-N filter), and Sales Rep Leaderboard.
4. **Customer Intel** — Customer KPIs, Region × Industry Revenue Matrix, Star Rating distribution combo chart, and Customer Revenue Detail table.

## Repository Structure

```text
├── assets/
│   └── dashboard_preview.png                      # High-res 2400x1350 executive dashboard preview
├── PowerBI_Project/
│   ├── Sales_Marketing_Dashboard.pbip             # Power BI Project entry point
│   ├── Sales_Marketing_Dashboard.Report/          # PBIR report pages, visuals, custom theme & SVG canvas
│   └── Sales_Marketing_Dashboard.SemanticModel/   # TMDL/BIM Star Schema model & 25 DAX measures
├── Sales_Marketing_Dataset.xlsx                   # Source workbook (4 sheets)
└── README.md
```

## How to Open Locally

1. Clone this repository and open `PowerBI_Project/Sales_Marketing_Dashboard.pbip` in **Power BI Desktop**.
2. Update the Excel file path under **Transform data → Data source settings** to point to your local `Sales_Marketing_Dataset.xlsx`.
3. Click **Refresh** to load all 15,000 transactions.

---

**Author:** Ravi Kumar Singh — Data Analyst & BI Developer  
**Portfolio:** [mrravi07.vercel.app](https://mrravi07.vercel.app/) | **GitHub:** [@mrravi07](https://github.com/mrravi07)
