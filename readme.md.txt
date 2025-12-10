🍽️ FoodHub — Exploratory Data Analysis (EDA)

A data analysis project performed for a food aggregator company to understand customer order patterns, restaurant demand, and operational insights using Python, Pandas, NumPy, and Matplotlib/Seaborn.

📌 Project Overview

This project analyzes historical food delivery data to help the company improve customer experience and restaurant performance.

Key questions addressed include:

Which restaurants have the highest demand?

Which cuisines are most popular?

What factors influence delivery time?

How do weekdays vs weekends impact orders?

Does cost of order influence ratings?

🗂️ Dataset Description

Columns include:

Column	Description
order_id	Unique order ID
customer_id	Customer identifier
restaurant_name	Name of the restaurant
cuisine_type	Cuisine category
cost_of_the_order	Total bill amount
day_of_the_week	Weekday / Weekend
rating	Customer rating (out of 5)
food_preparation_time	Time taken to prepare
delivery_time	Time taken to deliver
🛠️ Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Jupyter Notebook

📁 Project Structure
FoodHub-EDA/
│── data/
│    └── foodhub_data.csv
│── notebooks/
│    └── EDA_FoodHub.html
│── images/
│    └── charts/           (optional)
│── README.md
│── requirements.txt
│── .gitignore

📊 Key Insights

Restaurant demand varies by cuisine and weekday/weekend patterns

Higher order cost doesn’t guarantee higher ratings

Delivery times show peak-hour spikes

Food preparation time strongly affects overall delivery time