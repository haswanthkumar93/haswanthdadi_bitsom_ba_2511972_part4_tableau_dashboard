# Retail Executive Dashboard

## Business Problem Summary
The retail leadership team needed an executive dashboard to closely track sales performance, profitability, customer behavior, discount effects, and product return patterns. The goal was to develop a Tableau dashboard that surfaces actionable insights and supports strategic decisions for the business.

## Dataset Description
The analysis uses a retail sales transaction dataset containing the following fields:
- Order Date  
- Region  
- Category  
- Sub-Category  
- Customer Segment  
- Sales  
- Profit  
- Discount  
- Ship Mode  
- Return Status  

This dataset enables performance evaluation across multiple business dimensions.

## Tableau Workbook Description
A Tableau packaged workbook was created with KPI cards and several visualizations that address key business questions.  
Workbook file used: `tableau/executive_dashboard.twbx`.

## Calculated Fields Created
- Profit Margin: Profit divided by Sales.  
- Cost: Sales minus Profit.  
- Average Order Value: Sales divided by the total count of distinct orders.  
- Return Rate: Returned orders divided by total orders.  
- Delivery Days: Calculated shipping delay based on the difference between order date and delivery date.

## Dashboard Components

### KPI Cards
- Total Sales  
- Total Profit  
- Profit Margin  
- Average Order Value  

### Charts
- Monthly Sales Trend  
- Regional Sales Performance  
- Category Profitability View  
- Discount vs Profit Analysis  
- Return Analysis View  

## Filters and Interactions Used
Applied filters:
- Region  
- Category  
- Year of Order Date  

Dashboard interaction:
- A region-based action filter is applied across all charts.

## Key Business Insights
- Sales stayed relatively consistent over the year.  
- The South region contributed the highest sales.  
- The Technology category generated the strongest profitability.  
- Higher discount levels were associated with lower profit.  
- The Furniture category exhibited the highest return rate.

## Dashboard Story Summary
The dashboard brings out trends in sales, regional performance strengths, profitable categories, the impact of discounting, and areas of return-related risk. It offers leadership a holistic view of retail performance and helps pinpoint both opportunities and potential problem areas.

## Assumptions and Limitations
- Insights rely solely on the available dataset.  
- External market factors were not considered in the analysis.  
- Discount impact is evaluated only on historical data currently provided.  
- Customer lifetime value at an individual level was not assessed.

## Screenshots Included
- `full_dashboard.png`  
- `sales_trend_view.png`  
- `regional_performance_view.png`  
- `category_profitability_view.png`  
- `filter_interaction_view.png`