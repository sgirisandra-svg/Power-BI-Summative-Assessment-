# Power-BI-Summative-Assessment-
Power BI Project including data cleaning, Dax calculations visualizations and sales analysis
# Power BI Sales & Profit Analysis

Project Overview

This project focuses on analyzing sales and profit data using Microsoft Power BI. The objective is to clean and transform raw data, perform DAX calculations, create meaningful visualizations, and identify useful business insights.

The project demonstrates the use of Power BI for data preparation, data analysis, and interactive reporting.

Tools & Technologies Used

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- GitHub
- CSV Dataset

Dataset Description

Dataset: "SalesData_1000Rows_WithIssues_copy.csv"

The dataset contains 1,000 sales records with information related to:

- Order ID
- Order Date
- Region
- Product
- Quantity
- Unit Price
- Sales
- Cost
- Profit

The dataset contained data quality issues that were addressed during the data cleaning and transformation process.

Project Workflow

1. Data Cleaning and Transformation

Data cleaning and preparation were performed using Power Query Editor.

Tasks included:

- Examining the dataset and identifying data quality issues.
- Handling blank and missing values.
- Removing unwanted blank rows and errors where required.
- Checking and handling duplicate records.
- Reviewing column names and data types.
- Preparing the cleaned dataset for analysis.

2. DAX Calculations

DAX formulas were used to create a calculated table, a calculated column, and a measure.

A. Calculated Table – EastRegionOrders

This calculated table filters records belonging to the East region.

EastRegionOrders =
FILTER(
    'SalesData_1000Rows_WithIssues_copy',
    'SalesData_1000Rows_WithIssues_copy'[Region] = "East"
)

Purpose: To create a separate table containing only orders from the East region.

B. Calculated Column – ProfitCostDifference

This calculated column calculates the difference between Profit and Cost.

ProfitCostDifference = [Profit] - [Cost]

Purpose: To calculate the difference between profit and cost for each individual record.

C. Measure – TotalProfit

This measure calculates the total profit.

TotalProfit =
SUM('SalesData_1000Rows_WithIssues_copy'[Profit])

Purpose: To calculate the total profit across the dataset and display it in a Card visual.

3. Data Visualizations

Three main visualizations and one KPI card were created.

A. Pie Chart – Order Distribution by Region

- Legend: Region
- Values: Count of OrderID

Purpose: To understand how orders are distributed across different regions.

B. Column Chart – Top 5 Trending Products

- Axis: Product
- Values: Count of OrderID
- Filter: Top 5 products based on Count of OrderID

Purpose: To identify the five most frequently ordered products.

C. Line Chart – Profit Trend Over Time

- X-axis: OrderDate
- Y-axis: Sum of Profit

Purpose: To analyze how profit changes over time and identify trends.

D. Card Visual – Total Profit

- Field: TotalProfit measure

Purpose: To display the overall profit as a key performance indicator (KPI).

4. Report Layout

The report page was arranged to provide a clear and organized view of the analysis.

- Report title: Sales & Profit Analysis
- Total Profit KPI card
- Order Distribution by Region pie chart
- Top 5 Trending Products column chart
- Profit Trend Over Time line chart

5. Key Learning Outcomes

Through this project, I gained practical experience in:

- Cleaning and transforming data using Power Query.
- Identifying and handling data quality issues.
- Creating calculated tables and calculated columns.
- Writing DAX measures.
- Applying filters to identify Top 5 products.
- Creating pie, column, and line charts.
- Designing a professional Power BI report.
- Presenting business data in a meaningful way.

6. Project Files

File| Description
"PowerBI_Summative_Assessment.pbix"| Power BI project file
"SalesData_1000Rows_WithIssues_copy.csv"| Source dataset
"README.md"| Project documentation

7. Dashboard Preview

The Power BI report includes regional order distribution, the five most frequently ordered products, profit trends over time, and a total profit KPI card.

Add your Power BI report screenshot here.

---

Conclusion

This project helped me understand the complete Power BI workflow, from data cleaning and transformation to DAX calculations and data visualization. It strengthened my practical knowledge of data analysis and report development using Microsoft Power BI.
