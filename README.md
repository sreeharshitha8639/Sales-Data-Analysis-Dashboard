
Retail Sales & Profitability Analysis


📌 Project Overview

Analyzed 240 retail orders (793 total units sold) across four U.S. regions (Central, East, West, South) and three customer segments (Consumer, Corporate, Home Office) for the year 2025. While the business generated $177,102.80 in total revenue (an average order value of $737.93), it recorded an overall net loss of -$4,782.81. This analysis identifies the root causes of margin erosion across product categories, regions, and discounting tiers.

📊 Dashboard Preview


(Tip: Replace this link by dragging and dropping a screenshot of your Excel dashboard directly into the GitHub README editor.)

🛠️ Tools & Techniques Used

• Data Cleaning: Standardized inconsistent text casing and removed leading/trailing spaces in the Region column (e.g., converting " east " to "East") using TRIM and PROPER functions.
• KPI Modeling: Built dynamic summary metrics (SUM, AVERAGE) tracking Total Sales, Total Profit, Total Quantity, and Average Order Value.
• Data Aggregation: Created multi-dimensional Pivot Tables to evaluate performance by Region, Product, Month, and Category.
• Data Visualization: Designed interactive charts and conditional formatting to highlight loss-making products and seasonal trends.

🔍 Key Insights & Findings

• Aggressive Discounting Drives Net Losses: Orders with 0% discount generated $7,997.80 in profit across 123 transactions. However, orders with 20% and 40% discounts resulted in combined losses of -$12,808.78, turning an otherwise profitable business negative.
• High-Revenue Products Are Losing Money: 3D Printers ($74,700.00 in sales) and Conference Tables ($47,250.00 in sales) account for 68.9% of total revenue, yet they are the top loss drivers at -$3,465.00 and -$4,263.00 in net profit, respectively.
• Category Performance Gap: Office Supplies was the only profitable category (+$863.40), led by Appliances and Storage, whereas Furniture (-$4,060.36) and Technology (-$1,585.85) suffered heavy margin erosion.
• Regional & Seasonal Trends: Central led in revenue ($50,105.40), while the East region recorded the steepest loss (-$2,573.77). Monthly sales peaked in April ($21,714.80), whereas March (+$702.99) and January (+$497.26) were the strongest months for profitability.

💡 Business Recommendations

• Cap Maximum Discounts at 10%: Eliminate 20% and 40% discount tiers—especially on high-ticket items like Conference Tables, 3D Printers, and Oak Bookcases—to immediately restore positive profit margins.
• Re-price or Bundle Loss-Leading Furniture: Review supplier costs and shipping expenses for Conference Tables and Oak Bookcases in the East region, or bundle them with high-margin accessories (such as Smart Phones and Office Chairs).
• Replicate Q1 Pricing Strategies: Audit the pricing and promotional mix used in January and March—the only months with substantial positive profit—and apply those guardrails to high-volume months like April and June.

📂 Repository Structure

• Sales_Data_Analysis_Dashboard_1V-NJK.xlsx — Complete Excel workbook containing the raw dataset, cleaned data tab with KPI summary cards, and Pivot Table breakdowns.
