# Amazon Sales Dashboard (Power BI)
An interactive Power BI dashboard that analyzes Amazon product sales and reviews.
![Dashboard](dashboard.png)

## Dataset
- Amazon_Combined_Data.xlsx: 89,082 orders from 2019 to 2022, in 6 columns (product category, product description, price, number of reviews, shipment, order date)
- The dashboard shows the latest year, 2022

## Key numbers (2022)
- YTD sales: $2.18M
- QTD sales: $811K
- Products sold: 27.75K
- Reviews: 19.42M

## What the dashboard shows
- Sales by month and by week
- Sales share by product category (Men Shoes 43%, Camera 23%, Men Clothes 16%)
- Top 5 products by sales and by reviews
- Filters for product category and quarter

## How I built it
- Loaded the Amazon sales data into Power BI and built a separate Date table (month, quarter, week)
- Wrote DAX measures: YTD Sales, QTD Sales, YTD Products Sold and YTD Reviews
- Added slicers for product category and quarter so every chart updates together

## Filtered views
Camera, Quarter 2:
![Camera Q2](dashboard-camera-q2.png)

Men Shoes, Quarter 4:
![Men Shoes Q4](dashboard-men-shoes-q4.png)

## Tools
Power BI, DAX, Excel

## Insights (2022)
- Men Shoes and Camera together made about 66% of sales
- Sales were highest in Q4 ($811K of $2.18M)
  
## Credit
Dashboard design follows a Data Tutorials YouTube tutorial: https://youtu.be/QhrnZGoSK70

