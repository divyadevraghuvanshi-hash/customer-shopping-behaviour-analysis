# Customer Shopping Behaviour Analysis

An end-to-end data analytics project that examines retail customer purchasing patterns to support better customer engagement, product strategy, and marketing decisions. The workflow combines Python for data preparation, SQL for business analysis, and Power BI for interactive reporting.

## Business problem

A retail company wants to understand how customer demographics, product preferences, discounts, reviews, seasonality, payment methods, shipping options, and prior purchase behavior relate to sales and loyalty.

**Business question:** How can customer shopping data be used to identify trends, improve engagement, and optimize marketing and product strategies?

## Project workflow

```text
Raw customer data (CSV)
        |
        v
Python data cleaning and feature engineering
        |
        v
Cleaned analysis dataset (CSV)
        |
        +--> SQL views and business queries
        |
        +--> Power BI dashboard and stakeholder insights
```

## Dataset

The analysis covers **3,900 customer purchase records** with no duplicate rows. The cleaned dataset contains **19 columns** and no missing values.

Key fields include:

- Customer profile: customer ID, age, gender, location
- Transaction and product: item purchased, category, purchase amount, size, color, season
- Customer experience: review rating, shipping type, payment method
- Loyalty and promotion: subscription status, previous purchases, discount applied, purchase frequency

The raw source contains 18 fields. During preparation, the project adds `age_group` and `purchase_frequency_days`, and removes the redundant `promo_code_used` field after confirming it exactly matches `discount_applied`.

## Data preparation (Python)

The Jupyter notebook performs the following steps:

1. Loads and profiles the raw CSV.
2. Checks data types, descriptive statistics, and missing values.
3. Imputes the 37 missing `Review Rating` values using the median rating within each product category.
4. Standardizes column names to lowercase snake_case and renames `purchase_amount_(usd)` to `purchase_amount`.
5. Creates quartile-based age segments: Young adult, Adult, Middle-Aged, and Senior.
6. Maps purchase-frequency labels to days (for example, Weekly = 7 and Monthly = 30).
7. Validates that `discount_applied` and `promo_code_used` are identical, then removes the duplicate field.
8. Exports the cleaned dataset as `Customer_Behaviour_file_updated.csv`.

## SQL analysis

The SQL script defines reusable views and answers 10 business questions, including:

- Revenue and average spend by gender
- Discount users who spend at or above the overall average purchase amount
- Products with the highest average review ratings
- Average purchase amount by Standard vs. Express shipping
- Subscriber vs. non-subscriber customer counts, average spend, and total revenue
- Products with the highest discount-usage rate
- New, Returning, and Loyal customer segments based on prior purchases
- Top three purchased products within each category
- Subscription mix among repeat buyers
- Revenue contribution by age group

## Selected findings

| Metric | Result |
|---|---:|
| Total revenue | $233,081 |
| Average purchase amount | $59.76 |
| Female customer average spend | $60.25 |
| Male customer average spend | $59.54 |
| Express shipping average spend | $60.48 |
| Standard shipping average spend | $58.46 |
| Customers using a discount and spending at least the average | 839 |
| Loyal customers (more than 10 previous purchases) | 3,116 (79.9%) |

Additional observations:

- Revenue is weighted toward male customers ($157,890) because they represent a larger share of the records; average transaction values are very similar across genders.
- Subscribers do not spend more per transaction in this dataset: subscribers average $59.49 versus $59.87 for non-subscribers. This suggests that subscription value should be assessed with additional measures such as purchase frequency, retention, or lifetime value.
- Young adults have the highest average purchase amount ($60.45), though age-group spending is close overall.
- Gloves, Sandals, Boots, Hat, and Skirt are the five highest-rated products by average review rating.
- Most repeat buyers are non-subscribers, reflecting the larger non-subscriber customer base. The retention opportunity is to target high-frequency non-subscribers with a clearly differentiated subscription proposition.

## Dashboard

The Power BI dashboard is included as a `.pbix` file and is intended to provide stakeholders with interactive views of customer behavior, customer segments, spending patterns, and product performance.

Open `Customer Shopping Behavior Analysis dashboard.pbix` in Power BI Desktop, then refresh the dataset connection if required.

## Repository structure

```text
Customer shopping behaviour analysis/
|-- Business Problem  Document.pdf
|-- customer_shopping_behavior.csv
|-- Customer_Shopping_Behaviour_Analysis.ipynb
|-- Customer_Behaviour_file_updated.csv
|-- Customer-Behavior_SQL-Analysis.sql
|-- Customer Shopping Behavior Analysis dashboard.pbix
`-- README.md
```

## Tools used

- **Python:** pandas, Jupyter Notebook
- **SQL:** MySQL-compatible queries, CTEs, window functions, and views
- **Power BI:** interactive dashboarding and business reporting
- **Data source format:** CSV

## How to run the project

### 1. Prepare the data

Open and run `Customer_Shopping_Behaviour_Analysis.ipynb` from the project folder. This produces the cleaned file, `Customer_Behaviour_file_updated.csv`.

### 2. Run the SQL analysis

1. Create a database named `customer_behavior`.
2. Import the cleaned CSV into a table named `customers`.
3. Run `Customer-Behavior_SQL-Analysis.sql`.

The script contains `CREATE VIEW` statements that are currently commented out. Uncomment and run those definitions once before running the corresponding `SELECT` statements.

### 3. Explore the dashboard

Open `Customer Shopping Behavior Analysis dashboard.pbix` in Power BI Desktop and connect or refresh it against the cleaned CSV as needed.

## Recommendations

- Prioritize retention programs for the large loyal-customer segment and monitor whether rewards increase repeat purchase behavior.
- Test subscription benefits that provide clear incremental value, since current subscriber spend does not exceed non-subscriber spend.
- Use product-review leaders in merchandising and promotional campaigns, while validating product profitability and sales volume before prioritizing them.
- Evaluate the higher-spend Express-shipping cohort for targeted delivery upgrades or bundled offers.
- Add customer acquisition date, sales channel, transaction date, and product margin in future data collection to enable cohort, channel, and profitability analysis.

## Author

Created as a data analyst portfolio project focused on customer behavior, customer segmentation, and retail decision support.
