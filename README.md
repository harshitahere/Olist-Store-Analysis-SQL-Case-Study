# Olist Store Data Analysis – SQL Case Study

## Project Overview

This project presents a comprehensive SQL-based data analysis of the Olist Brazilian E-Commerce dataset.

The objective is to extract actionable business insights by analyzing transactional, customer, seller, and delivery data stored across multiple relational tables. The project simulates real-world business problem solving and demonstrates strong proficiency in SQL, relational data modeling, and analytical thinking.

---

## Dataset Source

This analysis uses the Brazilian e-commerce dataset provided by **Olist** and publicly available on **Kaggle**.

The dataset contains transactional data from 2016 to 2018 and includes interconnected tables representing customers, orders, products, sellers, payments, reviews, and geolocation details.

---

## Database Structure

The dataset consists of the following relational tables:

* `orders`
* `order_items`
* `customers`
* `products`
* `sellers`
* `order_payments`
* `order_reviews`
* `geolocation`

Primary and foreign key relationships were used to establish connections between tables and enable multi-table analytical queries.

---

## Tools and Technologies

* SQL (MySQL / PostgreSQL)
* Joins (INNER, LEFT)
* Subqueries
* Common Table Expressions (CTEs)
* Window Functions
* Aggregations using `GROUP BY` and `HAVING`
* Date and time functions
* Conditional logic using `CASE` statements
* Ranking functions such as `RANK`, `DENSE_RANK`, and `ROW_NUMBER`

---

## Business Objectives

### Sales and Revenue Analysis

* Calculate total revenue generated
* Analyze monthly and yearly sales trends
* Identify top revenue-generating products and categories
* Evaluate revenue contribution by sellers

### Customer Analysis

* Analyze repeat versus new customers
* Calculate Customer Lifetime Value (CLV)
* Identify high-value customers
* Study geographic distribution of customers

### Seller Performance Analysis

* Identify top-performing sellers by revenue
* Evaluate seller cancellation rates
* Compare seller ratings

### Delivery Performance Analysis

* Measure average delivery time
* Calculate late delivery percentage
* Evaluate regional delivery efficiency
* Analyze the impact of delayed delivery on review scores

### Payment Analysis

* Identify most preferred payment methods
* Analyze installment usage trends
* Study revenue distribution by payment type

---

## Key Insights

* A small percentage of sellers contribute a significant portion of overall revenue.
* Late deliveries negatively affect customer review scores.
* Credit card payments account for the majority of transactions.
* Certain product categories consistently generate higher revenue.
* Repeat customers tend to have a higher average order value.

---

## Skills Demonstrated

* Writing complex multi-table SQL queries
* Performing data aggregation and segmentation
* Using window functions for ranking and trend analysis
* Solving business problems using structured data
* Generating data-driven insights
* Query optimization techniques
