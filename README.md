# 📊 Wayfair E-Commerce Sales Analysis | Power BI Dashboard

## 📌 Project Overview

This project analyses the business performance of an e-commerce store using the **Wayfair E-Commerce dataset** and Microsoft Power BI.

The main objective is to turn raw order data into an interactive five-page dashboard that shows how the business performs and where to act. The dashboard covers revenue, profit, customers, products, discounts, returns and cancellations.

The report helps identify growth trends, profitable products, customer behaviour and lost revenue, and supports data-driven decision-making.

## 🎯 Project Objectives

- **Track performance:** Monitor revenue, profit, orders and customers over time.
- **Understand customers:** Find out who buys, where they live and which channels bring them.
- **Find profitable products:** Compare categories and products by sales and margin.
- **Find lost revenue:** Spot returns and cancellations and where they concentrate.
- Turn the findings into practical business recommendations.

## 📂 Dataset Description

**Dataset:** Wayfair E-Commerce dataset (collected from DataLabs)

| Dataset Information | Details                                  |
| ------------------- | ---------------------------------------- |
| Source Tables       | 4 (customers, orders, order_items, products) |
| Orders              | 9,207                                    |
| Time Period         | January 2024 – December 2025             |
| Tool Used           | Microsoft Power BI                       |

### Tables Used

1. **customers** – About 3,600 customers. Columns: `customer_id`, `signup_date`, `state`, `acquisition_channel`.
2. **orders** – 9,207 orders. Columns: `order_id`, `customer_id`, `order_date`, `status`, `payment_method`, `discount_code`, `shipping_fee`.
3. **order_items** – About 15,600 order lines. Columns: `order_id`, `product_id`, `quantity`, `unit_price`, `discount_amount`.
4. **products** – 90 products in 8 categories. Columns: `product_id`, `product_name`, `category`, `list_price`, `unit_cost`.
5. **Dates** – DAX date table used for time-based analysis.
6. **Customer Type** – Supporting table used to separate first-time and repeat customers.

## ⚙️ Methodology

### 1. Data Collection

- Collected the Wayfair e-commerce dataset from DataLabs.

### 2. Data Cleaning

- Removed 38 duplicate orders.
- Merged 24 category spellings into 8 clean categories.
- Removed 199 rows with missing values.
- Added a Dates table and a Customer Type table.

### 3. Data Modelling

- Built a **star schema** with a DAX Date table.
- Relationship flow: `Customers → Orders → Order_items ← Products`.
- Used one-to-many relationships with single-direction filters.

### 4. DAX Calculations

Created DAX measures for:

- Revenue, discount, cost and profit (Total Revenue, Gross Sales, Net Sales, Total Discount, Total Production Cost, Gross Profit, Profit Margin)
- Order and customer counts (All Orders, Completed Orders, Returned Orders, Canceled Orders, Customer Count, Total Customers)
- Return, cancel and repeat rates (Return Rate, Cancel Rate, Repeat Rate, Percentage of Not Completed Order)
- Customer and product measures (First-Time Customers, Repeat Customers, Average Order Value, Average Selling Price, Total Quantity Sold)
- Lost revenue (Revenue Lost)

### 5. Analysis

- Compared periods, categories, channels and states.
- Looked for patterns in returns and discounts.
- Turned the findings into recommendations.

### 6. Dashboard Development

- Built five report pages with KPI cards, trend lines, bar charts, treemaps, donut charts and a pie chart.
- Added year, category, month and state slicers.
- Added navigation buttons between pages.

## 📈 Dashboard Pages

The Power BI report contains five analytical pages.

| Page                             | Question it answers                          | Main visuals                                                                                           |
| -------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Business Overview                | How is the business performing overall?      | KPI cards, net sales by month, revenue by category, AOV trend, orders by payment method, profit margin |
| Sales Analysis                   | What is being sold, and where?               | Gross vs net sales, sales by state, top 10 products, net sales by category and payment method          |
| Customer & Marketing Analysis    | Who are our customers and what brings them?  | Customer KPIs, repeat rate, top states, discount-code results, AOV by state, new vs repeat customers   |
| Product & Profitability Analysis | Which products and categories make money?    | Gross profit by category, margin by product, profit by state and acquisition channel                   |
| Order Status & Returns Analysis  | How many orders are lost, and why?           | Orders by status, return rate by channel, not-completed orders by category, monthly trend, product table |

## 📊 Key Performance Indicators

The dashboard includes important business KPIs such as:

- Total Revenue
- Net Sales
- Gross Profit and Profit Margin
- Average Order Value (AOV)
- Total Customers and Repeat Rate
- Return Rate and Cancel Rate

### Key Project Figures

| KPI                                | Value                |
| ---------------------------------- | -------------------- |
| Total Revenue (all orders)         | $2.10M               |
| Net Sales (completed orders)       | $1.86M               |
| Gross Profit                       | $914K (49.2% margin) |
| Customer Repeat Rate               | 64.2%                |
| Revenue lost to returns/cancellations | About $194K (about 8% of ordered revenue) |

**Revenue bridge:** Total Revenue (all orders) → Gross Sales (completed) → Net Sales (after discounts) → Gross Profit (after cost)

*Note: These figures were recorded during the project analysis. Results may vary depending on report filters and calculation context.*

## 🔍 Key Business Insights

1. **Growth comes from volume:** Revenue rose about 21% from 2024 to 2025, but average order value grew only about 2%.

2. **November peak, smaller baskets:** November sales are about 1.5× a typical month, yet AOV falls from $222 in July to $180 in December.

3. **Furniture is big but risky:** It is the top category by sales ($319K), but has a lower margin (about 46%) and about 14.5% of its orders are not completed.

4. **Discounts bring smaller orders:** Orders placed with the HOLIDAY20 code average about $169, compared with about $230 for orders without a code.

5. **Revenue is concentrated:** California, New York, Texas and Florida deliver about 37% of net sales. About 8% of orders are returned or canceled.

6. **Loyal, high-value customers:** The repeat rate is 64%, and organic search and paid search bring the most valuable customers.

## ✅ Recommendations

- Cut Furniture returns and record return and cancellation reasons.
- Give discounts only on bigger orders (for example, 10% off above $250) instead of 20% off everything.
- Invest in organic channels and paid search, and review email and affiliate.
- Promote high-margin categories such as Storage, Decor and Bedding.
- Focus premium products on states with the highest AOV, such as Alabama and Arizona.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualisation.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Measures, Date table and calculated tables.
- **Data Modelling** – Star schema with one-to-many relationships.
- **Microsoft PowerPoint** – Presentation of findings and recommendations.

## 💡 Conclusion

This project shows how raw e-commerce order data can be turned into meaningful business insights using Power BI.

The business is growing (about 21% year over year), customers are loyal (64% repeat) and profit is healthy at a 49% margin. However, about 8% of ordered revenue ($194K) is lost to returns and cancellations. Furniture returns, large holiday discounts that shrink order size, and heavy reliance on four states are the main risks.

Overall, it is a profitable, growing business with a loyal customer base, and there are clear opportunities to protect margin and recover lost revenue.

---

## 👨‍💻 Author

**Aswanth P**

Aspiring Data Analyst

**Skills:** Power BI | Data Modelling | DAX | Data Visualization

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
