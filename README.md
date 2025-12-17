# 📊 Retail Sales \& Profit Dashboard (Superstore)



This project analyzes retail sales and profitability using the well-known Superstore dataset.

The goal is to help businesses understand category performance, profitable regions, customer trends, and the relationship between discounts and profit.



The final dashboard is built in Power BI and includes KPIs, bar charts, maps, filters, a scatter plot, and time-series analysis.



##### 📁 Project Structure

Sales-Profit-Dashboard/

├── data/

│   └── superstore.csv

├── dashboard/

│   └── sales\_profit\_dashboard.pbix

├── results/

│   ├── dashboard\_screenshot.png

│   └── insights.txt

└── README.md



### 🎯 Problem Statement

Retail companies need clear visibility into sales performance, profitability, and customer behavior across categories, regions, and time periods.
This project builds an interactive BI dashboard to answer key business questions such as:

* Which categories and regions drive the most profit?
* Which cities contribute the most revenue?
* How do discounts impact profit?
* What are the monthly sales and profit trends?
* Which states generate higher profit margins?



### 📚 Dataset



Source: Superstore Dataset (Kaggle / Tableau Sample Superstore)

Rows: ~10,000+

Type: Retail transactional data



Key Columns

| Column                  | Description                |

| ----------------------- | -------------------------- |

| Order Date              | Date of purchase           |

| Category / Sub-Category | Product type               |

| Sales                   | Total revenue              |

| Profit                  | Profit from sale           |

| Discount                | Discount applied           |

| Quantity                | Units sold                 |

| Region / State / City   | Geography                  |

| Customer ID             | Unique customer identifier |





### 🛠 Tools Used



* Power BI Desktop
* DAX (for KPI measures)
* Data modeling \& cleaning
* Power Query
* Superstore dataset



### 📌 Approach



* Loaded \& cleaned the Superstore dataset in Power BI
* Converted date columns
* Corrected numeric data types
* Removed invalid rows
* Created calculated columns \& DAX measures
* Total Sales
* Total Profit
* Profit Margin
* Total Orders
* MonthYear sorting logic
* Built interactive filters
* Category slicer
* Order date slicer
* Developed visuals for sales \& profit analysis
* Monthly trend line chart
* Category-wise profit bar chart
* Region-wise profit bar chart
* State-wise filled map
* Top 10 cities by profit
* Scatter plot showing Discount vs Profit (with row-level Details)
* Designed layout, formatting, and theming for a clean dashboard
* Summarized business insights



### 📈 Dashboard Visuals Included



#### 🔹 KPI Cards

* Total Sales
* Total Profit
* Total Orders
* Profit Margin



#### 🔹 Filters

* Category filter
* Date range filter



#### 🔹 Charts \& Analytics

* Line Chart – Monthly Sales \& Profit Trends
* Bar Chart – Profit by Category
* Bar Chart – Top 10 Cities by Profit
* Bar Chart – Profit by Region
* Filled Map – State-wise Sales, Profit, and Profit Margin
* Scatter Plot – Discount vs Profit (order-level correlation)



### 🔍 Key Insights (Business Interpretation)

* Technology category generates the highest profit across all segments.
* Furniture contributes revenue but suffers from lower profitability.
* West Region leads in total profit, followed by the East.
* New York City and Los Angeles are top-performing cities in profit contribution.
* Higher discounts strongly correlate with lower profits, revealed by the scatter plot.
* Monthly trends show inconsistent profit despite high sales, signaling discount or cost-related inefficiencies.
* States along the West Coast show strong sales and margin performance.
* All insights are exportable from the dashboard and saved in results/insights.txt.



### 🧪 How to Run the Dashboard

1. Download the .pbix file from the dashboard/ folder
2. Open in Power BI Desktop
3. Use the slicers (Category, Date) to filter data
4. Hover on visuals to explore tooltips, trends, and correlations



### 🚀 Future Improvements

* Add forecasting for sales using Power BI analytics
* Build a data-driven pricing recommendation using Python
* Add YoY growth KPIs
* Deploy using Power BI Service
