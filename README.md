# Automobile-Sales-Data-Analysis
This Power BI project analyzes **automobile sales data** to uncover insights about vehicle performance, sales trends, regional demand, and revenue drivers.   The dashboard provides a comprehensive overview of the automobile market, enabling data-driven decisions in marketing, inventory, and dealership management.
Key DAX Measures

Performance KPIs

Total Revenue = SUM('Sales'[Revenue])
Total Profit = SUM('Sales'[Profit])
Total Units Sold = SUM('Sales'[Units_Sold])
Avg Selling Price = DIVIDE([Total Revenue], [Total Units Sold])
Profit Margin % = DIVIDE([Total Profit], [Total Revenue]) * 100


Time-based Analysis

Revenue YTD = TOTALYTD([Total Revenue], 'Sales'[Date])
Profit YTD = TOTALYTD([Total Profit], 'Sales'[Date])
Monthly Growth % = 
VAR PrevMonth = CALCULATE([Total Revenue], DATEADD('Sales'[Date], -1, MONTH))
RETURN DIVIDE([Total Revenue] - PrevMonth, PrevMonth) * 100


Top Performer Metrics

Top Brand = 
TOPN(1, SUMMARIZE('Sales', 'Sales'[Vehicle_Brand], "Revenue", [Total Revenue]), [Total Revenue], DESC)

Top Model = 
TOPN(1, SUMMARIZE('Sales', 'Sales'[Model], "Revenue", [Total Revenue]), [Total Revenue], DESC)

📈 Power BI Report Pages
1️⃣ Executive Summary

KPIs: Total Revenue, Total Profit, Units Sold, Profit Margin

Year-over-Year comparison

Trend line: Monthly revenue and profit

Cards: Top brand, top model

2️⃣ Sales Performance

Column chart: Revenue by Vehicle Brand

Matrix: Dealer vs Segment (Revenue, Units Sold)

Line: Revenue growth by Month

3️⃣ Profit & Margin Analysis

Bar: Profit by Brand

Scatter: Revenue vs Profit Margin by Segment

Gauge: Average Profit Margin %

4️⃣ Regional & Dealer Insights

Map visual: Sales by Region or Dealer

Table: Top 10 Dealers by Profit

KPI: Region with highest sales growth

5️⃣ Discount Impact Analysis

Line chart: Discount % vs Revenue

Bar: Average Discount by Brand

Insight: Does higher discount lead to more sales?

6️⃣ Salesperson Performance

Table: Total Revenue, Units Sold, Avg Profit by Salesperson

Bar: Top-performing employees

💡 Insights & Findings (Example)

SUVs and Sedans are the top-selling segments, contributing over 60% of total revenue.

Toyota and Ford consistently lead in both sales and profit.

Q4 shows the highest sales each year — driven by festive discounts.

Dealers in California and Texas report the largest revenue share.

Average Profit Margin is around 14–18%, varying across vehicle types.

High discounts slightly boost sales volume but reduce profit margins.

📬 Business Impact

Supports data-driven decision-making for production planning and marketing.

Helps identify profitable brands and dealership regions.

Enables tracking of discount strategies and sales campaigns.

Provides KPIs for sales performance evaluation.
