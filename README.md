# E-Commerce Sales and Customer Analytics (Excel)
 
An interactive Excel dashboard analysing 1,499 e-commerce orders across India (Jan 2024 – Mar 2026) to understand sales trends, product performance, regional revenue, customer segments, and order outcomes.
 
![Dashboard](images/dashboard.PNG)
 
---
 
## Business Questions
 
- How much revenue is generated, and what is the average order value?
- Which product categories and individual products drive the most sales?
- Which regions perform best and which lag behind?
- How do sales change month to month?
- What share of orders end up returned or cancelled?
- How are orders distributed across customer segments, payment methods, and acquisition channels?
 
## Dataset
 
| Item | Detail |
|------|--------|
| Rows | 1,499 orders (one row per order, no duplicate order IDs) |
| Columns | 26 |
| Period | 2 Jan 2024 – 4 Mar 2026 |
| Customers | 542 unique customers |
| Geography | 12 cities across 4 regions (North, South, East, West) |
| Categories | Electronics, Home & Kitchen, Sports, Fashion, Beauty, Books |
 
### Data Dictionary
 
| Column | Description |
|--------|-------------|
| Order_ID | Unique order identifier (e.g. ORD-00676) |
| Order_Date | Date the order was placed |
| Order_Month | Month number (1–12) extracted from the order date |
| Customer_ID | Unique customer identifier |
| Customer_Age | Customer age (18–70) |
| Gender | Female, Male, Non-Binary, Prefer Not To Say, Unknown |
| City / State / Region | Customer location (12 cities, grouped into 4 regions) |
| Customer_Segment | New, Regular, Loyal, or Premium Customer |
| Acquisition_Channel | How the customer was acquired (Referral, Direct, Social Media, Paid Ads, Organic Search, Email) |
| Product_ID / Product_Name | Product identifier (SKU) and name |
| Product_Category | One of six product categories |
| Brand | Product brand |
| Unit_Price | Price per unit (₹) |
| Quantity | Units ordered (1–4) |
| Discount_Percent | Discount applied to the order (0–30%) |
| Shipping_Cost | Shipping charge (₹0–150) |
| Payment_Method | UPI, Credit Card, Debit Card, Net Banking, Wallet, Cash On Delivery |
| Order_Status | Delivered, Shipped, Processing, Cancelled, Returned |
| Return_Flag | Yes / No – whether the order was returned |
| Customer_Rating | Rating given (1–5); `-1` means no rating was recorded |
| Marketing_Campaign | Campaign linked to the order (e.g. Festive Offer, Summer Sale, No Campaign) |
| Gross_Sales | Unit price × quantity |
| Net_Sales | Sales after discount, plus shipping – the main sales measure used in the analysis |
 
## Data Cleaning and Preparation
 
Checks carried out on the dataset:
 
- Confirmed there are no duplicate orders and no blank cells
- Confirmed Order_ID values are unique and Customer_ID values map to 542 customers
- Extracted `Order_Month` from `Order_Date` for monthly trend analysis
- Calculated `Gross_Sales` and `Net_Sales` columns for sales measurement
- Trimmed stray spaces in text fields (e.g. `" Referral "` in Acquisition_Channel)
- Reviewed placeholder values: `-1` in Customer_Rating (no rating), `Unknown` in Gender, and `Not Specified` in Marketing_Campaign
 
## Analysis Process
 
1. **Prepared the data** in the `Dataset` sheet (see above).
2. **Built five PivotTables** on the `Charts & KPI` sheet: monthly sales, sales by category, sales by region, order status, and top 10 products.
3. **Created KPIs** using formulas such as `SUM`, `COUNTA`, `COUNTIF`, and a calculated average order value.
4. **Built charts** from the PivotTables: a line chart (monthly sales), bar charts (category, region, top 10 products), and a doughnut chart (order status).
5. **Assembled an interactive dashboard** with slicers for **Region**, **Product Category**, and **Order Status**.
 
## KPIs
 
| KPI | Value |
|-----|-------|
| Total net sales | ₹87,33,806 (about ₹8.73 million) |
| Total orders | 1,499 |
| Average order value | ₹5,826 |
| Return rate | 20.0% |
| Unique customers | 542 |
 
## Key Insights
 
- **Electronics dominates revenue.** It brings in about ₹41.3 lakh, roughly 47% of total net sales. Home & Kitchen is second (~₹17.4 lakh), and Books is the smallest category (~₹3.1 lakh).
- **The South leads regionally** with about ₹29.7 lakh (34% of sales), followed by North and West. The East is the weakest at about ₹13.5 lakh (15%).
- **A few products carry the business.** The top 10 products account for about 67% of net sales. Bluetooth Speaker (~₹9.3 lakh), Smart Watch (~₹8.8 lakh), and Wireless Earbuds (~₹8.8 lakh) lead the list.
- **Sales are uneven across the year.** November is the strongest month (~₹9.1 lakh) and October the weakest (~₹6.0 lakh), a swing of about 50%.
- **One in five orders is returned** (20.0%), and cancelled orders are almost as common as delivered ones, which points to a clear opportunity to improve fulfilment and reduce returns.
- **Premium customers contribute the most revenue** (about ₹24.3 lakh), though all four segments are of similar size.
 
> Note: the monthly trend groups sales by month number across 2024, 2025, and the first few days of 2026, so it shows overall seasonality rather than a single-year trend.
 
![Dashboard](images/dashboard.PNG)

### Charts

![Monthly Sales](images/monthly_sales.PNG)

![Sales by Category](images/sales_category.PNG)

![Sales by Region](images/sales_region.PNG)

![Top 10 Products](images/top_products.PNG)

![Order Status](images/order_status.PNG)
 
## Tools Used
 
Microsoft Excel: PivotTables, PivotCharts, Slicers, KPI formulas (`SUM`, `COUNTA`, `COUNTIF`), data cleaning, and dashboard design.
 
## Repository Contents
 
| File | Description |
|------|-------------|
| `Ecommerce_sales_customer_analysis.xlsx` | Workbook with three sheets: `Dataset` (raw + calculated columns), `Dashboard` (interactive dashboard), `Charts & KPI` (PivotTables, KPIs, charts) |
| `images/` | Dashboard and chart screenshots used in this README |
 
## How to Use
 
1. Download `Ecommerce_sales_customer_analysis.xlsx`.
2. Open it in Microsoft Excel (slicers and PivotTables work best in desktop Excel).
3. Go to the **Dashboard** sheet and click the slicers to filter by region, category, or order status.
 
## Author
 
**Gowri M Ranjit** – M.Sc. Applied Statistics and Data Analytics
GitHub: [gowriranjit03-glitch](https://github.com/gowriranjit03-glitch)
 
