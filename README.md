# 🍕 Pizza Sales Analysis with SQL | Mini Project

![Pizza Sales Analysis](pizza_readme.png)

## 📋 Problem Statement
This SQL project involves analyzing a pizza sales dataset to gain insights about
sales patterns, order distributions, and revenue. The dataset contains details
about customer orders, pizzas, their categories, and prices.

## 📊 Dataset
- **Dataset:** Pizza Sales Dataset
- **Tables (4):**
    - `orders` - order_id, date, time
    - `order_details` - order_details_id, order_id, pizza_id, quantity
    - `pizzas` - pizza_id, pizza_type_id, size, price
    - `pizza_types` - pizza_type_id, name, category, ingredients

## 🛠️ Tools Used
- MySQL / MySQL Workbench
- SQL - JOIN, GROUP BY, Aggregate, Window Functions

## 🎯 Project Questions

### Basic (5)
1. Retrieve the total number of orders placed.
2. Calculate the total revenue generated from pizza sales.
3. Identify the highest-priced pizza.
4. Identify the most common pizza size ordered.
5. List the top 5 most ordered pizza types along with their quantities.

### Intermediate (5)
6. Join tables to find total quantity of each pizza category ordered.
7. Determine the distribution of orders by hour of the day.
8. Join tables to find the category-wise distribution of pizzas.
9. Group orders by date and calculate average number of pizzas ordered per day.
10. Determine the top 3 most ordered pizza types based on revenue.

### Advanced (3)
11. Calculate the percentage contribution of each pizza type to total revenue.
12. Analyze the cumulative revenue generated over time.
13. Determine the top 3 most ordered pizza types based on revenue for each pizza category.

## 🔍 Key Insights To Find
- Total Orders & Total Revenue
- Most Popular Pizza & Size & Category
- Peak Order Hours
- Revenue % by Pizza Type
- Cumulative Revenue Trend

## 📂 Files in Repo
- `README.md` - This file
- `pizza_sales_analysis.sql` - All 13 queries
- `pizza_readme.png` - Project image

## 👩‍💻 Author
**Nilam Wayal**
Globe Creaters | Data Analysis Batch
