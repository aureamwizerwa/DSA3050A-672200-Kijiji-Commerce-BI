# Part A — Data Quality Log & Power Query Transformation Audit

## 1. Governance Principles
* Raw source files in `data/raw/` were never modified, overwritten, or re-saved.
* Every cleaning step was executed reproducibly in **Power Query Editor** using explicit M steps with descriptive names and verified via **Column Quality** (`100% Valid`, `0% Error`, `0% Empty`) prior to loading into the model.

---

## 2. Detected Data Quality Issues & Applied Fixes

| Log ID | Table & Column | Anomaly / Condition Identified | Root Cause & Analytical Risk | Power Query Applied Step & M Logic | Rows Affected & Post-Fix Verification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DQ-01** | `orders[OrderDate]` | Mixed date strings: **11,708** ISO (`YYYY-MM-DD`) and **292** slash (`DD/MM/YYYY`, e.g., `26/09/2025`). | Inconsistent regional export formatting; US locale parsing fails or swaps day/month on dates like `05/04/2024`. | `TrimmedOrderDate` + `ParsedOrderDate`: `Date.FromText(Text.Trim([OrderDate]), [Culture="en-GB"])` cast to `type date`. | **292** slash dates fixed; **12,000/12,000** valid dates (`01 Jan 2024` – `31 Dec 2025`), `0` errors. |
| **DQ-02** | `order_lines[DiscountPct]` | **539** blank/null entries (`1.49%` of lines). | Unentered zero discounts in source POS export; arithmetic with nulls yields `null` line revenue. | `ReplacedBlankDiscount` + `ChangedTypeDiscount`: replaced `""` and `null` with `0`, cast to `type number`. | **539** rows populated with `0`; distinct values verified as `{0, 5, 10, 15, 20}`. |
| **DQ-03** | `orders[SalesChannel]` | **226** rows contained leading/trailing whitespace and lowercase text (`" in-store "`, `" web "`, `" mobile app "`, `" marketplace "`). | Manual channel entry without input validation; splits single channels into duplicate chart bars. | `CleanedSalesChannel` + `StandardizedInStore`: `Text.Proper(Text.Clean(Text.Trim([SalesChannel])))`, replacing `"In-Store"` with `"In-store"`. | **226** rows standardized; collapsed 8 dirty variants into 4 clean channels. |
| **DQ-04** | `products[Category]` | **3** rows contained whitespace and lowercase labels (`" home "`, `" lifestyle "`, `" office "`). | Unstandardized SKU master entry; fragments category revenue and margin aggregations. | `CleanedCategory`: `Text.Proper(Text.Clean(Text.Trim([Category])))`. | **3** rows standardized; collapsed 7 dirty variants into 4 clean categories. |
| **DQ-05** | Numeric columns across tables | Raw CSV ingestion loaded quantities and KES currency values as untyped text. | Prevents numeric aggregation or risks implicit locale decimal misinterpretation. | `ChangedTypesNumeric`: cast `Quantity`, `ReturnQty`, `ShippingKES` to `Int64.Type` and `UnitPriceKES`, `UnitCostKES`, `ListPriceKES`, `RevenueTargetKES` to `type number`. | **100%** valid numeric conversion across all 7 tables (`0` conversion errors). |
| **DQ-06** | `customers[JoinDate]`, `returns[ReturnDate]`, `monthly_targets[MonthStart]` | Date columns imported as text strings. | Text dates cannot relate cleanly to `Calendar[Date]` or support time intelligence. | `ParsedDatesENGB`: parsed using `en-GB` culture and cast to `type date`. | **4,841** rows converted cleanly (`2,200` + `2,353` + `288`), `0` errors. |
| **DQ-07** | `returns[LineID]` & `returns[ReturnQty]` | Potential line duplication if multiple returns reference one `LineID`, or `ReturnQty > Quantity`. | Direct `1:*` expansion in flattened queries would double-count `order_lines` revenue; over-returns would create negative net units. | Grouped `returns` by `LineID` (`TotalReturnQty = List.Sum([ReturnQty])`), left-merged into `order_lines` (nulls → `0`), and added `ReturnQtyCheck`. | Confirmed **2,353** unique `LineID`s and **36,073/36,073** lines pass `ReturnQty <= Quantity`. |
| **DQ-08** | `order_lines` audit column | Need deterministic line-level pre-return net sales for manual CSV spot checks. | Simplifies cross-verification between Power Query preview and DAX measures. | Added custom column `LineNetSalesBeforeReturns = [Quantity] * [UnitPriceKES] * (1 - ([DiscountPct] / 100))`. | **36,073** rows computed; reconciles to the cent with DAX `[Net Sales Before Returns]`. |

---

## 3. Post-Cleaning Validation Rules Executed
1. **Referential Integrity Test:** Left-anti joins between `orders → customers`, `orders → stores`, `order_lines → orders`, `order_lines → products`, `returns → order_lines`, and `monthly_targets → stores` returned **0 orphan rows**.
2. **Cancelled Order Return Check:** Merged `OrderStatus` onto `returns` via `LineID` and confirmed **0 return rows** belong to `Cancelled` orders.
3. **Date Chronology Check:** Verified `ReturnDate >= OrderDate` across all **2,353** return records (`0` violations).
4. **Price vs. Cost Sanity Check:** Verified `ListPriceKES > UnitCostKES` across all **120** products (`0` negative-cost anomalies).
