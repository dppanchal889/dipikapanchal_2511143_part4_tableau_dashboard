# Retail Executive Tableau Dashboard

## Business Problem Summary

The objective of this project was to build an executive Tableau dashboard for a retail company. The dashboard helps management monitor sales, profit, customer segments, product categories, shipping performance, discounts, and product returns. It provides a single view of business performance to support better decision-making.

---

## Dataset Description

The dataset used in this project is:

`data/dashboard_sales_data.xlsx`

The dataset contains retail order information, including:

* Order Date
* Ship Date
* Region
* Customer Segment
* Category
* Sub-Category
* Sales
* Profit
* Discount
* Ship Mode
* Return Flag
* Delivery Days

The data was connected directly to Tableau without modifying the original Excel file.

---

## Tableau Workbook Description

The Tableau workbook is saved as:

`tableau/executive_dashboard.twbx`

The workbook contains:

* Sales Trend View
* Regional Performance View
* Category Profitability View
* Customer Segment View
* Shipping Performance View
* Discount vs Profit View
* Return Analysis View
* Executive Dashboard with KPI cards and interactive filters

---

## Calculated Fields Created

The following calculated fields were created in Tableau:

* Profit Margin = Profit / Sales
* Cost = Sales - Profit
* Average Order Value = Sales / Number of Orders
* Return Rate = Returned Orders / Total Orders
* Shipping Delay Bucket = Fast, Standard, and Delayed delivery categories

---

## Dashboard Components

The dashboard includes:

* Dashboard title
* Total Sales KPI
* Total Profit KPI
* Profit Margin KPI
* Sales Trend chart
* Regional Performance chart
* Category Profitability chart
* Customer Segment chart
* Shipping Performance chart
* Discount vs Profit chart
* Return Analysis chart

---

## Filters and Interactions Used

Interactive filters included:

* Region
* Category
* Customer Segment

Dashboard filter actions were applied so that selecting values in the filters updates all charts automatically.

---

## Key Business Insights

Some important findings from the dashboard are:

* Sales remain fairly stable throughout the year.
* The South region generates the highest sales.
* Technology products contribute the highest profit.
* The Home Office customer segment has the highest sales.
* Higher discounts do not always result in higher profit.
* Standard Class shipping has the longest delivery time.
* Furniture products have the highest number of returns.
* There are opportunities to improve lower-performing regions and reduce product returns.

---

## Dashboard Story Summary

The dashboard provides a complete view of business performance by combining sales, profit, customer behaviour, shipping performance, discounts, and returns. It helps identify strong-performing areas, business risks, and opportunities for improvement. The dashboard supports management in making informed business decisions.

---

## Assumptions and Limitations

### Assumptions

* The dataset is accurate and complete.
* Delivery Days and Return Flag values are correct.
* All calculations are based on the available dataset.

### Limitations

* The dashboard uses historical data only.
* Marketing campaigns, customer feedback, and inventory information are not included.
* The dashboard does not predict future sales or customer behaviour.

---

## Screenshots Included

The repository includes the following screenshots:

* full_dashboard.png
* sales_trend_view.png
* regional_performance_view.png
* category_profitability_view.png
* filter_interaction_view.png
