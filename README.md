# Business Sales Performance Analytics (Power BI)
"An interactive 2-page Power BI executive dashboard analyzing 4 years of retail sales, profitability drivers, regional growth, and discount leakage using the Superstore dataset".

Page 1: Executive Sales Overview
Sales Overview

Page 2: Profitability Leaks & Strategic Recommendations
Profitability Recommendations

Key Metrics (2014–2017)
- Total Revenue: $2.30M (+51.5% growth from 2014 to 2017)
- Total Profit: $286.41K
- Overall Profit Margin: 12.47%
- Total Orders: 5,009
- Average Order Value (AOV): $458.56

Key Insights & Recommendations
1. Cap Discounts at 20%: Orders with 0%–20% discounts generate $421.8K in profit, while discounts above 20% cause $135.4K in net losses. Enforcing a 20% approval cap immediately protects margins.
2. Scale High-Margin Categories:Technology ($145.5K profit, 17.4% margin) and Office Supplies ($122.5K profit, 17.0% margin) drive 93.6% of total profit, whereas Furniture (2.5% margin) suffers losses in Tables (-$17.7K) and Bookcases (-$3.5K).
3. Prioritize High-Growth Regions: Expand marketing in West (+33.4% YoY) and South (+31.3% YoY), while auditing discounting in Central (24.0% avg discount, 7.9% margin).
4. Prepare for Q4 Seasonality: Q4 generates 38.2% of annual revenue ($878.1K), peaking in September, November and December.

Tools & Techniques Used
- Power Query: Date locale parsing, duplicate removal, and custom helper columns (`Profit Margin %`, `Shipping Days`, `Discount Tier`, `Year`, `Month`, `Month Name`).
- DAX: Custom measures for `Total Revenue`, `Total Profit`, `Profit Margin %`, `Total Orders` and `AOV`.
- Data Visualization: Interactive slicers, dual-axis trend analysis, category drill-downs and Top/Bottom N filtering.
