# Part B — Dimensional Data Model & Calendar Design

## 1. Schema Architecture (Star-Like Design)
To avoid flat-table duplication, fan-out across multi-line orders, and store-month target inflation, the semantic model separates **four dimension tables** from **four fact tables** using strictly **single-direction one-to-many (`1:*`) relationships**:

* **Dimensions (1-Side):**
  1. `Calendar` — Conformed date dimension (`01 Jan 2024 – 31 Dec 2025`, 731 days).
  2. `stores` — 12 retail and fulfilment hubs (`StoreID`, `StoreName`, `Region`, `StoreType`).
  3. `products` — 120 SKUs (`ProductID`, `ProductName`, `Category`, `Brand`, `UnitCostKES`, `ListPriceKES`, `IsActive`).
  4. `customers` — 2,200 customers (`CustomerID`, `CustomerSegment`, `County`, `AcquisitionChannel`, `JoinDate`).
* **Fact Tables (*-Side):**
  1. `orders` — Order-header grain (`12,000` orders; carries `OrderDate`, `OrderStatus`, `SalesChannel`, `PaymentMethod`, `StoreID`, `CustomerID`).
  2. `order_lines` — Order-line grain (`36,073` lines; carries `Quantity`, `UnitPriceKES`, `DiscountPct`, `ShippingKES`, and pre-aggregated `TotalReturnQty`).
  3. `returns` — Return-event grain (`2,353` returns; carries `ReturnDate`, `ReturnQty`, `ReturnReason`).
  4. `monthly_targets` — Store-month target grain (`288` rows; carries `MonthStart`, `StoreID`, `RevenueTargetKES`).

---

## 2. Relationship Matrix

| From Table (1-Side) | To Table (*-Side) | Cardinality | Cross-Filter Direction | Status | Analytical Purpose & Justification |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `Calendar[Date]` | `orders[OrderDate]` | `1:*` | Single (`Calendar → orders`) | **Active** | Primary commercial timeline governing orders, sales, COGS, profit, and order-date return attribution. |
| `Calendar[Date]` | `monthly_targets[MonthStart]` | `1:*` | Single (`Calendar → monthly_targets`) | **Active** | Filters monthly store targets by `Year`, `Quarter`, and `Month` without touching transaction tables. |
| `Calendar[Date]` | `returns[ReturnDate]` | `1:*` | Single (`Calendar → returns`) | **Inactive** | Avoids ambiguous dual paths (`Calendar → orders → order_lines → returns`); activatable via `USERELATIONSHIP` on visuals explicitly labeled as return-event date. |
| `stores[StoreID]` | `orders[StoreID]` | `1:*` | Single (`stores → orders`) | **Active** | Propagates store, region, and store-type filters to orders and down to order lines. |
| `stores[StoreID]` | `monthly_targets[StoreID]` | `1:*` | Single (`stores → monthly_targets`) | **Active** | Propagates store and region filters to store-month revenue targets. |
| `customers[CustomerID]` | `orders[CustomerID]` | `1:*` | Single (`customers → orders`) | **Active** | Enables slicing of orders, revenue, and returns by segment, county, and acquisition channel. |
| `orders[OrderID]` | `order_lines[OrderID]` | `1:*` | Single (`orders → order_lines`) | **Active** | Propagates `OrderStatus`, `OrderDate`, `StoreID`, `CustomerID`, and `SalesChannel` to line items. |
| `products[ProductID]` | `order_lines[ProductID]` | `1:*` | Single (`products → order_lines`) | **Active** | Enables product, brand, and category slicing of revenue, margin, and returns. |
| `order_lines[LineID]` | `returns[LineID]` | `1:*` | Single (`order_lines → returns`) | **Active** | Allows `ReturnReason` and return counts to be sliced by product, store, channel, and order status. |

---

## 3. `Calendar` Dimension Configuration
Created via DAX calculated table spanning the full reporting period (`01 Jan 2024 – 31 Dec 2025`):
```dax
Calendar =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2024, 1, 1 ), DATE ( 2025, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "QuarterNumber", QUARTER ( [Date] ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "MonthNumber", MONTH ( [Date] ),
    "MonthName", FORMAT ( [Date], "MMMM" ),
    "MonthShort", FORMAT ( [Date], "MMM" ),
    "YearMonth", FORMAT ( [Date], "YYYY-MM" ),
    "YearMonthSort", YEAR ( [Date] ) * 100 + MONTH ( [Date] )
)
```
* **Sort-By Columns:** `MonthName` and `MonthShort` are sorted by `MonthNumber`; `YearMonth` is sorted by `YearMonthSort`.
* **Official Date Table:** `Calendar` is marked as a Date Table (`Table tools → Mark as date table`) using `Calendar[Date]`.

---

## 4. Granularity Safeguards
1. **Preventing Return Line Multiplication:** Because `order_lines` sits on the `1`-side of `returns`, joining `returns` directly in a row-level sum could duplicate line revenue if multiple returns ever occurred on one `LineID`. Return quantities are pre-aggregated per `LineID` (`TotalReturnQty`) and capped at `MIN([TotalReturnQty], [Quantity])` inside DAX.
2. **Preventing Order Count Inflation:** Multi-line orders (`34,768` lines across `11,564` completed orders, averaging `3.01` lines per order) would be over-counted by `3×` if counted on `order_lines`. `[Completed Orders]` uses `DISTINCTCOUNT(orders[OrderID])` filtered to `orders[OrderStatus] = "Completed"`.
3. **Preventing Store-Month Target Inflation & Misattribution:** `monthly_targets` has no relationship to `orders` or `order_lines`, preventing `36,073×` Cartesian/fan-out multiplication. Furthermore, `[Revenue Target]` detects filters from unsupported dimensions (`products`, `customers`, `SalesChannel`, `PaymentMethod`, `OrderStatus`) and returns `BLANK()` so store-level targets are never falsely displayed against product categories or sales channels.
4. **Bi-Directional & Circular Path Avoidance:** Zero bi-directional relationships and zero circular filter paths exist in the model.
