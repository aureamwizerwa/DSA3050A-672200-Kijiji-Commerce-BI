# Part A — Source Data Profile & Schema Inventory

## 1. Overview
All seven CSV files for **Kijiji Commerce** (`01 Jan 2024 – 31 Dec 2025`, currency in **KES**) were imported into Power BI Desktop via Text/CSV connectors and profiled in **Power Query Editor** using **Column Quality**, **Column Distribution**, and **Column Profile** across all rows. Raw CSV files in `data/raw/` remain strictly unaltered.

---

## 2. Table Inventory, Grain & Key Integrity

| File Name | Rows | Columns | Table Grain | Primary Key | PK Uniqueness | Foreign Keys & Referential Integrity |
| :--- | ---: | ---: | :--- | :--- | :---: | :--- |
| `stores.csv` | 12 | 4 | 1 row per retail/fulfilment store | `StoreID` | 100% (12/12) | None |
| `products.csv` | 120 | 7 | 1 row per SKU/product | `ProductID` | 100% (120/120) | None |
| `customers.csv` | 2,200 | 5 | 1 row per registered customer | `CustomerID` | 100% (2,200/2,200) | None |
| `orders.csv` | 12,000 | 7 | 1 row per customer order | `OrderID` | 100% (12,000/12,000) | `CustomerID` → `customers`, `StoreID` → `stores` (100% matched) |
| `order_lines.csv` | 36,073 | 7 | 1 row per order line item | `LineID` | 100% (36,073/36,073) | `OrderID` → `orders`, `ProductID` → `products` (100% matched) |
| `returns.csv` | 2,353 | 5 | 1 row per line return event | `ReturnID` | 100% (2,353/2,353) | `LineID` → `order_lines` (100% matched; 2,353 unique `LineID`s) |
| `monthly_targets.csv` | 288 | 4 | 1 row per store-month | `TargetID` | 100% (288/288) | `StoreID` → `stores` (100% matched; 12 stores × 24 months) |

---

## 3. Column-Level Profiling Summary

### 3.1 `stores.csv` (12 rows)
* `StoreID` (Text): `S01` to `S12` (12 unique, 0 nulls).
* `StoreName` (Text): 12 distinct store names (`Nairobi Hub 1` through `Rift Valley Hub 3`).
* `Region` (Text): 4 distinct values (`Nairobi`, `Central`, `Coast`, `Rift Valley` — 3 stores per region).
* `StoreType` (Text): 2 distinct values (`Flagship`, `Standard`).

### 3.2 `products.csv` (120 rows)
* `ProductID` (Text): `P001` to `P120` (120 unique, 0 nulls).
* `ProductName` (Text): 120 distinct SKU descriptions.
* `Category` (Text): 7 raw variants due to whitespace/casing (`Electronics`, `Office`, `Home`, `Lifestyle`, plus padded lowercase `" home "`, `" lifestyle "`, `" office "`); standardized to 4 clean categories.
* `Brand` (Text): Clean brand names across categories (0 nulls).
* `UnitCostKES` (Decimal): Range `KES 424.00` – `KES 38,500.00` (0 nulls).
* `ListPriceKES` (Decimal): Range `KES 600.00` – `KES 52,000.00` (0 nulls; `ListPriceKES > UnitCostKES` on all 120 SKUs).
* `IsActive` (Text/Logical): Active flag (`Yes`/`No` or boolean; historical inactive products retained for accurate historical reporting).

### 3.3 `customers.csv` (2,200 rows)
* `CustomerID` (Text): `C0001` to `C2200` (2,200 unique, 0 nulls; 2,196 placed at least one order).
* `CustomerSegment` (Text): 3 clean segments (`Consumer`, `SME`, `Corporate`).
* `County` (Text): Clean Kenyan county names (0 nulls).
* `AcquisitionChannel` (Text): Clean acquisition sources (`Organic`, `Paid Search`, `Referral`, `Social`, `Walk-in`).
* `JoinDate` (Date): ISO `YYYY-MM-DD` strings converted cleanly to `Date` (0 nulls).

### 3.4 `orders.csv` (12,000 rows)
* `OrderID` (Text): `O000001` to `O012000` (12,000 unique, 0 nulls).
* `OrderDate` (Date): Mixed formats in raw CSV — **11,708** ISO `YYYY-MM-DD` strings and **292** slash `DD/MM/YYYY` strings; parsed via `en-GB` locale to `01 Jan 2024 – 31 Dec 2025` (0 errors).
* `CustomerID` & `StoreID` (Text): 0 nulls; 100% referential match.
* `SalesChannel` (Text): 8 raw variants caused by leading/trailing whitespace and lowercase text across **226** rows; normalized to 4 clean channels (`In-store`, `Web`, `Mobile App`, `Marketplace`).
* `PaymentMethod` (Text): Clean payment methods (`M-Pesa`, `Card`, `Bank Transfer`, `Cash`).
* `OrderStatus` (Text): **11,564** `Completed` (`96.37%`) and **436** `Cancelled` (`3.63%`); 0 nulls.

### 3.5 `order_lines.csv` (36,073 rows)
* `LineID` (Text): 36,073 unique line identifiers (`O000001-L1`, etc., 0 nulls).
* `OrderID` & `ProductID` (Text): 0 nulls; 100% referential match (`34,768` lines belong to `Completed` orders; `1,305` lines belong to `Cancelled` orders).
* `Quantity` (Whole Number): Integer units ordered per line (`1` to `6`, 0 nulls; `86,383` units on completed orders).
* `UnitPriceKES` (Decimal): Transaction unit selling price in KES (0 nulls).
* `DiscountPct` (Decimal): **539** blank/null cells (`1.49%`) representing `0%` discount; remaining values are `{0, 5, 10, 15, 20}`.
* `ShippingKES` (Whole Number): Line-level shipping charge in KES (`0` nulls; excluded from product Net Revenue per business rules).

### 3.6 `returns.csv` (2,353 rows)
* `ReturnID` (Text): `R00001` to `R02353` (2,353 unique, 0 nulls).
* `LineID` (Text): 2,353 unique `LineID`s (1:1 cardinality in current snapshot, modeled defensively as `1:*` with pre-aggregated return quantities).
* `ReturnDate` (Date): ISO `YYYY-MM-DD` dates converted to `Date` (`ReturnDate >= OrderDate` on 100% of records).
* `ReturnQty` (Whole Number): Units returned (`4,067` total units; `ReturnQty <= Quantity` on 100% of records; `0` returns on `Cancelled` orders).
* `ReturnReason` (Text): 4 clean categories (`Wrong item`, `Late delivery`, `Damaged`, `Not as expected`).

### 3.7 `monthly_targets.csv` (288 rows)
* `TargetID` (Text): 288 unique store-month keys (`T202401S01` to `T202512S12`).
* `MonthStart` (Date): First day of each month from `2024-01-01` to `2025-12-01` (24 distinct months).
* `StoreID` (Text): `S01` through `S12` (12 distinct stores).
* `RevenueTargetKES` (Decimal): Store-month revenue target in KES (sum = `KES 1,588,090,278.00`).
