# Olist-ecommerce
An end-to-end business intelligence project analyzing the Brazilian e-commerce marketplace Olist, covering approximately 99K orders through an interactive 4-page Power BI dashboard.

The analysis explores sales performance, product and seller performance, customer retention, and delivery operations.

# Business problem
E-commerce businesses generate large volumes of transactional data across customers, orders, products, payments, reviews, and logistics operations. However, turning this data into meaningful business insights is essential for understanding performance, identifying operational weaknesses, and improving customer experience.

The objective of this project was to answer key business questions such as:

- Which products generate the most sales?
- How are sales performing over time?
- Which sellers contribute most to business performance?
- How are delivery delays associated with customer satisfaction?
- What patterns can be identified in repeat purchasing behaviour?
- Where can the business improve its performance?

  # Dataset
  This project uses the Brazilian E-Commerce Public Dataset by Olist.
  The dataset contains approximately 100,000 orders from a Brazilian e-commerce marketplace between 2016 and 2018.
  
  **Dataset Source:**
   https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

  
### Main Tables

| Table | Description |
|---|---|
| `olist_customers_dataset` | Customer information and geographic data. |
| `olist_orders_dataset` | Order lifecycle, status, and delivery timestamps. |
| `olist_order_items_dataset` | Products purchased within each order, including prices and freight costs. |
| `olist_order_payments_dataset` | Payment methods, transaction values, and installments. |
| `olist_products_dataset` | Product attributes and category information. |
| `olist_sellers_dataset` | Seller information and geographic locations. |
| `olist_order_reviews_dataset` | Customer reviews and satisfaction scores. |
| `product_category_name_translation` | Translation of product categories from Portuguese to English. |

## Tools & Technologies

| Area | Tool / Technique | Used For |
|---|---|---|
| **BI Platform** | Power BI Desktop | Interactive dashboards, report pages, slicers and navigation. |
| **Data Preparation** | Power Query | Importing CSV files, data cleaning, data type handling and transformation. |
| **Data Modelling** | Data Model, Table Relationships, Custom Date Table | Connecting orders, customers, products, sellers, payments and reviews, and enabling monthly trend analysis. |
| **Calculations** | DAX | Creating KPIs, sales measures, on-time delivery rate, repeat customer rate and cohort retention. |
| **Analysis Methods** | Cohort Analysis, Delivery Delay Analysis, Seller Segmentation | Investigating customer retention, delivery performance and seller performance. |
| **Visual Design** | Custom Dashboard Theme, KPI Cards, Data Visualizations | Maintaining a consistent design across four dashboard pages. |
| **Version Control** | GitHub | Project organization, documentation and portfolio publishing. |

## Data Model

The model follows a star-style design: one fact-like table at the center (orders) with dimension tables around it. All relationships are one-to-many, single-direction and active.

![Data model](images/datamodel.PNG)

### Relationships

| From (one side) | To (many side) | Key |
|---|---|---|
| Customers | Orders | `customer_id` |
| Orders | Order Items | `order_id` |
| Orders | Payments | `order_id` |
| Orders | Reviews | `order_id` |
| Products | Order Items | `product_id` |
| Sellers | Order Items | `seller_id` |
| Category Translation | Products | `product_category_name` |
| Date | Orders | `Date` to `Purchase Date` |

### Design decisions

- **Single-direction filters** keep the model predictable and avoid ambiguous paths. Payments and Reviews are deliberately not connected to each other.
- **IDs and postal codes are stored as text** to keep leading zeros and avoid rounding.
- **Custom Date table:** the purchase timestamp includes a time, so I created a date-only `Purchase Date` column and related it to the Date table. This enables correct monthly trends.
- **Real customers:** `customer_id` changes with every order, so customers are counted with `customer_unique_id`.
- **Reviews by category:** a product category does not filter reviews through single-direction relationships. I solved it with a measure that applies a cross-filter only inside the calculation, so the model stays clean.
- **Calculated columns** (for analysis): `Purchase Date`, `Days Late`, `Delay Bucket`, `Delivery Status`, `Customer Unique ID`, `First Order Date`, `Cohort`, `Months Since First`, `First Order Group`, `Seller Label`.


## Dashboard Overview

The Power BI report consists of four interactive pages, each focusing on a different aspect of e-commerce business performance.

### 1. Executive Overview
Provides a high-level view of business performance through key metrics, sales trends, product categories, geographical distribution and payment analysis.

![Executive Overview](dashboards/images/executive_overview.png)

### 2. Products & Sellers Performance
Analyses product category performance and seller contributions, comparing sales, order volumes, delivery reliability and customer satisfaction.

![Products & Sellers Performance](dashboards/images/products_sellers.png)

### 3. Customer Behaviour & Retention
Explores customer purchasing patterns, repeat purchase rates and monthly cohort retention to understand customer behaviour over time.

![Customer Behaviour & Retention](dashboards/images/customer_retention.png)

### 4. Delivery & Satisfaction
Evaluates delivery performance and customer satisfaction through delivery indicators, review scores and delay analysis.

![Delivery & Satisfaction](dashboards/images/delivery_satisfaction.png)

## Key Findings

The analysis of about 99K orders revealed five main insights.

### 1. Delivery delays sharply reduce customer satisfaction
- On-time orders average about 4.3 stars. A 1-3 day delay lowers the score to about 3.3, and 8+ days late to about 1.7.
- Late orders are only about 8% of deliveries, but they carry most of the negative reviews.

### 2. Customer retention is very low
- Approximately 96.88% of customers made only one purchase.
- Returning customers mostly come back in the first month, and the rate fades quickly afterwards.

### 3. First-order delivery is associated with repeat purchasing, but is not the main driver
- The repeat rate is about 4.2% after an on-time first delivery and about 3.1% after a delay of 8+ days.
- Even customers with a perfect first delivery rarely return, so retention needs its own strategy.

### 4. Sales are spread across many sellers
- The top 10 sellers contribute only about 13% of delivered product sales.
- Among them, review scores range from about 3.5 to 4.3 stars, so seller size does not guarantee quality.

### 5. Sales growth has stabilized, and freight weighs on revenue
- Sales grew rapidly through 2017 and have stayed near R$1M per month since early 2018.
- Freight represents about 17% of delivered product sales.

## Business Recommendations

| Priority | Recommendation | Based on | KPI to track |
|---|---|---|---|
| 1 | **Delivery delays are strongly associated with lower customer satisfaction**, starting with the slowest states and the sellers with the weakest on-time rate. | Reviews fall from about 4.3 stars (on time) to about 3.3 (1-3 days late) and about 1.7 (8+ days late). States with slower delivery get lower reviews. | On-time delivery rate, average review score, share of orders 4+ days late |
| 2 | **Build a retention programme for the first 30 days after delivery**: a follow-up offer, a reorder reminder and a review request. | About 96.88% of customers buy only once, and most returns happen in the first month. | Repeat customer rate, month-1 retention |
| 3 | **Treat retention and delivery as separate projects.** Fixing delivery protects reviews and reputation, but it will not solve low retention alone. | The repeat rate is about 4.2% after an on-time first delivery and about 3.1% after 8+ days late. Even a perfect first delivery rarely brings customers back. | Repeat rate by first-delivery group |
| 4 | **Use a seller scorecard** (sales, on-time rate, review score) to reward strong sellers and support or warn weak ones. | The top 10 sellers bring only about 13% of sales, and their reviews range from about 3.5 to 4.3 stars. | On-time rate and average review per seller |
| 5 | **Test free-shipping thresholds or regional freight pricing.** | Freight equals about 17% of delivered product sales. | Freight % of sales, average order value, conversion |
| 6 | **Reduce dependence on one region** by growing demand outside São Paulo. | São Paulo generates about 4 in 10 sales, and sales have stabilized near R$1M a month. | Share of sales outside São Paulo |

**Illustrative impact:** with about 96K customers, each extra percentage point of repeat rate is about 960 customers, or roughly R$150K of sales at the average spend of R$160 per customer. This is an estimate for scale, not a forecast.

## Limitations

- **Revenue is not profit.** The data has prices and freight but no product costs or operating expenses, so profitability cannot be measured.
- **Association, not causation.** Delivery delays go together with lower reviews and with fewer repeat purchases, but the data cannot prove that delay is the cause. Other factors may differ between these groups.
- **No marketing, website or competitor data.** The dataset shows how many customers do not return, but it cannot explain why. Price, competition and retention marketing are possible factors that cannot be tested here.
- **Partial periods.** 2016 and the months after August 2018 contain very few orders and are excluded from trend charts. Recent cohorts have had less time to return, so their retention looks lower than it will be.
- **Repeat customers** are people with more than one order, identified by `customer_unique_id`. The cohort analysis uses each customer's first delivered order, so the two figures can differ slightly.
- **Delay is measured against the estimated delivery date** shown to the customer, not against a fixed standard.
- **Category reviews are approximate.** An order with items from several categories counts its review in each of them. About 1.3% of sales belong to products without a category and are excluded from category charts.
- **Small groups are less reliable.** Small states, small sellers and the late-first-delivery groups contain few customers, so their rates can vary.
- **A single marketplace and period.** Findings describe Olist between September 2016 and August 2018 and may not hold for other markets or years.
- **No forecasting.** The report is descriptive and diagnostic. It does not predict future sales.
