# Analysis Results

These values were recalculated from the final `Amazon_Sales_Analysis_Clean_Data.csv` (128,969 rows × 28 columns) and reconciled to the Excel PivotTable summaries shown during the project.

## KPI summary

| KPI | Value | Definition |
|---|---:|---|
| Total Order Lines | 128,969 | Count of rows in final analytical table |
| Distinct Orders | 120,378 | Distinct count of `Order ID` (supporting metric) |
| Total Units | 116,646 | Sum of `Qty` |
| Total Recorded Amount | INR 78,590,043.30 | Sum of non-null `Amount` |
| Cancelled Order Lines | 18,329 | Rows where `Status = Cancelled` |
| Cancelled Order-Line Share | 14.21% | 18,329 / 128,969 |

## Monthly trend

| Month | Order lines | Units | Recorded amount (INR) |
|---|---:|---:|---:|
| Mar 2022 | 171 | 156 | 101,683.85 |
| Apr 2022 | 49,065 | 44,206 | 28,838,708.32 |
| May 2022 | 42,037 | 38,009 | 26,225,004.75 |
| Jun 2022 | 37,696 | 34,275 | 23,424,646.38 |

The period is 31 March to 29 June 2022. March is only one day of source coverage and should not be compared with the full months without qualification.

## Product category performance

| Category | Units | Recorded amount (INR) | Rows |
|---|---:|---:|---:|
| Set | 45,287 | 39,202,022.03 | 50,281 |
| Kurta | 45,044 | 21,299,013.70 | 49,874 |
| Western Dress | 13,943 | 11,216,072.69 | 15,500 |
| Top | 9,903 | 5,347,792.30 | 10,622 |
| Ethnic Dress | 1,053 | 791,217.66 | 1,159 |
| Blouse | 863 | 458,408.18 | 926 |
| Bottom | 398 | 150,667.98 | 440 |
| Saree | 152 | 123,933.76 | 164 |
| Dupatta | 3 | 915.00 | 3 |

Set and Kurta together contribute 90,331 units, or 77.44% of all units.

## State performance: top five by units

| State | Units | Recorded amount (INR) | Rows |
|---|---:|---:|---:|
| Maharashtra | 20,327 | 13,334,595.14 | 22,259 |
| Karnataka | 15,901 | 10,481,114.37 | 17,325 |
| Tamil Nadu | 10,412 | 6,515,650.11 | 11,483 |
| Telangana | 10,253 | 6,916,615.65 | 11,330 |
| Uttar Pradesh | 9,498 | 6,816,109.08 | 10,637 |

## Fulfilment comparison

| Fulfilment | Order lines | Share of rows | Units | Recorded amount (INR) |
|---|---:|---:|---:|---:|
| Amazon | 89,692 | 69.55% | 84,084 | 54,319,516.00 |
| Merchant | 39,277 | 30.45% | 32,562 | 24,270,527.30 |
| **Total** | **128,969** | **100.00%** | **116,646** | **78,590,043.30** |

## Status counts

| Status | Order lines |
|---|---:|
| Shipped | 77,801 |
| Shipped - Delivered to Buyer | 28,769 |
| Cancelled | 18,329 |
| Shipped - Returned to Seller | 1,953 |
| Shipped - Picked Up | 973 |
| Pending | 658 |
| Pending - Waiting for Pick Up | 281 |
| Shipped - Returning to Seller | 145 |
| Shipped - Out for Delivery | 35 |
| Shipped - Rejected by Buyer | 11 |
| Shipping | 8 |
| Shipped - Lost in Transit | 5 |
| Shipped - Damaged | 1 |
| **Total** | **128,969** |

## Interpretation boundaries

All monetary figures are labelled **Recorded Amount**. The dataset contains amounts on cancelled rows and has missing amounts on 7,792 rows. Without a reliable transaction/payment or settlement field and an explicit business rule, these totals are not confirmed revenue, profit, cash received, or net sales.
