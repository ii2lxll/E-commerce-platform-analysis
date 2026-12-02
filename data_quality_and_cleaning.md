# Data Quality & Cleaning Notes

This document records the cleaning decisions used for the Amazon Sales & Fulfilment Analytics project. The source has 128,975 rows × 24 columns; the final analytical output has 128,969 rows × 28 columns.

## Transformation log

| Step | Action | Reason / control |
|---|---|---|
| 1 | Promote first row to headers | Use source field names |
| 2 | Rename `index` → `Source_Row_Index` | Preserve source traceability |
| 3 | Rename `Sales Channel ` → `Sales Channel` | Remove trailing whitespace from the field name |
| 4 | Trim and Clean text fields | Standardize whitespace/control characters |
| 5 | Uppercase shipping city/state/country | Consistent geographic grouping |
| 6 | Proper Case `Category` | Consistent category labels |
| 7 | Set data types for Date, Qty, Amount, B2B | Enable correct time, numeric, and Boolean analysis |
| 8 | Add five quality flags | Make missing/structural states visible without overwriting source columns |
| 9 | Audit and remove six redundant exact business-row copies | Remove duplicated copies only, not repeated Order IDs |
| 10 | Remove `Unnamed: 22` from analytical output | Unclear extra source field was reviewed and excluded from reporting table |

## Derived quality fields

- `Amount_Status`: `Missing Amount` or `Amount Present`.
- `Courier_Status_Flag`: `Not Recorded` or `Recorded`.
- `Promotion_ID_Status`: `Not Recorded` or `Recorded`.
- `Fulfilled_By_Status`: `Not Applicable` for Amazon fulfilment; otherwise `Not Recorded` or `Recorded`.
- `Shipping_Location_Status`: `Incomplete` if any of the four shipping-location fields is missing, otherwise `Complete`.

## Reconciled checks

| Check | Result |
|---|---:|
| Source rows | 128,975 |
| Redundant exact copies removed | 6 |
| Final rows | 128,969 |
| Final columns | 28 |
| Distinct Order IDs | 120,378 |
| IDs appearing more than once | 6,840 |
| Rows belonging to repeated IDs | 15,431 |
| Additional rows beyond one per repeated ID | 8,591 |

Repeated Order IDs were retained. An inspected example contained different product identifiers/size information under the same order, so repeated key values must not be treated as duplicate rows.

## Missing values retained

| Field | Missing rows in final table | Decision |
|---|---:|---|
| Amount | 7,792 | Keep null; do not infer revenue from Qty |
| currency | 7,792 | Keep null |
| Courier Status | 6,872 | Keep null; retain separate Status field |
| ship-city/state/postal-code/country | 33 each | Keep null; location analysis excludes missing state rows |
| promotion-ids | 49,150 | Keep null; blank is not assumed to mean no promotion |
| fulfilled-by | 89,692 | Keep original blank for Amazon fulfilment; add derived applicability flag |

The 124 `Non-Amazon` rows in the final data all have missing `Amount`. No amount was imputed. These rows are retained.

## Metric cautions

- `Order Lines` is a row count, not distinct orders.
- Distinct orders should use distinct `Order ID` count: 120,378.
- `Recorded Amount` is the sum of non-null `Amount` values and includes cancelled rows; it is not confirmed realized revenue.
- Cancelled share in the dashboard is line-level: cancelled rows / total rows = 18,329 / 128,969 = 14.21%.
- March 2022 contains only 31 March in this source date range; it is not a full month.
