🛍️ Customer Shopping Behavior Analysis
📌 Overview

This project analyzes customer shopping behavior to uncover insights into spending patterns, customer segmentation, product performance, and subscription behavior.
Using Python, SQL (PostgreSQL), and Power BI, the project demonstrates an end-to-end data analytics workflow — from raw data to actionable business recommendations.

The objective is to support data-driven decision-making by identifying key revenue drivers and customer trends.

📁 Dataset

Size: 3,900 rows × 18 columns

Type: Transactional customer data

Key Features:

Demographics: Age, Gender, Location

Purchase Details: Item Purchased, Category, Purchase Amount, Size, Color, Season

Customer Behavior: Discount Applied, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Subscription Status

🛠 Tools & Technologies

Python: Pandas, NumPy (Data loading, EDA, cleaning, feature engineering)

PostgreSQL: SQL querying and analytical insights

Power BI: Interactive dashboard and visualizations

Gamma: Business presentation (PPT)

Jupyter Notebook: Analysis environment

GitHub: Version control and documentation

📊 Project Steps
1️⃣ Data Loading & Exploration (Python)

Loaded the dataset using pandas

Explored structure and data types using df.info()

Reviewed summary statistics using df.describe()

2️⃣ Data Cleaning & Preparation

Identified 37 missing values in the review_rating column

Imputed missing values using the median review rating per category

Standardized column names to snake_case

Verified data consistency and removed redundant fields (promo_code_used)

Ensured dataset readiness for SQL and visualization tools

3️⃣ Feature Engineering

Created age_group by binning customer ages

Converted purchase frequency into purchase_frequency_days

Prepared clean, analysis-ready dataset for PostgreSQL

4️⃣ Database Integration

Connected Python to PostgreSQL

Loaded cleaned data into a relational database

Enabled scalable SQL-based analysis

5️⃣ SQL Analysis (PostgreSQL)

Key business questions addressed:

Revenue comparison by gender

Spending behavior with discount usage

Product performance based on review ratings

Customer segmentation (New, Returning, Loyal)

Discount impact on purchasing patterns

6️⃣ Power BI Dashboard

Built an interactive dashboard showing:

KPIs (Total Customers, Average Spend, Average Rating)

Revenue and sales by category

Customer distribution by age group and subscription status

Filters for gender, category, and shipping type

Designed for clarity and business usability

7️⃣ Reporting & Presentation

Created a structured PDF report summarizing findings

Designed a Gamma PPT to communicate insights and recommendations to stakeholders

📈 Key Results & Insights

Subscription customers generate higher average spend

Clothing and Accessories drive the highest revenue

Loyal customers contribute significantly to total sales

Discount usage increases purchase volume but requires margin control

Young Adult and Middle-aged customers are the highest revenue contributors

💡 Business Recommendations

Boost Subscriptions: Promote exclusive subscriber benefits to increase retention

Customer Loyalty Programs: Reward repeat customers to grow the loyal segment

Discount Strategy Optimization: Balance promotional offers with profitability

Product Positioning: Highlight top-rated and best-selling products

Targeted Marketing: Focus campaigns on high-value age groups and express-shipping users
