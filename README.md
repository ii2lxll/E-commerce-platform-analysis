# Amazon Sales & Fulfilment Analytics | Excel Dashboard

An end-to-end e-commerce analytics portfolio project built in **Microsoft Excel**. The project uses **Power Query** for data preparation, **PivotTables and PivotCharts** for analysis, and **Slicers + a Timeline** to create an interactive dashboard.

![Amazon Sales Performance Dashboard](screenshots/dashboard_preview.jpg)

## Project at a glance

| Item | Result |
|---|---:|
| Raw source rows | 128,975 |
| Final analytical rows | **128,969** |
| Final analytical columns | **28** |
| Distinct Order IDs | 120,378 |
| Total units (`Qty`) | **116,646** |
| Recorded amount (`Amount`) | **INR 78,590,043.30** |
| Cancelled order lines | **18,329 (14.21%)** |
| Date coverage | 31 Mar 2022 – 29 Jun 2022 |

> **Metric definition:** “Order Lines” means rows in the cleaned analytical table. It is not the same as the number of distinct orders. The dataset contains 120,378 distinct `Order ID` values across 128,969 rows.

> **Financial caution:** the dashboard uses **Recorded Amount**, not recognized revenue. The sum includes amounts recorded on rows with different statuses, including cancelled rows. It must not be interpreted as realized sales revenue without a separate business rule and reconciliation.

## Business questions

- How does recorded order value and unit volume change over time?
- Which product categories contribute the most units and recorded amount?
- Which Indian states have the highest recorded order-line volume and amount?
- How are order lines distributed across statuses?
- How do Amazon and Merchant fulfilment compare?
- Where are important data-quality gaps, and which missing values should remain un-imputed?

## Dashboard features

The Excel dashboard contains five KPI cards and eight analytical views, with interactive filters:

- **KPI cards:** Total Order Lines, Total Units, Recorded Amount (INR), Cancelled Order Lines, Cancelled Share.
- **Time analysis:** Monthly Recorded Amount and Monthly Units Sold.
- **Product analysis:** Units Sold by Product Category and Recorded Amount by Product Category.
- **Geographic analysis:** Units Sold by State and Recorded Amount by State.
- **Operations analysis:** Order Status Distribution and Order Lines by Status and Fulfilment.
- **Interactive controls:** Category, Fulfilment, Status, State slicers, and a Date Timeline.

The slicers and Timeline were connected to compatible PivotTables and tested in the workbook. A selection should update the connected charts and linked KPI calculations; the available connections depend on shared PivotTable source/cache compatibility.

## Key findings

### Product categories

| Category | Units sold | Recorded amount (INR) |
|---|---:|---:|
| Set | 45,287 | 39,202,022.03 |
| Kurta | 45,044 | 21,299,013.70 |
| Western Dress | 13,943 | 11,216,072.69 |
| Top | 9,903 | 5,347,792.30 |
| Ethnic Dress | 1,053 | 791,217.66 |
| Blouse | 863 | 458,408.18 |
| Bottom | 398 | 150,667.98 |
| Saree | 152 | 123,933.76 |
| Dupatta | 3 | 915.00 |

- **Set** is the largest category by units (45,287), narrowly ahead of **Kurta** (45,044).
- Together, Set and Kurta account for **77.44%** of all recorded units.
- Set also has the highest recorded amount. These are descriptive findings, not profit or margin findings.

### Monthly trend

| Month | Order lines | Units | Recorded amount (INR) |
|---|---:|---:|---:|
| Mar 2022 | 171 | 156 | 101,683.85 |
| Apr 2022 | 49,065 | 44,206 | 28,838,708.32 |
| May 2022 | 42,037 | 38,009 | 26,225,004.75 |
| Jun 2022 | 37,696 | 34,275 | 23,424,646.38 |

- April is the highest month in both units and recorded amount in this extract.
- **March is a partial month**: the source date range starts on 31 March 2022. Do not compare March directly with full months as if coverage were equal.

### Geographic performance

Top states by units in the cleaned data:

| State | Units | Recorded amount (INR) |
|---|---:|---:|
| Maharashtra | 20,327 | 13,334,595.14 |
| Karnataka | 15,901 | 10,481,114.37 |
| Tamil Nadu | 10,412 | 6,515,650.11 |
| Telangana | 10,253 | 6,916,615.65 |
| Uttar Pradesh | 9,498 | 6,816,109.08 |

Maharashtra leads the state comparison by units in this dataset. Geographic records with incomplete shipping-location fields are retained in the cleaned table but excluded from state-level summaries where a valid state is required.

### Order status and fulfilment

| Status / fulfilment measure | Order lines | Units | Recorded amount (INR) |
|---|---:|---:|---:|
| Cancelled (all fulfilment types) | 18,329 | 5,657 | 6,919,284.30 |
| Amazon fulfilment (all statuses) | 89,692 | 84,084 | 54,319,516.00 |
| Merchant fulfilment (all statuses) | 39,277 | 32,562 | 24,270,527.30 |

- Cancelled lines represent **14.21% of all rows**, not 14.21% of distinct Order IDs.
- Amazon accounts for 69.55% of order lines; Merchant accounts for 30.45%.
- The cancelled amount remains part of the recorded amount total. It is not evidence of cash collected or retained revenue.

## Data preparation and quality decisions

The raw source contains 128,975 rows and 24 columns. The final analytical output contains 128,969 rows and 28 columns.

The Power Query workflow:

1. Imports the CSV and promotes the first row to headers.
2. Renames `index` to `Source_Row_Index` and standardizes `Sales Channel ` to `Sales Channel`.
3. Applies Trim and Clean to text fields.
4. Standardizes `ship-city`, `ship-state`, and `ship-country` to uppercase and applies Proper Case to `Category`.
5. Converts `Date`, `Qty`, `Amount`, and `B2B` to appropriate data types.
6. Adds quality flags: `Amount_Status`, `Courier_Status_Flag`, `Promotion_ID_Status`, `Fulfilled_By_Status`, and `Shipping_Location_Status`.
7. Removes six redundant exact business-row copies while excluding the unique source index and derived quality flags from the duplicate comparison.
8. Removes the reviewed, undefined `Unnamed: 22` source column from the analytical output.
9. Preserves original missing values rather than inventing amounts, locations, courier statuses, or promotion IDs.

### Important data-quality notes

| Field / issue | Observed in final clean data | Treatment |
|---|---:|---|
| `Amount` missing | 7,792 rows (6.04%) | Preserved as null; no monetary imputation |
| `currency` missing | 7,792 rows | Preserved as null |
| `Courier Status` missing | 6,872 rows | Preserved; status fields were not merged |
| Shipping location incomplete | 33 rows | Preserved; excluded from state analysis where state is missing |
| `promotion-ids` missing | 49,150 rows | Preserved; blank is not assumed to mean “no promotion” |
| `fulfilled-by` missing | 89,692 rows | Associated with Amazon fulfilment in this extract; raw blanks retained and a separate reporting flag added |
| Repeated `Order ID` values | 6,840 IDs occur more than once | Retained; these can represent multiple product lines within one order |

The 124 `Non-Amazon` rows have missing `Amount` in this extract. The available fields do not support reconstructing those amounts, so they remain missing. Positive `Qty` is not sufficient evidence to calculate a missing amount.

### Duplicate handling: two different concepts

- **Exact duplicate business rows:** six redundant copies were removed from the 128,975-row source, resulting in 128,969 analytical rows.
- **Repeated Order IDs:** 6,840 Order IDs occur more than once, covering 15,431 rows. The 8,591 additional rows beyond one per repeated ID are not duplicate records by themselves. These rows were retained because order IDs can contain multiple product lines.

## Tools and skills demonstrated

- Microsoft Excel (Microsoft 365 / Excel for Mac)
- Power Query and M language
- Data profiling and data-quality investigation
- Data type conversion and text standardization
- Exact-duplicate auditing versus repeated-key analysis
- PivotTables and PivotCharts
- KPI definition and calculation
- Interactive Slicers and Date Timeline
- Dashboard layout, formatting, and business communication

## Repository structure

```text
Amazon-Sales-Analysis-Excel-Portfolio/
├── README.md
├── .gitignore
├── PUBLISH_TO_GITHUB_AR.md
├── screenshots/
│   └── dashboard_preview.jpg
├── power_query/
│   ├── Clean_Data_Rebuild.m
│   ├── Order_ID_Duplicate_Audit.m
│   └── README.md
├── docs/
│   ├── analysis_results.md
│   └── data_quality_and_cleaning.md
├── data/
│   ├── raw/          # Local only; source CSV is not included
│   └── processed/    # Local only; row-level cleaned data is not included
└── workbook/
    └── README.md     # Instructions for adding the final workbook
```

