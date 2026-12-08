# Cafe Sales Data Cleaning with Excel Power Query

## What this project is

A cleaning project on a deliberately messy cafe sales dataset, done entirely in Excel Power Query. The aim was to turn a file full of missing values, placeholder text and wrong types into a table that can be analysed, with repeatable query steps instead of manual edits.

## The dataset

"Cafe Sales - Dirty Data for Cleaning Training" from Kaggle: https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training

It is a synthetic practice dataset: 10,000 rows with errors injected on purpose. It does not describe a real cafe. Columns: Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date.

## Cleaning steps

Every step is a Power Query (M) step, so the clean reruns from the raw CSV on refresh.

1. Load the CSV and promote headers.
2. Replace `UNKNOWN`, `ERROR` and empty strings with null across the data columns.
3. Trim whitespace and remove non-printing characters from Item, Payment Method and Location.
4. Set types: Quantity whole number, Price Per Unit and Total Spent decimal, Transaction Date date.
5. Rebuild a missing Price Per Unit from the item name, using each item's price.
6. If Price Per Unit is still missing, derive it as Total Spent / Quantity.
7. If Quantity is missing, derive it as Total Spent / Price Per Unit.
8. If Total Spent is missing, calculate Quantity x Price Per Unit.
9. Remove rows where Total Spent could not be established.
10. Rebuild Item from Price Per Unit, only where the price identifies exactly one item.
11. Remove rows where Item could not be established.
12. Fill remaining nulls in Payment Method and Location with "Unknown".
13. Load the cleaned table to a worksheet.

## Result

9,499 of 10,000 rows were kept. The 501 dropped rows are ones where neither Item nor Total Spent could be recovered, so nothing reliable was left. A deliberate trade-off: a smaller table you can trust beats a complete one holding invented numbers.

## Finding: price does not identify an item

Several items share a price here, so price alone cannot say what was sold. Only four prices map to one item:

| Price Per Unit | Item |
| --- | --- |
| 1 | Cookie |
| 1.5 | Tea |
| 2 | Coffee |
| 5 | Salad |

Prices 3 and 4 are ambiguous: 3 could be Cake or Juice, 4 could be Sandwich or Smoothie. So step 10 fills Item only where the price is unambiguous, and some rows stay unknown. Guessing would add false certainty, which is worse than a known gap.

## Tools

Microsoft Excel Power Query (M).

## What I would do next

Turn the query into a reusable function so it can clean any file in this format, then build a small dashboard on the cleaned table.
