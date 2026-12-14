# Part C — DAX Measures & Filter Context Governance

All analytical calculations are stored in a dedicated `_Measures` table, formatted explicitly in **Kenyan Shillings (`KES`)** or **percentages (`0.00%`)**, and governed by the official **Kijiji Commerce Business Rules**.

---

## 1. Measure Catalog

| Measure Name | Format | DAX Expression | Accounting & Filter Rules |
| :--- | :--- | :--- | :--- |
| **Gross Sales** | `KES #,##0.00` | `CALCULATE( SUMX( order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] ), orders[OrderStatus] = "Completed" )` | Includes `Completed` orders only (`436` cancelled orders excluded). Excludes `ShippingKES`. |
| **Discount Amount** | `KES #,##0.00` | `CALCULATE( SUMX( order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] * ( order_lines[DiscountPct] / 100 ) ), orders[OrderStatus] = "Completed" )` | Blank `DiscountPct` treated as `0%` in Power Query. |
| **Net Sales Before Returns** | `KES #,##0.00` | `[Gross Sales] - [Discount Amount]` | Pre-return net merchandise value on completed orders. |
| **Returned Qty** | `#,##0` | `CALCULATE( SUM( returns[ReturnQty] ), orders[OrderStatus] = "Completed" )` | Total returned units (`4,067` units) on completed orders. |
| **Returns Value** | `KES #,##0.00` | `CALCULATE( SUMX( order_lines, MIN( order_lines[TotalReturnQty], order_lines[Quantity] ) * order_lines[UnitPriceKES] * ( 1 - ( order_lines[DiscountPct] / 100 ) ) ), orders[OrderStatus] = "Completed" )` | Positive monetary value (`KES 40,896,212.43`) net of line discount; subtracted once in `[Net Revenue]`. |
| **Net Revenue** | `KES #,##0.00` | `[Net Sales Before Returns] - [Returns Value]` | Headline merchandise revenue (`KES 820,366,180.09`); excludes `ShippingKES`. |
| **COGS** | `KES #,##0.00` | `CALCULATE( SUMX( order_lines, MAX( order_lines[Quantity] - order_lines[TotalReturnQty], 0 ) * RELATED( products[UnitCostKES] ) ), orders[OrderStatus] = "Completed" )` | Cost of goods sold on net retained units (`82,316` units = `KES 591,135,626.00`). |
| **Gross Profit** | `KES #,##0.00` | `[Net Revenue] - [COGS]` | Merchandise gross profit (`KES 229,230,554.09`). |
| **Gross Margin %** | `0.00%` | `DIVIDE( [Gross Profit], [Net Revenue] )` | Safe division via `DIVIDE`; overall `27.94%`. |
| **Completed Orders** | `#,##0` | `CALCULATE( DISTINCTCOUNT( orders[OrderID] ), orders[OrderStatus] = "Completed" )` | Distinct count of completed orders (`11,564`). |
| **Completed Ordered Units** | `#,##0` | `CALCULATE( SUM( order_lines[Quantity] ), orders[OrderStatus] = "Completed" )` | Total units ordered on completed orders (`86,383`). |
| **Average Order Value** | `KES #,##0.00` | `DIVIDE( [Net Revenue], [Completed Orders] )` | Net revenue per completed order (`KES 70,941.39`). |
| **Return Rate %** | `0.00%` | `DIVIDE( [Returned Qty], [Completed Ordered Units] )` | **Unit-based return rate** (`4,067 / 86,383 = 4.71%`), directly measuring physical product return incidence. |
| **Revenue Target** | `KES #,##0.00` | `VAR UnsupportedFilter = ISFILTERED( products ) || ISCROSSFILTERED( products ) || ISFILTERED( customers ) || ISCROSSFILTERED( customers ) || ISFILTERED( orders[SalesChannel] ) || ISFILTERED( orders[PaymentMethod] ) || ISFILTERED( orders[OrderStatus] ) || ISFILTERED( returns ) RETURN IF( UnsupportedFilter, BLANK(), SUM( monthly_targets[RevenueTargetKES] ) )` | Defined strictly at **Store × Month** grain (`KES 1,588,090,278.00` total); returns `BLANK()` when sliced below Store × Month grain. |
| **Target Attainment %** | `0.00%` | `DIVIDE( [Net Revenue], [Revenue Target] )` | Ratio of actual Net Revenue to Revenue Target (`51.66%` overall). |
| **Target Variance** | `KES #,##0.00` | `IF( ISBLANK( [Revenue Target] ), BLANK(), [Net Revenue] - [Revenue Target] )` | Positive = above target; negative = shortfall (`-KES 767,724,097.91` overall). |

---

## 2. Three Key Filter-Context Decisions Explained
1. **Completed-Order Enforcement Across All Transaction Measures:** Every sales, discount, return, COGS, and order measure wraps its evaluation in `CALCULATE(..., orders[OrderStatus] = "Completed")`. Even if a user removes page-level status filters or inspects raw order IDs, cancelled orders (`436` orders) never leak into commercial KPIs.
2. **Store × Month Target Grain Protection (`[Revenue Target]`):** Because `monthly_targets` exists at Store × Month grain rather than SKU or channel grain, filtering a visual by `products[Category]` or `orders[SalesChannel]` would otherwise display the full unallocated store target alongside a partial slice of Net Revenue, artificially depressing `Target Attainment %`. Checking `ISFILTERED` / `ISCROSSFILTERED` on unsupported dimensions returns `BLANK()` cleanly.
3. **Order-Date Attribution vs. Return-Date Attribution (`Calendar`):** `Calendar[Date]` actively filters `orders[OrderDate]` (and propagates to `order_lines` and `returns`), ensuring returns are matched against the cohort of orders from which they originated so `[Net Revenue]` and `[Return Rate %]` remain internally consistent within any selected month or year.
