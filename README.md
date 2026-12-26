###  Intermediate-Assessment-Codethon
Intermediate Assessment - Codeathon The assignment includes a dataset and a Word file. The Word file contains 3 questions. Use the Excel file (dataset) to answer the questions.
# Sales Data Analysis using Power BI

A Power BI project that cleans a raw customer order dataset and analyses order and profit trends using Power Query, visualizations and DAX.

## Tools Used

- Power BI Desktop
- Power Query Editor
- DAX

## Dataset

`SalesData_1000Rows_WithIssues_copy.csv` contains 1,020 rows and 11 columns: OrderID, OrderDate, CustomerName, Region, Product, Category, Quantity, UnitPrice, Sales, Cost and Profit.

It had missing values and duplicate entries, and required date type conversion.

## Data Cleaning

- Removed duplicate records based on `OrderID`
- Converted `OrderDate` to the Date data type
- Replaced missing CustomerName, Region and Product values with "Unknown"
- Filled missing UnitPrice, Sales, Cost and Profit values using the related columns
- Removed rows with no OrderDate

The final cleaned table has **998 rows**.

## Visualizations

| Visual | Purpose |
|---|---|
| Pie Chart | Order distribution by region |
| Column Chart | Top 5 products by number of orders |
| Line Chart | Profit trend by year |
| Card | Total profit |

## DAX Calculations

**Calculated table**

```DAX
EastRegionOrders =
FILTER (
    SalesData_1000Rows_WithIssues_copy,
    SalesData_1000Rows_WithIssues_copy[Region] = "East"
)
```

**Calculated column**

```DAX
ProfitCostDifference =
SalesData_1000Rows_WithIssues_copy[Profit] - SalesData_1000Rows_WithIssues_copy[Cost]
```

**Measure**

```DAX
TotalProfit = SUM ( SalesData_1000Rows_WithIssues_copy[Profit] )
```

## Key Results

- **Total profit:** 5,127,738
- **Orders by region:** East 262, South 254, West 230, North 228, Unknown 24
- **Top 5 products by orders:** Monitor (132), Laptop (131), Bookshelf (129), Cabinet (125), Headphones (120)



**Nikhila K**
M.Sc. Computer Science | Aspiring Data Analyst
