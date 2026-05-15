E-Commerce Sales Dashboard | Power BI Project
📌 Project Overview
This project is an interactive E-Commerce Sales Dashboard created using Microsoft Power BI.
The dashboard provides insights into sales performance, profit margins, order trends, geographic sales distribution, and category-wise analysis using multiple visualizations and DAX calculations.
The goal of this project is to analyze e-commerce business performance and help users understand sales patterns, customer demand, and profit distribution across different categories and locations.
📊 Dashboard Features
Sales Overview Dashboard
Total Sales
Total Target
Order Count
Monthly Sales Trend
Geographic Sales Analysis
City-wise sales distribution across India
Identification of high-performing and low-performing regions
Profit Analysis
Profit vs Quantity Scatter Chart
Max Profit Margin by Sub-Category
Category and Sub-category comparison
Sales Performance
Sales Target Achievement
State-wise Order Count Analysis
Revenue and Sales Category Classification
📈 Visualizations Used
KPI Cards
Donut Chart
Treemap
Scatter Chart
Line Chart
Funnel Chart
Matrix Table
Geographic Map Visualization
Column Chart
🧮 DAX Calculations Used
1. Year-to-Date (YTD) Sales
DAX
Year-to-Date(YTD) Sales =
TOTALYTD(
    SUM('Order Details'[Amount]),
    'List of Orders'[Order Date]
)
2. Revenue Calculation
DAX
Revenue =
'Order Details'[Amount] * 'Order Details'[Quantity]
3. Sales Category Classification
DAX
Sales Category =
IF(
    'Order Details'[Amount] > AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
4. Order Count
DAX
Order Count =
COUNT('Order Details'[Order ID])
5. Category Type
DAX
Category Type =
'Order Details'[Category] & " " & 'Order Details'[Sub-Category]
6. Average Profit in Delhi
DAX
Average Profit In Delhi =
CALCULATE(
    AVERAGE('Order Details'[Profit]),
    'List of Orders'[State] = "Delhi"
)
🗂️ Dataset Information
The dataset contains:
Order Details
Product Categories
Sales Amount
Profit
Quantity
State and City Information
Customer Information
Order Dates
🔍 Key Insights
Major metropolitan cities such as Delhi, Mumbai, Bangalore, Hyderabad, and Kolkata show higher sales activity.
Certain sub-categories like Furnishings, Saree, and Accessories contribute higher profit margins.
Monthly sales trends indicate fluctuations in customer demand throughout the year.
State-wise order analysis highlights strong business presence in selected regions.
🛠️ Tools & Technologies Used
Microsoft Power BI
DAX (Data Analysis Expressions)
Power Query
Data Visualization Techniques.
