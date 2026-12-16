# Olist-ecommerce
An end-to-end business intelligence project analyzing the Brazilian e-commerce marketplace Olist, covering approximately 99K orders through an interactive 4-page Power BI dashboard.

The analysis explores sales performance, product and seller performance, customer retention, and delivery operations.

# Business problem
E-commerce businesses generate large volumes of transactional data across customers, orders, products, payments, reviews, and logistics operations. However, turning this data into meaningful business insights is essential for understanding performance, identifying operational weaknesses, and improving customer experience.

The objective of this project was to answer key business questions such as:

- Which products generate the most sales?
- How are sales performing over time?
- Which sellers contribute most to business performance?
- Are delivery delays affecting customer satisfaction?
- Why are customers not making repeat purchases?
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
| **Visual Design** | Custom Dashboard Theme, KPI Cards, Data Visualizations | Maintaining a consistent design across five dashboard pages. |
| **Version Control** | GitHub | Project organization, documentation and portfolio publishing. |

## Data Model

The model follows a star-style design: one fact-like table at the center (orders) with dimension tables around it. All relationships are one-to-many, single-direction and active.

![Data model]()
