# Shop&Joy | E-commerce Sales and Customer Analytics

**Business case study · Python · Exploratory Data Analysis · Customer Segmentation**

## Project Overview

This project investigates sales performance and customer behavior at Shop&Joy, a Ukrainian online retailer in a course case study. The objective is to identify factors associated with sales fluctuations in 2025 and develop data-driven recommendations to improve profitability, customer retention and sales stability.

## Business Objectives

- Identify sales trends and potential seasonal patterns over two years.
- Identify valuable customers for a loyalty program using RFM segmentation.
- Compare customer acquisition channels using observed customer margins.
- Identify high-margin products with below-average sales volumes.
- Evaluate the relationship between USD/UAH exchange rates, average order value and order volume.

## Data Sources

| Source | Format | Description |
| --- | --- | --- |
| `orders.parquet` | Parquet | Customer order records |
| `products.csv` | CSV | Product assortment and product information |
| `sessions.db` | SQLite | Customer and web session tables (`customers`, `sessions`) |
| National Bank of Ukraine | API | Daily USD/UAH exchange rates |

## Tools & Technologies

Python, pandas, NumPy, SQLite, Requests, Matplotlib, Seaborn and Google Colab.

## Data Preparation & Methodology

The analysis combined order, product, customer, session and exchange-rate data into an analytical dataset. The workflow included data cleaning, integration of multiple file formats, aggregation of sales metrics, time-series exploration, correlation analysis, customer segmentation and data visualization.

## 1. Sales Trends & Seasonality

**Business question:** Are there recurring seasonal patterns in sales?

Monthly sales totals were analyzed across the two-year period to identify fluctuations and potential demand patterns.

![Monthly sales trend](images/sales_trend.png)

*Figure 1. Monthly sales in UAH, July 2023–July 2025.*

Following the initial period, reported monthly sales generally fluctuated around UAH 3–4 billion. The series shows recurring peaks and declines, although two years of observations are not sufficient to establish robust seasonality.

![Average monthly sales](images/monthly_seasonality.png)

*Figure 2. Average sales by calendar month, in UAH.*

Average monthly sales ranged from approximately UAH 2.3 billion to UAH 3.8 billion. August, October and January were among the strongest months, while June and February were relatively weak.

**Business implication:** Align inventory planning and marketing campaigns with observed demand patterns, and validate seasonality using additional years of data.

## 2. Customer Segmentation — RFM Analysis

**Business question:** Which customers should be invited to a loyalty program?

RFM analysis evaluates customer behavior using three complementary metrics:

| Metric | Definition | Calculation |
| --- | --- | --- |
| Recency (R) | Time since the last purchase | Latest dataset order date minus customer's last order date |
| Frequency (F) | Number of purchases | Count of distinct order IDs per customer |
| Monetary (M) | Total customer spending | Sum of order amounts |

### Recency

![Recency distribution](images/rfm_recency.png)

*Figure 3. Number of customers by days since their last purchase.*

The distribution is concentrated toward recent purchases. Customers inactive for 100–300 days represent a potential reactivation audience.

### Frequency

![Frequency distribution](images/rfm_frequency.png)

*Figure 4. Number of customers by purchase frequency.*

Most customers made relatively few purchases, typically one to five, while a smaller group purchased much more frequently. This suggests an opportunity to encourage repeat purchases.

### Monetary

![Monetary distribution](images/rfm_monetary.png)

*Figure 5. Distribution of total customer spending.*

Customer spending is strongly right-skewed, with a small group of high-spending customers. Retaining these customers and encouraging additional purchases among lower-spending customers are potential priorities.

### Loyalty Program Selection

Customers with an **RFM score of at least 12 out of 15** were shortlisted for the loyalty program. Personalized offers, rewards and targeted reactivation campaigns could support retention.

## 3. Customer Value & Acquisition Channels

**Business question:** Which acquisition channels attract higher-value customers?

Acquisition channels were compared using average observed customer margin as a proxy for customer lifetime value (LTV), alongside the notebook's purchase-frequency metric.

![Acquisition channel comparison](images/acquisition_channels.png)

*Figure 6. Observed customer margin versus purchase-frequency metric by acquisition channel.*

| Channel | Observed performance | Proposed action |
| --- | --- | --- |
| Organic and Paid Search | Highest average observed customer margins | Evaluate opportunities to scale |
| Referral and Email | Intermediate performance | Encourage repeat purchases |
| Social and Affiliate | Lower observed margins and frequency metric | Review targeting and campaign efficiency |

**Business implication:** Validate acquisition costs and attribution before reallocating marketing budgets. Observed historical margin is not a forecast of lifetime value.

## 4. Product Profitability Analysis

**Business question:** Which high-margin products have relatively low sales volumes?

Products with above-average margins and below-average units sold were shortlisted and ranked by average margin.

![High-margin low-volume products](images/product_profitability.png)

*Figure 7. Top ten shortlisted products ranked by average margin.*

The shortlist includes Luminarc mirrors, Samsung and Lenovo monitors, and products from several other categories. Low visibility, pricing or targeting may contribute to low demand, but these explanations require further testing.

**Business implication:** Test featured product placements, remarketing, product bundles and targeted promotions while monitoring their impact on margin and sales volume.

## 5. Exchange Rate Impact

**Business question:** How are exchange-rate fluctuations related to average order value and order volume?

Daily USD/UAH exchange rates were combined with sales data and compared with monthly sales metrics.

![Exchange rate and sales metrics](images/exchange_rate.png)

*Figure 8. Monthly USD/UAH exchange rate, average order value in USD and order-count metric (scaled for display in the original chart).*

| Relationship | Correlation | Interpretation |
| --- | ---: | --- |
| USD/UAH rate vs. average order value in USD | -0.153 | Weak negative relationship |
| USD/UAH rate vs. notebook order-count metric | 0.006 | Near-zero linear relationship |

The exchange rate increased from approximately 36 to 42 UAH per USD. Average order value in USD showed a weak negative association with the rate, while the order-count metric showed almost no linear association. These results do not establish causation; currency conversion itself may influence USD-denominated order values.

## Business Recommendations

| Area | Recommended action |
| --- | --- |
| Customer retention | Launch a loyalty program for high-RFM customers and personalized reactivation offers for customers inactive for 100–300 days. |
| Marketing | Evaluate scaling Organic and Paid Search and improving Referral and Email campaigns. Review Social and Affiliate efficiency. |
| Sales planning | Use observed monthly patterns to guide inventory and promotional planning. |
| Product profitability | Increase visibility of high-margin, low-volume products and test cross-selling and bundles. Review low-margin products. |
| Pricing | Evaluate UAH price-stability promotions and monitor exchange-rate exposure. |
| KPI monitoring | Track average order value, purchase frequency, margins and exchange-rate relationships monthly. |

## Limitations & Data Quality

- Joining orders to sessions may duplicate order lines for customers with multiple sessions. Sales totals, order counts and margins should be validated against the original order data before business use.
- Observed customer margin is a historical proxy for LTV, not a predictive lifetime-value model.
- Two years of data provide limited evidence for recurring seasonality.
- Correlation does not establish a causal relationship.
- Figures are extracted from the original project presentation; their original chart labels are retained, with English captions provided here.

## Run the Project

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NataliyaKuziv/shop-and-joy-ecommerce-analytics/blob/main/Shop_and_Joy_UA.ipynb)

Follow these steps to reproduce the analysis:

1. Open the notebook in Google Colab using the button above.
2. Download the required datasets from the [data folder](./data):
   - `orders.parquet`
   - `products.csv`
   - `sessions.db`
3. Run the notebook cells in sequential order.
4. Upload the datasets when prompted.

The notebook automatically retrieves historical USD/UAH exchange rates through the National Bank of Ukraine API.

## Conclusion

This case study demonstrates an end-to-end analytical workflow, from integrating heterogeneous data sources to exploring sales trends, segmenting customers, comparing acquisition channels and translating analytical findings into actionable business recommendations.
