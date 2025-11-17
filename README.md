Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring 3,900 customer shopping transactions to understand spending patterns, customer segments, product performance, revenue drivers, and behavioral insights using Python, SQL, and Power BI.

📌 Project Overview

This project focuses on analyzing customer shopping behavior to help retail businesses make data-driven decisions.
It covers the full data workflow:
data cleaning → EDA → SQL analysis → dashboard → insights → business recommendations.

The dataset includes 18 features such as demographics, product details, purchase behavior, seasonality, subscription status, and review ratings.

🛠️ Tech Stack

Python: Pandas, NumPy, Matplotlib

SQL: PostgreSQL

Power BI: Interactive dashboard

Excel/CSV: Data source

EDA + Feature Engineering

🧹 Data Cleaning & Preparation (Python)

Handled 37 missing review ratings (median imputation per category)

Converted all column names to snake_case

Created new features:

age_group

purchase_frequency_days

Removed redundant promo_code_used column

Standardized data types for consistency

Verified numeric, categorical, and datetime fields

🔍 Exploratory Data Analysis

Performed EDA to understand:

Spending behavior

Customer segments

Seasonal purchase trends

Product category performance

Review score distribution

Repeat buyer behavior

Gender-based and age-based patterns

Visualizations created using Python.

🧠 SQL Business Analysis

Key SQL queries answered:

Revenue by gender

High spenders using discounts

Subscription vs non-subscription revenue

Average purchase amount by shipping type

Top-rated products

Repeat buyer counts

Discount-based product ranking

📊 Power BI Dashboard

Includes interactive visuals for:

Customer segmentation

Revenue breakdowns

Top products & ratings

Discount and subscription impact

Shipping preference analysis

Age group revenue comparison

💡 Key Insights

Young Adults generate the highest revenue among all age groups

Express shipping users spend more than standard shipping users

Non-subscribers contribute more total revenue

Top-rated products include Shirt, Jeans, Blouse, Scarf, Shorts

Products like Hats, Sneakers, Coats, Sweaters, Pants dominate sales with discounts

🧭 Business Recommendations

Improve subscription benefits

Launch loyalty program for repeat buyers

Fine-tune discount strategy

Boost visibility of high-rated products

Target marketing campaigns toward high-revenue age groups

🚀 How to Run

Clone this repository

Install necessary Python libraries

Open the EDA notebook

Run SQL queries in PostgreSQL

Open Power BI dashboard

Review final insights & presentation

📁 Files Included

✔ Python EDA Notebook

✔ SQL Analysis File

✔ Power BI Dashboard (.pbix)

✔ Project Presentation (.pptx)

✔ README with documentation
