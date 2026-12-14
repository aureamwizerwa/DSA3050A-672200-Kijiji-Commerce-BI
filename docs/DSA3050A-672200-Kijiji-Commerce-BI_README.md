# DSA 3050A — Kijiji Commerce Business Intelligence & Data Visualization

## Project Overview
This repository contains the end-to-end Microsoft Power BI Desktop analytics solution for **Kijiji Commerce**, a fictional Kenyan omnichannel retailer operating 12 hubs across four regions (`Nairobi`, `Central`, `Coast`, and `Rift Valley`). The solution evaluates commercial performance, profitability, product returns, and store-month target attainment across the **01 January 2024 – 31 December 2025** reporting period (all currency values in **KES**).

> **Data Integrity & Educational Scope Notice:** All datasets in `data/raw/` represent synthetic educational records created strictly for **DSA 3050A** assessment. None of the records reflect real customers, live transactions, or actual company financial statements.

---

## Repository Structure
```text
DSA3050A-<RegNo>-Kijiji-Commerce-BI/
├── README.md
├── .gitignore
├── data/
│   └── raw/                         # Untouched source CSVs & data dictionary
├── powerbi/
│   └── Kijiji_Commerce_Management_Report.pbix
├── docs/
│   ├── data_profile.md              # Part A: Source inventory, schema & profiling summary
│   ├── data_quality_log.md          # Part A: Detected anomalies, Power Query fixes & validation checks
│   ├── model_design.md              # Part B: Star-like schema, Calendar design & granularity rules
│   ├── dax_measures.md              # Part C: Measure definitions, accounting logic & filter context
│   ├── validation_tests.md          # Part C: Four manual CSV-to-PBIX spot-check verifications
│   └── executive_summary.pdf        # Part E: Management insights, actions & limitations (2–4 pages)
└── screenshots/
    ├── PowerQuery_before_after.png  # Power Query profiling & applied steps proof
    ├── model_view.png               # Semantic model diagram & relationship directions
    ├── page_01_executive.png        # Page 1: Executive Overview
    ├── page_02_sales_customers.png  # Page 2: Sales and Customers
    ├── page_03_returns_profit.png   # Page 3: Returns and Profitability
    └── page_04_targets.png          # Page 4: Target Monitoring & Decisions
```

---

## Key Headline Results (Completed Orders, 2024–2025)
| Metric | 2024 Actual | 2025 Actual | 2024–2025 Combined |
| :--- | ---: | ---: | ---: |
| **Completed Orders** | 5,762 | 5,802 | **11,564** *(436 Cancelled excluded)* |
| **Gross Sales (KES)** | 459,349,649.48 | 467,502,330.43 | **926,851,979.91** |
| **Discount Amount (KES)** | 32,540,190.87 | 33,049,396.52 | **65,589,587.40** |
| **Net Sales Before Returns (KES)** | 426,809,458.61 | 434,452,933.91 | **861,262,392.51** |
| **Returns Value (KES)** | 20,005,466.01 | 20,890,746.42 | **40,896,212.43** |
| **Net Revenue (KES)** | 406,803,992.60 | 413,562,187.49 | **820,366,180.09** |
| **COGS (KES)** | 293,323,467.00 | 297,812,159.00 | **591,135,626.00** |
| **Gross Profit (KES)** | 113,480,525.60 | 115,750,028.49 | **229,230,554.09** |
| **Gross Margin %** | 27.90% | 27.99% | **27.94%** |
| **Average Order Value (KES)** | 70,601.18 | 71,279.25 | **70,941.39** |
| **Unit Return Rate %** | 4.62% | 4.79% | **4.71%** |
| **Revenue Target (KES)** | 794,045,139.00 | 794,045,139.00 | **1,588,090,278.00** |
| **Target Attainment %** | 51.23% | 52.08% | **51.66%** |

---

## How to Reproduce & Refresh
1. Clone this repository locally and preserve the folder structure (`data/raw/` must remain unaltered).
2. Open `powerbi/Kijiji_Commerce_Management_Report.pbix` in **Microsoft Power BI Desktop**.
3. If prompted for file paths, update the folder path parameter or source paths in **Transform data → Data source settings** to point to your local `data/raw/` directory, then click **Close & Apply** and **Refresh**.

---

## Authorship & AI-Assistance Disclosure
* **Student / Author:** `[Enter Your Full Name & Registration Number]`
* **Disclosure:** All Power BI Desktop ingestion, Power Query transformations, dimensional modeling relationships, dashboard visuals, and manual spot-check verifications were implemented and validated directly in Power BI Desktop. AI assistance was used to cross-check profiling statistics, review DAX measure syntax against business rules, and structure technical documentation.
