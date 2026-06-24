# Chart Selection Justification

## KPI Cards
**Question answered:** What is the overall business performance?  
**Chart type:** KPI cards.  
**Fields used:** Sales, Profit, Profit Margin, Average Order Value, Return Rate.  
**Design principle:** Important summary metrics are placed at the top for quick leadership review.  
**Mistake avoided:** Avoided hiding key numbers inside detailed charts.

## Sales Trend View
**Question answered:** How are sales and profit changing over time?  
**Chart type:** Line chart.  
**Fields used:** Order Date on columns, Sales and/or Profit on rows.  
**Design principle:** Time-based data is shown using a chronological line chart.  
**Mistake avoided:** Avoided using pie charts for time trends.

## Regional Performance View
**Question answered:** Which regions or states perform best?  
**Chart type:** Bar chart or map.  
**Fields used:** Region or State, Sales, Profit, Profit Margin.  
**Design principle:** Sorting by profit makes high and low performers easy to compare.  
**Mistake avoided:** Avoided unsorted bars that make comparison difficult.

## Category Profitability View
**Question answered:** Which categories and sub-categories drive profit or losses?  
**Chart type:** Horizontal bar chart or highlight table.  
**Fields used:** Category, Sub-Category, Sales, Profit, Profit Margin.  
**Design principle:** Profit is emphasized because leadership needs profitability, not only sales volume.  
**Mistake avoided:** Avoided judging category performance only by sales.

## Customer Segment View
**Question answered:** Which customer segments are most valuable or risky?  
**Chart type:** Bar chart.  
**Fields used:** Customer Segment, Sales, Profit, Return Rate.  
**Design principle:** Segment comparison is simple and readable.  
**Mistake avoided:** Avoided overloading the chart with too many measures.

## Shipping Performance View
**Question answered:** How does shipping mode and delivery delay affect performance?  
**Chart type:** Bar chart by shipping mode and delay bucket.  
**Fields used:** Ship Mode, Shipping Delay Bucket, Delivery Days, Profit, Return Rate, Customer Rating.  
**Design principle:** Delay buckets make operational performance easier to understand.  
**Mistake avoided:** Avoided showing every delivery-day value separately when buckets are clearer.

## Discount vs Profit View
**Question answered:** Does higher discounting reduce profit?  
**Chart type:** Scatter plot.  
**Fields used:** Discount, Profit, Sales, Category or Segment for color.  
**Design principle:** Scatter plots show relationships between two numerical fields.  
**Mistake avoided:** Avoided using a pie chart for relationship analysis.

## Return Analysis View
**Question answered:** Where are returns concentrated?  
**Chart type:** Bar chart or highlight table.  
**Fields used:** Return Flag, Category, Segment, Region, Return Rate.  
**Design principle:** Return rate is more useful than only return count because groups may have different order volumes.  
**Mistake avoided:** Avoided comparing only raw return counts without considering order count.

## Filters and Interaction
**Question answered:** How do performance patterns change by region, category, segment, date, ship mode, or campaign channel?  
**Chart type:** Dashboard filters and action filter.  
**Fields used:** Region, Category, Customer Segment, Order Date, Ship Mode, Campaign Channel.  
**Design principle:** Interactive filtering helps leadership explore business questions.  
**Mistake avoided:** Avoided creating a static dashboard with no decision-making interaction.
