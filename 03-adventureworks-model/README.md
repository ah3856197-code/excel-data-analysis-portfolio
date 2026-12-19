# AdventureWorks Sales Overview (Excel)

An interactive Excel dashboard built on Microsoft's AdventureWorks sample database, with a star-schema data model in Power Pivot, DAX measures, and a one-screen sales overview.

![Dashboard](dashboard.jpg)

## The question

Which product category and which country drive sales and profit, how have sales moved month by month, and where does the margin actually come from?

## The data

Microsoft AdventureWorks 2019 sample database, internet (web) sales channel only, downloaded as CSV from https://github.com/olafusimichael/AdventureWorksCSV under the MIT licence. Five clean tables and 60,398 order lines covering 27,659 orders from May 2011 to June 2014.

## What I did

- Loaded five tables into the Excel Data Model: FactInternetSales plus DimProduct, DimCustomer, DimDate and DimSalesTerritory.
- Built a star schema with four many-to-one relationships from the fact table to the dimensions, and marked DimDate as the date table.
- Wrote six DAX measures: Total Sales, Total Cost, Gross Profit, Gross Margin %, Orders and Customers. Orders uses DISTINCTCOUNT of SalesOrderNumber because one order can have several lines, and Customers uses DISTINCTCOUNT of CustomerKey because customer names repeat.
- Built the dashboard: six KPI cards (Total Sales, Gross Profit, Total Cost, Orders, Customers and Gross Margin %), sales by category, sales by country, and a monthly trend by year, with slicers for year, category and country.

## Key numbers

Total Sales 29,358,677 | Gross Profit 11,687,943 | Gross Margin 39.8% | 27,659 orders | 18,484 customers

## Findings

- Bikes bring in 28.3M of the 29.4M total (96%) and 11.1M of the gross profit, but Accessories has by far the best margin at 62.6%, against 39.2% for Bikes and 40.1% for Clothing.
- 2013 was the strongest year at 10.7M. The 2014 line drops because the data ends on 30 June 2014, so that is a partial year and not a fall in sales.
- The United States is the largest market by country at 9.37M, ahead of Australia at 9.06M. The level of grouping matters: the US is split across two territories, so counted by territory Australia looks first.

## Tools

Excel, Power Pivot, DAX, PivotTables, PivotCharts, Slicers

Gross profit here is sales minus product standard cost only. It does not include freight, tax or operating costs.
