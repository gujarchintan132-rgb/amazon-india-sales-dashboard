# Amazon India Sales Dashboard

**Student:** [Chintan Lilachand Gujar]  
**Tool used:** Microsoft Excel

## 1. Project Overview
This project analyses Amazon India order and sales data using Microsoft Excel. The dashboard is designed to help understand sales performance, profitability, product categories, order status, payment methods, fulfilment methods and state-wise sales.

## 2. Dataset
- **Records:** 10,000 orders
- **Columns:** 13
- **Date range:** 1 January 2024 to 30 August 2026
- **Main fields:** Order ID, Order Date, Category, Product, Quantity, Unit Price, Discount, Total Sales, Profit, Payment Method, Fulfilment, Order Status and Ship State.

The original dataset is included in the `data/` folder and should remain unchanged.

## 3. Data Preparation
The dataset was checked for missing values and duplicate rows.
- Missing values found in the 13 columns: 0
- Duplicate rows found: 0
- The order date range was checked against the source data.
- The workbook contains separate objective/analysis sheets and a final Dashboard sheet.

**Cancelled and returned orders:** Order status is retained as a separate field and is analysed in the order-status view. The return and cancellation rates below are calculated as the number of orders in that status divided by all 10,000 orders. Total Sales and Profit are reported as present in the supplied dataset; they have not been adjusted here to remove cancelled or returned orders.

## 4. KPI Definitions
The following definitions are used for the overall dataset:

- **Total Sales:** Sum of `Total_Sales_INR` = ₹155,789,893.89
- **Total Profit:** Sum of `Profit_INR` = ₹33,167,008.49
- **Total Orders:** Count of unique `Order_ID` = 10,000
- **Units Sold:** Sum of `Quantity` = 10,000
- **Average Order Value (AOV):** Total Sales ÷ Total Orders = ₹15,578.99
- **Profit Margin %:** (Total Profit ÷ Total Sales) × 100 = 21.29%
- **Return Rate %:** (Returned Orders ÷ Total Orders) × 100 = 4.85%
- **Cancellation Rate %:** (Cancelled Orders ÷ Total Orders) × 100 = 5.00%

## 5. Dashboard Preview
The Excel workbook contains a `Dashboard` sheet.

Add the full dashboard screenshot to the repository at `screenshots/dashboard.png`, then this preview will display:

![Amazon India Sales Dashboard](screenshots/dashboard.png)

A PDF export of the dashboard should also be saved as `screenshots/dashboard.pdf`.

## 6. Key Findings
1. **Electronics & Mobiles is the largest sales category**, contributing approximately 79.32% of total sales (₹123.57 million).
2. **Total sales are approximately ₹155.79 million**, with total profit of approximately ₹33.17 million and an overall profit margin of 21.29%.
3. **Delivered orders account for 81.47%** of all orders. Shipped orders account for 8.68%, cancelled orders 5.00% and returned orders 4.85%.
4. **UPI is the most-used payment method**, accounting for 4,972 orders (49.72% of all orders).
5. **Maharashtra has the highest state-wise sales** at approximately ₹29.55 million among the states in the dataset.

## 7. Recommendations
1. Review inventory and sales planning for Electronics & Mobiles, as this category contributes the largest share of sales.
2. Monitor returned and cancelled orders separately to identify possible causes and reduce avoidable order losses.
3. Continue monitoring payment and state-wise performance, including UPI usage and sales in Maharashtra, to guide customer experience and regional planning.

## 8. How to Use the Dashboard
Open the Excel workbook in the `dashboard/` folder and go to the `Dashboard` sheet. Use the available slicers to filter the connected PivotTables/charts. The dashboard visuals should update based on the selected filter values. Clear the slicer selection to return to the overall view.

## 9. Limitations
- This analysis is based only on the supplied dataset and its available fields.
- The dataset does not explain the reasons for cancellations or returns.
- Sales and profit totals are the values recorded in the source dataset; they have not been recalculated to exclude cancelled or returned orders.
- Findings describe the dataset and do not establish the causes behind sales patterns.

## Repository Structure
```text
amazon-india-sales-dashboard/
├── README.md
├── data/
│   └── Amazon_Sales_Data_India_Original.xlsx
├── dashboard/
│   └── Amazon_Sales_Data_India.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```

