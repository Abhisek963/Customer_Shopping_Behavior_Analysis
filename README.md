# Customer_Shopping_Behavior_Analysis


## Overview
This end-to-end data analytics project explores customer purchasing patterns, revenue drivers, and product performance across 3,900 retail transactions. Using Python for data preparation, MySQL Server for business querying, and Power BI for interactive visualization, the analysis uncovers actionable insights to guide marketing, customer retention, and inventory decisions.

## Dataset
* **Total Records:** 3,900 customer transactions
* **Key Attributes:** Customer demographics (`customer_id`, `age`, `age_group`, `gender`, `location`), purchase details (`item_purchased`, `category`, `purchase_amount`, `season`, `size`, `color`), behavioral metrics (`review_rating`, `subscription_status`, `discount_applied`, `previous_purchases`, `frequency_of_purchases`), and fulfillment preferences (`shipping_type`, `payment_method`).

## Tools & Technologies
* **Python (Pandas):** Data loading, cleaning, preprocessing, feature engineering (e.g., `age_group`), and Exploratory Data Analysis (EDA).
* **MySQL Server & MySQL Workbench:** Relational database storage and structured SQL querying to answer core business questions.
* **Power BI Desktop:** Interactive dashboard design, custom DAX measures, KPI cards, and dynamic slicers.

## Project Steps
1. **Data Loading & Exploratory Data Analysis (EDA):** Loaded the raw dataset in Python to inspect data types, summary statistics, distributions, and initial trends across customer segments.
2. **Data Cleaning & Preprocessing:** Handled missing or inconsistent values, standardized column formatting, and created derived attributes (`age_group`) to prepare the dataset for relational querying and reporting.
3. **SQL Analysis in MySQL Server:** Imported the cleaned dataset into a MySQL database and executed analytical SQL queries—using aggregations, grouping, and ranking—to evaluate product ratings, revenue splits, and customer behavior.
4. **Interactive Power BI Dashboard:** Connected Power BI to the MySQL database, created custom DAX measures (`Total Customer`, `Total Revenue`, `Average Purchase Amount`, `Avg Review Rating`), and designed an interactive report with cross-filtering slicers.


## Dashboard
The interactive **Customer Shopping Behavior Dashboard** provides executive-level visibility into key metrics and segment breakdowns:
* **KPI Summary Cards:** Total Customers (`3,900`), Total Revenue (`$233K` / `$233,081`), Average Purchase Amount (`$59.76`), and Average Review Rating (`3.75`).
* **Visual Breakdowns:**
  * *Customers Distribution by Subscribers Status* (Donut Chart)
  * *Revenue by Gender* (Donut Chart)
  * *Revenue by Category* (Column Chart)
  * *Revenue by Age Group* (Bar Chart)
  * *Revenue by Item Purchased* (Top-performing items bar chart)
* **Interactive Slicers:** Filter dynamically by Subscription Status, Gender, Product Category, Shipping Type, and Payment Method, complete with a one-click **RESET** button.

<img width="1207" height="683" alt="Screenshot 2026-11-28 181617" src="https://github.com/user-attachments/assets/3836682f-3db8-4bec-b026-bb60962b16e0" />


## Results
* **Overall Revenue & Basket Size:** Across **3,900** customers, total revenue reached **$233,081** (`$233K`) with an average purchase amount of **$59.76** and an average product rating of **3.75 / 5.00**.
* **Gender Revenue Split:** Male customers generated **67.74%** of total revenue, compared to **32.26%** from female customers.
* **Subscription Adoption:** **27%** of customers are active subscribers, while **73%** are non-subscribers.
* **Top Categories & Products:** **Clothing** is the leading revenue-generating category, followed by **Accessories**, **Footwear**, and **Outerwear**. Top revenue-generating items include **Blouse**, **Shirt**, **Dress**, **Pants**, and **Jewelry**.
* **Age Group Performance:** **Young Adults** contribute the highest share of revenue, followed closely by **Middle-aged**, **Adult**, and **Senior** segments.

## Business Recommendations
* **Boost Subscription Conversion:** With 73% of customers currently non-subscribers, introduce targeted membership perks (such as exclusive discounts or free expedited shipping) at checkout to convert repeat buyers.
* **Prioritize Core Inventory:** Maintain strong stock levels and seasonal promotions around high-performing **Clothing** and **Accessories** items (such as blouses, shirts, and dresses).
* **Tailor Segment Marketing:** Design targeted campaigns aimed at high-revenue **Young Adult** and **Male** demographics while exploring growth opportunities to expand engagement among **Female** shoppers.
* **Improve Product Satisfaction:** Monitor items scoring below the **3.75** average review rating to address quality or sizing issues and improve overall customer retention.

## Skills Demonstrated
* Data Cleaning, Wrangling & Feature Engineering (Python)
* Exploratory Data Analysis (EDA)
* Relational Database Querying & Aggregation (MySQL)
* Data Modeling & DAX Measure Creation (Power BI)
* Interactive Dashboard Design & Data Storytelling


## Author
**Abhisek Singh**
```[cite: 2, 9]
