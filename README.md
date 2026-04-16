# 🍕 Pizza Sales Analysis using SQL

## 📌 Project Overview

This project focuses on analyzing pizza sales data using SQL to extract meaningful insights related to sales performance, customer preferences, and revenue trends. The goal is to use data-driven analysis to support better business decision-making.

---

## 🎯 Objectives

* Analyze total orders and revenue generated
* Identify top-selling and high-revenue pizzas
* Understand customer ordering patterns
* Evaluate category-wise and size-wise performance
* Perform advanced SQL analysis for deeper insights

---

## 🗂️ Dataset Description

The dataset contains information about pizza orders, including:

* Order details (date, time, order ID)
* Pizza details (name, category, size, price)
* Quantity of pizzas ordered

---

## 🧱 Database Structure

The project uses a relational database with the following tables:

### 1. Orders

* `order_id` (Primary Key)
* `order_date`
* `order_time`

### 2. Order_Details

* `order_details_id` (Primary Key)
* `order_id` (Foreign Key)
* `pizza_id` (Foreign Key)
* `quantity`

### 3. Pizzas

* `pizza_id` (Primary Key)
* `pizza_type_id` (Foreign Key)
* `size`
* `price`

### 4. Pizza_Types

* `pizza_type_id` (Primary Key)
* `name`
* `category`
* `ingredients`

### 🔗 Relationships

Orders → Order_Details → Pizzas → Pizza_Types

---

## 🛠️ Tools & Technologies

* SQL (MySQL)
* Canva (for presentation)

---

## 📊 SQL Analysis

### 🔹 Basic Queries

* Total number of orders
* Total revenue generated
* Highest-priced pizza
* Most common pizza size
* Top 5 most ordered pizzas

### 🔹 Intermediate Queries

* Total quantity by category
* Orders distribution by hour
* Category-wise pizza distribution
* Average pizzas ordered per day
* Top 3 pizzas by revenue

### 🔹 Advanced Queries

* Revenue contribution (%) by pizza
* Cumulative revenue over time
* Top 3 pizzas by revenue per category

---

## 📈 Key Insights

* Classic category contributes the highest sales
* A few pizzas generate the majority of revenue
* Peak orders occur during evening hours
* Large-sized pizzas are most preferred
* High-priced pizzas contribute significantly to revenue

---

## 💡 Business Recommendations

* Focus on top-selling pizzas for higher profit
* Improve marketing for low-performing items
* Optimize operations during peak hours
* Maintain stock based on popular sizes and categories

---

## ✅ Conclusion

This project demonstrates how SQL can be used to analyze real-world sales data and generate actionable insights. The findings help in understanding customer behavior and improving business strategies.

---

## 🚀 Future Scope

* Build interactive dashboards using Power BI
* Perform predictive analysis for sales forecasting
* Apply customer segmentation techniques

---

## 📎 Project Files

* SQL Queries
* Dataset
* PPT Presentation (Canva)

---

## 🙌 Acknowledgment

This project was created as part of a data analysis learning journey to strengthen SQL and analytical skills.

---
