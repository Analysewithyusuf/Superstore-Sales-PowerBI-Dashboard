# E-Commerce & Superstore Sales Intelligence Dashboard

An interactive Power BI dashboard built on a **2015–2018 US Superstore sales dataset** (**9,800 rows**, **18 columns**) to track revenue growth, product category and sub-category performance, shipping mode distribution, and customer spending.

## Dashboard Preview

![E-Commerce & Superstore Sales Intelligence Dashboard](Dashboard.png)

## Key Metrics (KPIs)
* **Total Sales:** ~$2.26M
* **Total Orders:** 4,922
* **Total Customers:** 793
* **Avg Sales Per Customer:** ~$2.85K

## Data Preparation & Key Visuals
* **Power Query Transformations:** Formatted `Order_Date` and `Ship_Date` properly, fixed postal code formatting, added a custom `Shipping_Days` column, and extracted year fields (`Ship_Year` and `Order_Year`).
* **Interactive Slicers:** Filter by **Region**, **Category**, **Year** (`2015–2018`), and **Segment**.
* **Visual Breakdown:**
  * **Sub-Category Wise Sales:** Bar chart highlighting top-selling sub-categories (`Phones`, `Chairs`, `Storage`, `Tables`, `Binders`, etc.).
  * **Category Share / Orders by Category:** Donut chart comparing order share across `Office Supplies`, `Furniture`, and `Technology`.
  * **Sales by Ship Mode:** Bar chart comparing sales across `Standard Class`, `Second Class`, `First Class`, and `Same Day`.
  * **Yearly Sales Trend:** Line chart tracking annual sales progression across `2015–2018`.

1. What is this project about?

It is a Power BI dashboard analyzing 4 years (2015–2018) of US Superstore sales (~$2.26M across 4,922 orders and 793 customers) to help track top products, shipping efficiency, and yearly growth.

2. Which data cleaning steps did you perform?

In Power Query, I fixed Order_Date and Ship_Date formats, corrected postal code data types, and created a custom Shipping_Days column along with year fields.

3. Why did you keep both slicers and charts clean instead of adding too many visuals?

To avoid redundancy and clutter—for example, using Region as a slicer for filtering while using charts to show comparisons like top sub-categories, ship modes, and yearly trends.

## Repository Structure
```text
├── E-Commerce & Superstore Sales Intelligence Dashboard.pbix
├── superstore_final_dataset.csv
├── Dashboard.png
└── README.md
