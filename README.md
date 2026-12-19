# Customer Shopping Behavior Analysis

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/SQL-MySQL-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-F2C811?logo=powerbi&logoColor=black)

An end-to-end data analytics project that turns 3,900 retail purchases into business insights: **Python** for cleaning and feature engineering, **MySQL** for analysis, **Power BI** for an interactive dashboard, and a slide deck with recommendations.

<img width="1002" height="520" alt="customer_behavior_dashboard" src="https://github.com/user-attachments/assets/83035fbd-de74-462a-b7f7-e7835e7854f6" />


## Business Problem

A retail company wants to understand its customers' shopping behavior to improve sales, satisfaction, and long-term loyalty. Management has noticed shifting purchase patterns across demographics and product categories, and wants to know which factors (discounts, reviews, seasons, payment preferences) drive purchases and repeat buying.

> **Core question:** *How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*


## Project Workflow

| Step | Tool | What was done |
|------|------|---------------|
| 1. Data preparation | Python (pandas) | Cleaned the raw data and engineered new features |
| 2. Data analysis | MySQL | Loaded the cleaned data into a database and answered 10 business questions |
| 3. Visualization | Power BI | Built an interactive dashboard with slicers and KPI cards |
| 4. Reporting | PowerPoint | Summarized findings and recommendations for stakeholders |

## Dataset

- **Rows:** 3,900 purchases
- **Columns:** 18 in the raw file
- **Coverage:** 25 products across 4 categories (Clothing, Footwear, Outerwear, Accessories), 50 locations
- **Key fields:** customer demographics (age, gender, location), purchase details (item, category, amount, size, color, season), review rating, subscription status, shipping type, discount usage, previous purchases, payment method, and purchase frequency

## 1. Data Preparation (Python)

- **Missing values:** 37 missing `Review Rating` values (0.94%) were filled with the **median rating of each product category**.
- **Column names:** converted to lowercase `snake_case` (for example, `Purchase Amount (USD)` became `purchase_amount`).
- **`age_group`:** new column created by splitting customers into four equal-sized quartiles: `young_adult`, `adult`, `middle_aged`, `senior`.
- **`purchase_frequency_days`:** new numeric column mapped from the text frequency (for example, Weekly = 7, Monthly = 30, Quarterly = 90).
- **Redundant column removed:** `promo_code_used` was dropped because it was identical to `discount_applied` in every row.
- **Database load:** the cleaned DataFrame was written to a MySQL table named `customer` using SQLAlchemy and PyMySQL.

## 2. Data Analysis (SQL)

Ten queries run against the `customer` table in the `customer_behavior` database:

| # | Business question |
|---|-------------------|
| 1 | Total revenue from male vs. female customers |
| 2 | Customers who used a discount but still spent more than the average purchase |
| 3 | Top 5 products by average review rating |
| 4 | Average purchase amount: Standard vs. Express shipping |
| 5 | Do subscribers spend more? (average spend and total revenue) |
| 6 | Top 5 products by percentage of purchases made with a discount |
| 7 | Customer segments (New, Returning, Loyal) by previous purchases |
| 8 | Top 3 most purchased products within each category |
| 9 | Are repeat buyers (more than 5 previous purchases) more likely to subscribe? |
| 10 | Revenue contribution of each age group |

SQL techniques used: aggregations, subqueries, `CASE` segmentation, CTEs, and window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`).

## 3. Dashboard (Power BI)

- **KPI cards:** Number of Customers, Average Purchase Amount, Average Review Rating
- **Charts:** Customers by Subscription Status, Revenue and Customers by Category, Revenue and Customers by Age Group
- **Slicers:** Subscription Status, Gender, Category, Shipping Type

All visuals respond to the slicers, so stakeholders can explore any customer segment.

## Key Findings

| Area | Insight |
|------|---------|
| **Baseline** | Average purchase of **$59.76** and average review rating of **3.75** |
| **Revenue by category** | **Clothing** is the main revenue driver, with a clear step-down across the other categories |
| **Revenue by age group** | Young adults lead (**$62,143**), followed by middle-aged ($59,197), adult ($55,978), and senior ($55,763). The gap between groups is small. |
| **Loyalty** | **3,116** Loyal customers, 701 Returning, and only 83 New: the base is dominated by repeat buyers |
| **Subscriptions** | Only **27%** of customers subscribe (1,053 vs. 2,847). Average spend is almost identical: **$59.49** for subscribers vs. **$59.87** for non-subscribers |
| **Discounts** | **839** customers used a discount and still spent above the average. Products most often bought on discount: Hat (50.00%), Sneakers (49.66%), Coat (49.07%), Sweater (48.17%), Pants (47.37%) |
| **Shipping** | Express shipping averages **$60.48** per purchase vs. **$58.46** for Standard |
| **Product signals** | Top-rated: Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |

## Business Recommendations

1. **Boost subscriptions:** add exclusive benefits so membership is worth more than it is today.
2. **Reward repeat buyers:** move more Returning customers into the Loyal segment.
3. **Review the discount policy:** protect margin while keeping conversion high on discount-dependent products.
4. **Feature product anchors:** use top-rated and best-selling products as campaign centerpieces.
5. **Target high-revenue groups:** prioritize the top age groups and customers who prefer Express shipping.

Use the Power BI dashboard to track these metrics over time.


## Repository Structure

```
.
├── README.md
├── customer_shopping_behavior.csv
├── customer_shopping_behavior.ipynb
├── customer_shopping_behavior.sql
├── customer_behavior_dashboard_lv.pbix
├── Customer-shopping-behavior.pptx
├── Business_Problem__Document.pdf
└── dashboard.png
```

## How to Run

**Requirements:** Python 3.9+, MySQL, Power BI Desktop

1. Clone the repository:
   ```bash
   git clone https://github.com/abdelouahab1/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install the Python libraries:
   ```bash
   pip install pandas numpy sqlalchemy pymysql jupyter
   ```
3. Create the database in MySQL:
   ```sql
   CREATE DATABASE customer_behavior;
   ```
4. Open `notebooks/customer_shopping_behavior.ipynb` and update the MySQL connection settings (username, password, host, port). Run all cells to clean the data and load it into the `customer` table.
5. Run the queries in `sql/customer_shopping_behavior.sql` in MySQL Workbench (or any MySQL client).
6. Open `dashboard/customer_behavior_dashboard_lv.pbix` in Power BI Desktop. If it asks for a data source, point it to your local `customer_behavior` database.

## Skills Demonstrated

Data cleaning and feature engineering (pandas) · Missing-value imputation · SQL analysis with CTEs, window functions, and subqueries · Customer segmentation · Dashboard design in Power BI · Data storytelling and business recommendations

## Author

**Abdelouahab Bendanoune**
GitHub: [@abdelouahab1](https://github.com/abdelouahab1)
