# Part C — Reproducible Manual Validation Spot-Checks

Four independent spot-checks were executed by extracting raw records from `data/raw/*.csv`, performing manual arithmetic outside Power BI, and verifying exact agreement against Power BI Desktop table visuals.

---

## Summary of Validation Results

| Spot-Check # | Scenario Tested | Target Record IDs | Hand-Calculated Expected Value | Power BI Desktop Result | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **1** | Completed order with a partial line return & shipping | `OrderID = O000011`, `LineID = O000011-L2`, `ReturnID = R00001`, `ProductID = P018` | `Net Revenue = KES 46,063.35`, `COGS = KES 38,601.00`, `Gross Profit = KES 7,462.35` (`16.20%`) | `Net Revenue = KES 46,063.35`, `COGS = KES 38,601.00`, `Gross Profit = KES 7,462.35` (`16.20%`) | **PASS** |
| **2** | Cancelled order exclusion | `OrderID = O000030`, `LineID = O000030-L1`, `ProductID = P039` | `Gross Sales = 0`, `Net Revenue = 0`, `COGS = 0`, `Gross Profit = 0`, `Completed Orders = 0` | All revenue, profit, and completed order measures = `KES 0.00` / `0` | **PASS** |
| **3** | Store-month target & attainment without duplication | `TargetID = T202401S01`, `StoreID = S01` (`Nairobi Hub 1`), `MonthStart = 2024-01-01` | `Revenue Target = KES 8,145,028.00`, `Net Revenue = KES 3,673,254.09`, `Attainment = 45.10%` | `Revenue Target = KES 8,145,028.00`, `Net Revenue = KES 3,673,254.09`, `Attainment = 45.10%` | **PASS** |
| **4** | Multi-line completed order with blank discount (`= 0%`) | `OrderID = O000001` (`Lines L1–L4`) | `Gross Sales = KES 127,706.74`, `Net Revenue = KES 117,656.22`, `COGS = KES 84,868.00`, `Completed Orders = 1` | `Gross Sales = KES 127,706.74`, `Net Revenue = KES 117,656.22`, `COGS = KES 84,868.00`, `Completed Orders = 1` | **PASS** |

---

## Detailed Step-by-Step Verification

### Spot-Check 1: Completed Order with a Return (`O000011` / `O000011-L2`)
* **Raw CSV Inputs:**
  * `orders.csv`: `OrderID = O000011`, `OrderDate = 2024-01-02`, `StoreID = S07`, `OrderStatus = Completed`.
  * `order_lines.csv`: `LineID = O000011-L2`, `ProductID = P018`, `Quantity = 4`, `UnitPriceKES = 18064.06`, `DiscountPct = 15`, `ShippingKES = 150`.
  * `returns.csv`: `ReturnID = R00001`, `LineID = O000011-L2`, `ReturnQty = 1`, `ReturnReason = Wrong item`.
  * `products.csv`: `ProductID = P018`, `UnitCostKES = 12867`.
* **Manual Arithmetic:**
  * `Gross Sales` = $4 \times 18,064.06 = \text{KES } 72,256.24$
  * `Discount Amount` = $72,256.24 \times 0.15 = \text{KES } 10,838.436$
  * `Net Sales Before Returns` = $72,256.24 - 10,838.436 = \text{KES } 61,417.804$
  * `Returns Value` = $1 \times 18,064.06 \times (1 - 0.15) = \text{KES } 15,354.451$
  * `Net Revenue` (excluding `ShippingKES = 150`) = $61,417.804 - 15,354.451 = \text{KES } 46,063.353$ (`KES 46,063.35`)
  * `COGS` = $(4 - 1) \times 12,867 = \text{KES } 38,601.00$
  * `Gross Profit` = $46,063.353 - 38,601.00 = \text{KES } 7,462.353$ (`KES 7,462.35`)
  * `Gross Margin %` = $7,462.353 / 46,063.353 = 16.20\%$
* **PBIX Result:** Matches all values exactly (`PASS`).

### Spot-Check 2: Cancelled Order Exclusion (`O000030`)
* **Raw CSV Inputs:**
  * `orders.csv`: `OrderID = O000030`, `OrderDate = 2024-01-03`, `OrderStatus = Cancelled`.
  * `order_lines.csv`: `LineID = O000030-L1`, `ProductID = P039`, `Quantity = 1`, `UnitPriceKES = 12087.37`, `DiscountPct = 0`, `ShippingKES = 450`.
* **Manual Arithmetic:**
  * Per Business Rule 1, cancelled orders are excluded from sales, profit, and completed order counts (`KES 0.00` and `0` orders).
* **PBIX Result:** Filtering a verification table to `OrderID = O000030` yields `KES 0.00` across `[Gross Sales]`, `[Net Revenue]`, `[COGS]`, `[Gross Profit]`, and `0` for `[Completed Orders]` (`PASS`).

### Spot-Check 3: Store-Month Target (`T202401S01` — `S01`, `Jan 2024`)
* **Raw CSV Inputs:**
  * `monthly_targets.csv`: `TargetID = T202401S01`, `MonthStart = 2024-01-01`, `StoreID = S01` (`Nairobi Hub 1`), `RevenueTargetKES = 8145028`.
  * `orders.csv` + `order_lines.csv` + `returns.csv`: 49 completed orders at `S01` in January 2024 yielding sum of line Net Revenue = `KES 3,673,254.085`.
* **Manual Arithmetic:**
  * `Revenue Target` = `KES 8,145,028.00` (must not multiply by 49 orders or 158 order lines)
  * `Target Attainment %` = $3,673,254.085 / 8,145,028.00 = 45.0981\%$ (`45.10%`)
  * `Target Variance` = $3,673,254.085 - 8,145,028.00 = -\text{KES } 4,471,773.915$ (`-KES 4,471,773.92`)
* **PBIX Result:** Matches all values to two decimal places (`PASS`).

### Spot-Check 4: Multi-Line Completed Order with Blank Discount (`O000001`)
* **Raw CSV Inputs:**
  * `orders.csv`: `OrderID = O000001`, `OrderDate = 2024-01-01`, `StoreID = S09`, `OrderStatus = Completed`.
  * `order_lines.csv` (4 lines, `0` returns):
    * `L1` (`P021`, cost `7,764`): `Qty = 3`, `UnitPriceKES = 10090.58`, `DiscountPct = blank` (`0%`) → Net = `30,271.74`, COGS = `23,292.00`
    * `L2` (`P081`, cost `8,792`): `Qty = 1`, `UnitPriceKES = 15378.41`, `DiscountPct = 0` → Net = `15,378.41`, COGS = `8,792.00`
    * `L3` (`P084`, cost `6,595`): `Qty = 2`, `UnitPriceKES = 9224.32`, `DiscountPct = 20` → Gross = `18,448.64`, Net = `14,758.912`, COGS = `13,190.00`
    * `L4` (`P017`, cost `13,198`): `Qty = 3`, `UnitPriceKES = 21202.65`, `DiscountPct = 10` → Gross = `63,607.95`, Net = `57,247.155`, COGS = `39,594.00`
* **Manual Arithmetic:**
  * `Gross Sales` = $30,271.74 + 15,378.41 + 18,448.64 + 63,607.95 = \text{KES } 127,706.74$
  * `Discount Amount` = $0 + 0 + 3,689.728 + 6,360.795 = \text{KES } 10,050.523$ (`KES 10,050.52`)
  * `Net Revenue` = $127,706.74 - 10,050.523 = \text{KES } 117,656.217$ (`KES 117,656.22`)
  * `COGS` = $23,292 + 8,792 + 13,190 + 39,594 = \text{KES } 84,868.00$
  * `Gross Profit` = $117,656.217 - 84,868.00 = \text{KES } 32,788.217$ (`KES 32,788.22`, `27.87%`)
  * `Completed Orders` = `1` (not `4`)
* **PBIX Result:** Matches all values exactly (`PASS`).
