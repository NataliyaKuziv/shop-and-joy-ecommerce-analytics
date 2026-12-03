# Shop&Joy | E-commerce Sales and Customer Analytics

This Python project explores sales and customer behavior at Shop&Joy, a Ukrainian online retailer in a course case study. It combines order and product data, customer and web session records, and daily USD/UAH rates to investigate sales fluctuations and identify opportunities to improve profitability and customer retention.

## Analysis

- Cleaned and combined Parquet, CSV, and SQLite data with exchange rates from the National Bank of Ukraine API.
- Explored the relationship between the exchange rate, average order value, and order volume.
- Identified products with above-average margins and below-average units sold, and compared acquisition channels using observed customer margins as a proxy for lifetime value.
- Used recency, frequency, and monetary value (RFM) to shortlist customers for a loyalty program and explored monthly sales patterns over two years.

## Key findings

- The USD/UAH rate had a weak negative correlation with average order value expressed in USD (**−0.153**) and a near-zero correlation with the notebook's order count metric (**0.006**).
- The high-margin, lower-volume shortlist included Luminarc mirrors and Samsung and Lenovo monitors. Organic and paid search ranked highest on average observed customer margin.
- Customers with an **RFM score of at least 12 out of 15** were shortlisted for the loyalty program. August, October, and January had among the highest monthly sales averages in the period analyzed.

The order-to-session join can repeat order lines for customers with multiple sessions. Sales totals, order counts, and margin comparisons should be validated before using them for business decisions.

## Run the project

Open [Shop_and_Joy_UA.ipynb](Shop_and_Joy_UA.ipynb) in Google Colab. Download `orders.parquet`, `products.csv`, and `sessions.db` from the [course data folder](https://github.com/cpython-projects/da_2603/tree/main/da_2603_final_project). Run the cells in order and upload each file when prompted. The notebook retrieves the exchange rates through the National Bank of Ukraine API.

**Tools** — Python, pandas, NumPy, SQLite, Requests, Matplotlib, and Seaborn.
