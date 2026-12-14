# Sales Performance Dashboard

**Power BI dashboard that cleans a messy 1,000-row sales dataset and uses DAX to analyze orders, products and profit trends across regions.**

## **Dataset**

`SalesData_1000Rows_WithIssues_copy.csv` contains 1,020 customer orders with these columns:

| **Column** | **Description** |
|---|---|
| OrderID | Unique order identifier |
| OrderDate | Order date (text, `dd-MM-yyyy`) |
| CustomerName | Customer who placed the order |
| Region | East, West, North or South |
| Product | Monitor, Laptop, Bookshelf, Headphones, Cabinet, Office Desk, Desk Chair, Smartphone |
| Category | Electronics or Furniture |
| Quantity, UnitPrice | Units ordered and price per unit |
| Sales, Cost, Profit | Financial values per order |

**Known data issues:** 18 duplicate rows, missing values (CustomerName 42, Region 24, Product 24, OrderDate 2, Sales 3, Profit 2,

## **1. Data Cleaning (Power Query)**

1. Imported the CSV with **Get Data → Text/CSV → Transform Data**.
2. **Removed duplicates** across all columns (1,020 → 1,002 rows).
3. **Standardized OrderDate** using *Change Type → Using Locale* (Date, English (United Kingdom)) so `dd-MM-yyyy` is read correctly.
4. **Handled missing values:**
   - CustomerName, Region, Product: replaced nulls with `Unknown`.
   - OrderDate, UnitPrice, Sales, Cost, Profit: removed the few affected rows rather than guessing values.
5. Set correct data types and loaded the result with **Close & Apply** (993 clean rows).

## **2. Visualizations**

| **Visual** | **Fields** |
|---|---|
| **Pie chart:** order distribution by region | Legend: `Region`, Values: Count of `OrderID` |
| **Column chart:** top 5 trending products | Axis: `Product`, Values: Count of `OrderID`, Top N filter = 5 |
| **Line chart:** profit trend over time | Axis: `OrderDate` (Year), Values: Sum of `Profit` |

The dashboard also has KPI cards (Total Orders, Total Sales, Total Profit, Profit Margin, Avg Profit per Order) 

## **3. DAX**

```DAX
-- Calculated table
EastRegionOrders = FILTER(SalesData, SalesData[Region] = "East")

-- Calculated column
ProfitCostDifference = SalesData[Profit] - SalesData[Cost]

-- Measures
TotalProfit = SUM(SalesData[Profit])
TotalOrders = COUNTROWS(SalesData)
ProfitMargin % = DIVIDE([TotalProfit], SUM(SalesData[Sales]), 0)
AvgProfitPerOrder = DIVIDE([TotalProfit], [TotalOrders], 0)
```

## **Key Insights**

- **East** has the most orders (260, 26% of the total), followed by South (252).
- **Monitor** is the most ordered product (131 orders), with Laptop close behind (130).
- Profit peaked in **1986** and was lowest in **2025**.
- East is also the most profitable region; North is the least profitable.
- **Furniture** accounts for about 51% of total profit, and the overall profit margin is about **5.4%** of sales.

## **Repository Structure**

```
├── SalesData_1000Rows_WithIssues_copy.csv   # raw dataset
├── SalesDashboard.pbix                      # Power BI report               
└── README.md
```
## **Tools**

**Power BI Desktop, Power Query, DAX**

## **Author**

**Amita Maria Abraham**, [GitHub](https://github.com/amita-abraham)
