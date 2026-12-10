# Superstore Sales Dashboard (Excel)

Interactive Excel dashboard analysing Superstore sales, profit and discounting. Built with PivotTables, PivotCharts, the Data Model and Slicers (Category, Ship Date year, Segment, Discount).

![Dashboard](dashboard.jpg.png)

## What I did
- Checked and cleaned the data in Power Query, including removing a duplicated row
- Added calculated fields that were not in the original data: Discount Value (Sales x Discount), COGS (Sales - Profit) and Discount Impact (Discount Value / Sales)
- Used the Data Model to calculate the median discount instead of the average, because outliers skew the average and give a misleading number
- Built the dashboard with Slicers so every KPI card and chart can be filtered

## Key numbers
Net Sales 2,296,919 | Net Profit 286,409 | Margin 12% | Median Discount 20%

## Findings
- Technology has the highest sales (836,154) and profit (145,455)
- Furniture has the weakest profit: about 18K on 742K sales (roughly 2.5% margin), compared with about 17% for Office Supplies and Technology
- Discounts of 30% and above lose money, while sales with no discount make the most profit
- Consumer is the largest segment, with about half of total sales

## Tools
Excel, Power Query, PivotTables, Data Model
