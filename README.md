# Retail Sales Performance Dashboard (Power BI)

## Overview
A multi-page **Power BI dashboard** that analyzes retail performance across **2014–2017** with breakdowns by **Region, Category, Segment, Ship Mode, Products, and Customers**.

> **Portfolio Protection / Access**
> Screenshots and the PDF report are shared publicly for portfolio viewing.
> If you want the full **interactive Power BI** experience (PBIX / live walkthrough), please **contact me** via GitHub.

---

## Key KPIs (Dashboard)
- **Total Revenue:** **2.30M**
- **Total Profit:** **286.40K**
- **Profit Margin:** **0.12 (~12%)**
- **Total Quantity:** **38K**

---

## Dashboard Preview

### 1) Sales Overview
![Sales Overview](assets/01_sales_overview.jpg)

### 2) Sales Region
![Sales Region](assets/02_sales_region.jpg)

### 3) Sales Products
![Sales Products](assets/03_sales_products.jpg)

### 4) Sales Customers
![Sales Customers](assets/04_sales_customers.jpg)

---

## Data (CSV)
This repo includes:
- `data/sales_orders_sample.csv` (small sample)
- `data/sales_orders_big.csv` (**200K rows**)

Generate even larger data locally (1M+ rows):
```bash
pip install -r requirements.txt
python scripts/generate_big_data.py --rows 1000000 --out data/sales_orders_big.csv
```

---

## Repository Structure
```text
Retail-Sales-Performance-Dashboard/
├── assets/          # Dashboard screenshots
├── data/            # CSV datasets (sample + big)
├── powerbi/         # PBIX (optional / by request)
├── reports/         # PDF export
├── docs/            # Project scripts (AR/EN)
├── scripts/         # Data generator
├── README.md
└── requirements.txt
```

---

## Open in Power BI
1. Install **Power BI Desktop**
2. Open: `powerbi/sales_customers_dashboard.pbix`
3. Refresh data if needed / point to your CSV.

---

## Author / Contact
**Eng. Ahmed Zayed**  
GitHub: https://github.com/Ahmed-Zayed-51

---

## Disclaimer
Portfolio & educational use only.
