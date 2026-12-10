# Task 1: EDA on Retail Sales Data

**Intern:** Maroju Aashritha | **Track:** Data Analytics (Level 1) | **Program:** Oasis Infobyte Internship Program (OIBSIP)

## Objective
Explore a retail sales dataset to find sales trends, top customers, products and regions, and give business recommendations.

## Dataset
Superstore Sales dataset from Kaggle: 9,800 rows and 18 columns covering orders, customers, products, regions and sales (`superstore_sales.csv`).

## Approach
1. Inspected the data: shape, data types, missing values and duplicates. Filled 11 missing postal codes (Burlington, Vermont) with 5401. No duplicate rows were found.
2. Converted the Order Date and Ship Date columns from text to dates.
3. Analysed monthly, quarterly and yearly sales trends.
4. Analysed customers by segment, region and top 10 customers.
5. Analysed sales by category, sub-category and top 10 products.
6. Built a region and category heatmap. The dataset has only one numeric measure (Sales), so I used a pivot-table heatmap instead of a correlation heatmap.
7. Added an extra analysis of average shipping days by ship mode.

## Key Findings
- Sales dipped slightly in 2016 (about 460,000) after 2015 (about 480,000), then grew to about 600,000 in 2017 and about 720,000 in 2018.
- Q4 (Oct-Dec) is the strongest quarter every year, and Q1 is the weakest.
- Consumer is the largest segment, and West and East are the top regions. South is the lowest.
- Technology is the top category, with Phones and Chairs as the best sub-categories.
- The best-selling product is the Canon imageCLASS 2200 Advanced Copier (about 61,000).
- Standard Class shipping takes about 5 days on average, compared to about 2 days for First Class.

## Recommendations
1. Prepare stock, staff and marketing before Q4, which brings the highest sales.
2. Focus on Technology products, which lead in every region.
3. Run targeted offers in the South region, which is the weakest in all categories.
4. Offer loyalty rewards to the Consumer segment and the top 10 customers.
5. Review pricing and stock for the lowest sellers: Fasteners, Labels and Envelopes.

## Tech Stack
Python, pandas, matplotlib, seaborn, Google Colab

## Screenshots

### Sales trends
![Monthly Sales](screenshots/monthly_sales.png)
![Quarterly Sales](screenshots/Quarterly_Sales.png)
![Yearly Sales](screenshots/yearly_sales.png)

### Customers and regions
![Sales by Customer Segment](screenshots/Sales_by_Customer_Segment.png)
![Sales by Region](screenshots/Sales_by_Region.png)
![Top 10 Customers](screenshots/top_customers.png)

### Products and categories
![Sales by Category](screenshots/sales_by_category.png)
![Sales by Sub-Category](screenshots/sales_by_sub-category.png)
![Top 10 Products](screenshots/top_products_by_sales.png)

### Heatmap and extra insight
![Sales by Region and Category](screenshots/total_sales_by_region_and_category.png)
![Average Shipping Days](screenshots/average_shipping_days.png)

## Files
- `retail_sales_eda.ipynb`: full analysis notebook
- `superstore_sales.csv`: dataset
