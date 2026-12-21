# Sales Performance Dashboard (Power BI)

An interactive retail sales analysis dashboard built using Microsoft Power BI and the Superstore dataset.

![Sales Performance Dashboard](Screenshots/Dashboard.png)

## Project overview
The dashboard provides a consolidated view of sales, orders, unique customers, and profit. It includes category and regional comparisons, a monthly sales trend, and interactive filters.

## Objectives
- Track key business metrics using KPI cards.
- Compare sales across product categories and regions.
- Compare profit across product categories.
- Explore monthly sales movement.
- Filter report visuals by region and order-date range.


## Dataset Source

- **Dataset:** Superstore Dataset
- **Contributor:** Vivek Chowdhury
- **Platform:** Kaggle
- **Source:** [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

- **File used:** `Sample - Superstore.csv` (9,994 rows, 21 columns, orders from January 2014 to December 2017).
- **Fields:** Order ID, Order Date, Ship Date, Customer ID, Region, Category, Sales, Discount, Quantity, and Profit.

This dataset is used for educational purposes and Power BI dashboard development. All credit for the original dataset goes to its contributor. Please refer to Kaggle for the dataset's licence and usage conditions.

## Key insights
- Technology leads in sales (about 0.84M) and profit (about 145K).
- Furniture has high sales (about 0.74M) but the lowest profit (about 18K).
- West is the top-selling region (about 0.73M), followed by East, Central and South.
- Monthly sales rise toward the end of the year, with peaks in September and November–December.

## Tools
- Microsoft Power BI Desktop
- Power Query Editor

## Data preparation
1. Inspected the imported dataset and its columns.
2. Set appropriate data types for date, numeric, and text fields.
3. Created a `Shipping Days` column from the difference between Ship Date and Order Date.
4. Renamed the imported query to `Superstore`.
5. Applied changes using **Close & Apply**.

## Dashboard contents

### KPI cards
- Total Sales
- Total Orders
- Total Customers
- Total Profit

### Visualizations
- Sales by Category
- Sales by Region
- Profit by Category
- Monthly Sales Trend

### Interactive filters
- Region slicer
- Order Date slicer (Between date range)

## How to open
1. Open Microsoft Power BI Desktop.
2. Clone or download this repository.
3. Open `PowerBI/Sales_Performance_Dashboard.pbix`.
4. If prompted, reconnect the source dataset.
5. Use the Region and Order Date slicers to explore the dashboard.

## Suggested repository structure
```text
Sales-Performance-Dashboard/
├── README.md
├── Documentation/
│   └── Sales_Performance_Dashboard_Documentation_Professional.docx
├── PowerBI/
│   └── Sales_Performance_Dashboard.pbix
├── Screenshots/
│   └── Dashboard.png
└── Dataset/
    └── Sample - Superstore.csv
```

## Author
**Sana Afrin**

## Project purpose
A learning project to practice data preparation, business intelligence, and dashboard design using Power BI.

## Training and Student Details

- **Institution:** Anudip Foundation
- **Trainer:** Mangali Rakesh
- **Student:** Sana Afrin
- **Student ID:** AF05337667
