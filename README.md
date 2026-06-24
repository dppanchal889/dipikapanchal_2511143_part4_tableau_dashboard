# Part 4 Tableau Dashboard

## Repository Name
Recommended GitHub repository name:

`dipikapanchal_2511143_part4_tableau_dashboard`

## Business Problem Summary
The retail leadership team needs an executive Tableau dashboard to monitor sales performance, profitability, regional performance, customer segment behavior, category profitability, shipping performance, discount impact, and return patterns. The dashboard should support business decision-making instead of only showing separate charts.

## Dataset Description
The dataset file is stored in `data/dashboard_sales_data.xlsx`.

Main fields inspected:

- Date fields: `order_date`, `ship_date`
- Geographic fields: `region`, `state`, `city`
- Categorical fields: `customer_segment`, `category`, `sub_category`, `product_name`, `ship_mode`, `campaign_channel`
- Numerical measures: `sales`, `quantity`, `discount`, `profit`, `delivery_days`, `customer_rating`
- Binary/flag field: `return_flag`

Dataset size used for planning: 4,200 records and 4,200 unique orders.

## Tableau Workbook Description
The Tableau packaged workbook must be saved as:

`tableau/executive_dashboard.twbx`

The workbook should include one executive dashboard and supporting sheets for trend, region, category, segment, shipping, discount, and return analysis.

## Calculated Fields Created
Create these calculated fields in Tableau:

1. **Profit Margin**  
   `SUM([Profit]) / SUM([Sales])`

2. **Cost**  
   `[Sales] - [Profit]`

3. **Average Order Value**  
   `SUM([Sales]) / COUNTD([Order ID])`

4. **Return Rate**  
   `SUM([Return Flag]) / COUNTD([Order ID])`

5. **Shipping Delay Bucket**  
   ```text
   IF [Delivery Days] <= 1 THEN "0-1 days"
   ELSEIF [Delivery Days] <= 3 THEN "2-3 days"
   ELSEIF [Delivery Days] <= 5 THEN "4-5 days"
   ELSE "6+ days"
   END
   ```

Optional useful calculated field:

6. **Profit Status**  
   `IF SUM([Profit]) >= 0 THEN "Profitable" ELSE "Loss Making" END`

## Dashboard Components
The executive dashboard should include:

- KPI cards: Total Sales, Total Profit, Profit Margin, Average Order Value, Return Rate
- Sales trend line chart
- Regional performance bar chart or map
- Category and sub-category profitability chart
- Customer segment comparison chart
- Shipping performance chart
- Discount vs profit scatter plot
- Return analysis chart

## Filters and Interactions Used
Recommended filters:

- Region
- Category
- Customer Segment
- Order Date
- Ship Mode
- Campaign Channel

Recommended interaction:

- Click a region or category chart to filter the rest of the dashboard.

## Key Business Insights Summary
The dataset shows total sales of ₹217,017,651.92, total profit of ₹33,306,312.84, profit margin of 15.3%, average order value of ₹51,670.87, and return rate of 4.5%. South is the highest-profit region, while Technology is the strongest profit category. Returns are highest in Furniture, so leadership should review product quality, delivery issues, and customer expectations in this area.

## Dashboard Story Summary
The dashboard should tell a leadership story from overall performance to business drivers. Start with KPI cards, then explain sales trend, regional differences, category profitability, customer segment behavior, discount impact, shipping performance, and return risk. The final dashboard should help leadership identify where to grow, where to control discounting, and where to reduce return or shipping risk.

## Assumptions and Limitations
- The `return_flag` field is assumed to use 1 for returned orders and 0 for non-returned orders.
- `delivery_days` is assumed to be the number of days between order and shipping or delivery.
- Profit margin is calculated as profit divided by sales.
- Average order value is calculated using unique order count.
- The dashboard is based only on the provided dataset and does not include external market, cost, or customer satisfaction data.

## Screenshots Included
Place the following screenshots in the `screenshots/` folder after exporting from Tableau:

- `full_dashboard.png`
- `sales_trend_view.png`
- `regional_performance_view.png`
- `category_profitability_view.png`
- `filter_interaction_view.png`

## Final Submission Checklist
- Dataset is in `data/`
- Tableau packaged workbook is in `tableau/`
- Output markdown files are in `outputs/`
- Screenshots are in `screenshots/`
- README is complete
- All required files are non-empty
- GitHub repository opens in incognito/private browser
