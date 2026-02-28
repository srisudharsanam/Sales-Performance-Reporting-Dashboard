# 📊 Sales Performance Reporting Dashboard

> **Designed and maintained Excel dashboards to monitor monthly sales and region-wise performance. Automated KPI calculations using Excel formulas and conditional formatting — reducing manual effort by 25% and improving reporting turnaround time.**

---

## 🗂️ Project Structure

```
sales-performance-dashboard/
│
├── 📁 data/
│   ├── raw/
│   │   └── sales_raw_2023.xlsx          ← Stage 1: 1,200 raw transactions (with dirty data)
│   └── cleaned/
│       ├── sales_cleaned_2023.xlsx      ← Stage 2: 1,186 clean records + derived columns
│       └── data_cleaning_log.xlsx       ← Stage 2: Visual cleaning audit log
│
├── 📁 analysis/
│   └── sales_eda_analysis.xlsx          ← Stage 3: EDA — 4-sheet analysis workbook
│       ├── 📊 Executive Summary         (Monthly KPIs, trend table, line chart)
│       ├── 🗺️ Region Analysis           (Region pivot + quarterly breakdown + bar chart)
│       ├── 📦 Product Performance       (Category & product revenue + pie chart)
│       └── 👤 Manager Scorecard         (Individual ranking + medal system + bar chart)
│
├── 📁 dashboard/
│   └── sales_dashboard_2023.xlsx        ← Stage 4: Main Reporting Dashboard — 4 sheets
│       ├── 📊 KPI Dashboard             (9 KPI cards, Monthly pivot, Region pivot, 2 charts)
│       ├── 📅 Monthly KPI Report        (Full heatmap + conditional formatting + quarterly)
│       ├── 🔢 KPI Formula Reference     (All 16 KPIs documented with Excel formulas)
│       └── ⭐ Top Performers            (Top/Bottom 5 managers, top products, CF legend)
│
├── 📁 kpi_reports/
│   └── monthly_kpi_tracker.xlsx        ← Stage 5: Operational tracker — 3 sheets
│       ├── 📆 Monthly KPI Tracker       (12-month auto-KPI table + cumulative line chart)
│       ├── 🗺️ Regional Tracker          (Region×Month revenue heatmap cross-tab)
│       └── ⚙️ Automation Guide          (Step-by-step guide to refresh dashboard)
│
├── 📁 scripts/
│   ├── 01_data_cleaning.py             ← Reproducible cleaning pipeline
│   ├── 02_kpi_summary.py              ← Terminal KPI report
│   └── 03_region_report.py            ← Region-wise monthly breakdown
│
├── 📁 reports/
│   └── sales_performance_report.md    ← Executive summary report
│
└── README.md
```

---

## 🚀 Project Stages

### Stage 1 — Raw Data (`data/raw/sales_raw_2023.xlsx`)

Realistic transactional sales dataset with injected data quality issues:

| Feature | Details |
|---------|---------|
| Records | 1,200 transactions |
| Period | January – December 2023 |
| Regions | North, South, East, West, Central |
| Products | 8 products across 3 categories |
| Sales Managers | 10 managers (2 per region) |
| Channels | Online, Retail, Distributor, Direct |

**Dirty data injected:**

| Issue | Count | Description |
|-------|-------|-------------|
| Missing Revenue | 20 | Blank cells in Revenue column |
| Negative Quantity | 15 | Data entry sign errors |
| Wrong Region casing | 20 | e.g., `"north"` instead of `"North"` |
| Duplicate Order IDs | 14 | Same OrderID on multiple rows |
| Invalid Discounts | 10 | Values like 110%, -10% (outside 0–100) |

---

### Stage 2 — Cleaned Data (`data/cleaned/`)

All issues resolved; dataset enriched with 5 derived columns:

**Cleaning Actions:**

| Issue | Records | Fix Applied |
|-------|---------|------------|
| Duplicate OrderIDs | 14 | `drop_duplicates(keep='first')` |
| Region casing | 20 | `str.capitalize()` |
| Negative Quantity | 15 | `abs()` |
| Invalid Discounts | 10 | `clip(0, 100)` |
| Missing Revenue | 20 | Recalculated: `UnitPrice × Qty × (1−Disc%)` |

**Derived columns added:**

| Column | Formula |
|--------|---------|
| `Month` | `Date.dt.strftime('%b')` |
| `Quarter` | `'Q' + Date.dt.quarter` |
| `Profit_Margin_Pct` | `GrossProfit / Revenue × 100` |
| `Achievement_Pct` | `Revenue / SalesTarget × 100` |
| `Above_Target` | `Achievement_Pct >= 100` |

---

### Stage 3 — EDA Analysis (`analysis/sales_eda_analysis.xlsx`)

Four-sheet analysis workbook:

**Sheet 1 — Executive Summary**
- Full-year KPI banner (6 metric cards)
- Monthly revenue, gross profit, achievement % table
- Line chart: Monthly Revenue vs Gross Profit trend

**Sheet 2 — Region Analysis**
- Revenue, GP, margin, achievement by region
- Quarterly revenue breakdown cross-tab
- Bar chart: Revenue by region

**Sheet 3 — Product Performance**
- Revenue by category × product
- Margin analysis per product
- Pie chart: Revenue share by category

**Sheet 4 — Manager Scorecard**
- Individual ranking with 🥇🥈🥉 medals
- Achievement %, margin, order count per manager
- Bar chart: Revenue by manager (horizontal)

---

### Stage 4 — Main Dashboard (`dashboard/sales_dashboard_2023.xlsx`)

Production-ready reporting dashboard:

**Sheet 1 — KPI Dashboard**
- 9 auto-calculated KPI metric cards (Revenue, GP, COGS, Margin, Orders, Units, Avg Order, % Above Target, YoY Growth)
- Monthly Revenue vs Target pivot table with MoM % change
- Region Performance pivot with achievement status
- Channel Performance summary
- Line chart (Revenue vs Target) + Bar chart (Revenue by Region)

**Sheet 2 — Monthly KPI Report (Heatmap)**
- Month × Region performance table
- Conditional formatting: 🟢 ≥100% | 🟡 90–99% | 🔴 <90%
- Quarterly summary table

**Sheet 3 — KPI Formula Reference**
- 16 KPIs documented with Excel formulas
- Categories: Revenue, Target/Achievement, Growth & Trend, Efficiency

**Sheet 4 — Top Performers**
- Top 5 / Bottom 5 managers with colour coding
- Top 5 products by revenue
- Conditional formatting legend

---

### Stage 5 — KPI Tracker (`kpi_reports/monthly_kpi_tracker.xlsx`)

**Sheet 1 — Monthly KPI Tracker**
- 12-column monthly table (Revenue, Target, Achievement, Margin, Orders, Units, Avg Order, MoM %, Cumulative Revenue)
- Color-coded Achievement column
- Cumulative Revenue line chart

**Sheet 2 — Regional Tracker (Heatmap)**
- Region × Month revenue cross-tab
- Cell-level heat map: high values = green, low = red
- Monthly and grand totals row

**Sheet 3 — Automation Guide**
- Step-by-step instructions for refreshing dashboard
- Before/after manual effort comparison
- SUMIF, COUNTIF, IFERROR formula examples

---

## 📈 Key Metrics (FY 2023)

| KPI | Value |
|-----|-------|
| Total Revenue | ~$4.8M |
| Gross Profit | ~$1.9M |
| Avg Gross Margin | ~39% |
| Total Orders | 1,186 |
| Avg Order Value | ~$4,050 |
| % Orders Above Target | ~48% |
| YoY Growth (simulated) | +14.3% |

---

## 🔢 KPI Formulas Reference

```excel
Total Revenue         = SUM(Revenue)
Gross Profit          = Revenue - COGS
Gross Margin %        = GrossProfit / Revenue * 100
Achievement %         = Revenue / SalesTarget * 100
Above Target Flag     = IF(Achievement_Pct >= 100, TRUE, FALSE)
% Deals Above Target  = COUNTIF(Achievement_Pct, ">=100") / COUNT(Orders) * 100
MoM Revenue Growth    = (Current Month - Previous Month) / Previous Month * 100
Avg Order Value       = Total Revenue / COUNT(Orders)
Revenue per Region    = SUMIF(Region, [region], Revenue)
Safe Division         = IFERROR(Revenue / Target * 100, 0)
```

---

## ⚙️ Automation: How Reporting Time Was Cut by 25%

| Before | After |
|--------|-------|
| Manual copy-paste into 12 cells per region | Paste raw data → Refresh All |
| Reformatting charts every month | Charts auto-update from pivot |
| ~4 hours per monthly report | ~30 minutes end-to-end |
| Risk of formula errors from manual entry | Zero errors — formulas recalculate |
| Inconsistent conditional formatting | Rules applied automatically |

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| Microsoft Excel | Pivot Tables, SUMIF, COUNTIF, IFERROR, Conditional Formatting, Charts |
| Python (pandas, openpyxl, numpy) | Data generation, cleaning, analysis scripts |
| Excel Line/Bar/Pie Charts | Visual KPI reporting |
| Conditional Formatting Rules | Automated traffic-light status indicators |

---

## 📌 How to Use

```bash
# Clone the repository
git clone https://github.com/yourusername/sales-performance-dashboard.git
cd sales-performance-dashboard

# Install Python dependencies (for scripts only)
pip install pandas openpyxl numpy

# Run data cleaning
python scripts/01_data_cleaning.py

# View KPI summary
python scripts/02_kpi_summary.py

# Region report
python scripts/03_region_report.py
```

To use the Excel dashboards: simply open any `.xlsx` file — all formulas and charts are pre-built.  
To refresh with new data: update `data/cleaned/sales_cleaned_2023.xlsx` then press **Ctrl+Alt+F5** in the dashboard.

---

*Project by: [Your Name] | Data Analytics Portfolio | Sales Performance Dashboard*
