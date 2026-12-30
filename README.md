# Gokul-Ecommerce-Sales-Dashboard
Interactive Power BI sales dashboard analyzing  e-commerce orders, profit trends, customer segments, and payment modes.
Gokul E-Commerce Sales Dashboard (2018)

An interactive Power BI sales dashboard analyzing e-commerce orders, profitability, customer spending, and payment preferences using Orders.csv and Details.csv (joined on Order ID).


BUSINESS QUESTIONS ANSWERED

1. What are the overall KPIs—Total Sales (Amount), Total Profit, Total Quantity sold, and Average Order Value (AOV)?

2. Which states generate the highest total sales revenue?

3. How is total quantity sold distributed across product categories (Clothing, Electronics, Furniture)?

4. Which months were the most profitable, and which months recorded losses?

5. Who are the top-spending customers by total amount?

6. Which payment modes are most preferred by customers based on quantity ordered?

7. Which sub-categories contribute the highest profit?


KEY INSIGHTS

- Overall Performance
  Generated 437.8K in total sales, 37.0K in total profit (~8.4% profit margin), and 5,615 units sold across 500 unique orders (True Average Order Value: ~875.54).

- Top States by Sales
  Maharashtra (102.5K) and Madhya Pradesh (87.5K) dominated revenue, followed by Uttar Pradesh (38.4K) and Delhi (23.0K).

- Category Mix (Quantity)
  Clothing drove 62.6% (3,516 units) of total volume, far ahead of Electronics (20.6%, 1,154 units) and Furniture (16.8%, 945 units).

- Monthly Profit Trend
  Strong profitability in Q1 (January: 9.7K, February: 8.5K, March: 7.8K) and a peak in November (10.3K). Four months recorded net losses: May (-3.7K), July (-2.1K), December (-1.6K), and September (-1.4K).

- Top Customers
  Harivansh (9.9K) led all buyers in total spend, followed closely by Madhav (9.4K), Madan Mohan (7.8K), and Shiva (6.3K).

- Payment Modes
  Cash on Delivery (COD) was the #1 payment method at 43.7% (2,456 units), followed by UPI (20.6%), Debit Card (13.2%), Credit Card (12.0%), and EMI (10.5%).

- Most Profitable Sub-Categories
  Printers (8.6K) and Bookcases (6.5K) delivered the highest profits, followed by Saree (4.1K), Accessories (3.4K), and Tables (3.1K).


BUSINESS RECOMMENDATIONS

- Audit Loss-Making Months
  Investigate discounting, returns, or high shipping/product costs in May, July, September, and December to prevent recurring losses.

- Boost High-Margin Sub-Categories
  Although Clothing drives volume (63%), Electronics and Furniture sub-categories like Printers and Bookcases drive the highest profit—focus cross-selling and ad spend there.

- Incentivize Prepaid Orders
  With 44% of orders on COD, offer small discounts or cashback for UPI/Card payments to reduce return-to-origin (RTO) risk and improve cash flow.

- Retain Top Markets & Customers
  Prioritize inventory and loyalty offers in Maharashtra and Madhya Pradesh, and create targeted rewards for top buyers like Harivansh and Madhav.


TOOLS & SKILLS USED

- Power BI Desktop (Dashboard Design, Slicers, Interactive Visuals)

- DAX & Data Modeling (Star-schema relationship on Order ID, KPI measures)

- Datasets: Orders.csv (500 rows) & Details.csv (1,500 rows)
