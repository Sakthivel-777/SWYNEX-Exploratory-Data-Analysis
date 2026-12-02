# Superstore Sales: Exploratory Data Analysis

**Dataset:** Cleaned Superstore sales data from Task 1 (9,993 rows; 21 original columns plus 2 helper columns, MONTH and YEAR, added for the pivots)
**Tool used:** Microsoft Excel (pivot tables and charts)
**Period covered:** 2014 to 2017

## Files
| File | Description |
|---|---|
| `SWYNEX_EDA_Superstore.xlsx` | Excel workbook with the cleaned data, pivot tables, insights and charts |
| `README.md` | This file |

## Workbook sheets
| Sheet | What it contains |
|---|---|
| `Cleaned_dataset` | Cleaned data from Task 1, with MONTH and YEAR helper columns |
| `EDA Analysis` | Key metrics, 10 pivot tables and the key insights |
| `EDA CHARTS` | 3 charts |

## Key statistics
| Metric | Value |
|---|---|
| Total sales | 2,296,919.70 |
| Total profit | 286,409.85 |
| Profit margin | 12.47% |
| Total quantity sold | 37,871 |
| Unique orders | 5,009 |
| Customers | 793 |
| Average order value | 458.56 |

Note: "Count of Order ID" in the Ship Mode and Segment pivots (9,993) counts line items, not unique orders.

## Analysis done (pivot tables)
- Category, region and segment wise sales and profit
- Top 10 sub-categories by sales and by profit
- Top 10 states by profit
- Year and month wise sales
- Year and month wise profit
- Ship mode performance
- Customer segment order quantity

## Charts
1. Category-wise Sales vs Profit
2. Monthly Sales Trend by Year
3. Region-wise Sales vs Profit

## Key insights
- Sales grew 51.5% from 2014 to 2017 (483,966 to 733,215).
- September, November and December bring 42.9% of total sales.
- Furniture earns only a 2.5% profit margin, while Office Supplies and Technology earn about 17%.
- Copiers are the most profitable sub-category (55,618 profit).
- West is the top region, and Central has the lowest margin (7.9%).
- California and New York together give 52.5% of total profit.
- Consumer is the biggest segment (50.6% of sales), but Home Office has the best margin (14.0%).

## Anomalies
- Two months made a loss: January 2015 (-3,281) and July 2014 (-841), even though most months were profitable.

## Method
Loaded the cleaned dataset from Task 1 into Excel, built pivot tables for each question, compared values across categories, regions, segments, years and months, and added charts for the main trends.
