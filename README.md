# OIBSIP Data Analytics

Oasis Infobyte Data Analytics Internship - Level 1 Projects by Athnasius Adoyi Akor.

## Tasks

### Task 1: EDA on Retail Sales
Exploratory data analysis of e-commerce retail sales data to identify patterns in revenue, product performance, customer behaviour, and category performance.
[Watch Task 1 Demo on YouTube](https://youtu.be/OjRC0yghnas)

**Key insights:**
- Electronics dominates revenue with 69.6% of delivered revenue, and all top 10 products by revenue are Electronics
- ASUS Zenbook 14 OLED 16GB is a star product: 1st by quantity (187 units) and 2nd by revenue (2.45 billion UZS)
- Volume leaders are not always revenue leaders: Uniqlo T-Shirt sold 118 units but generated only 24.7 million UZS
- Discounts show almost no association with quantity purchased (correlation = 0.01), so there is no evidence in this data that bigger discounts make customers buy more units
- Customer age shows near-zero correlation with spending, and category revenue mix is similar across age groups. Customers aged 25-44 generate most orders


### Task 2: Customer Segmentation Analysis
Customer segmentation using RFM analysis and K-Means clustering to group customers by recency, frequency, and monetary value.
[Watch Task 2 Demo on YouTube](https://youtu.be/-zEY18shZ_Q)

**Key insights and recommendations:**
- **Champions (539 customers, 47.1% of revenue):** Protect and reward with early access to new products, loyalty benefits, and personalised offers. Do not train them to wait for heavy discounts
- **Recent / Promising (433 customers, 11.7% of revenue):** Convert to repeat buyers with follow-up after purchase, recommendations based on first orders, and incentives for the second and third purchase
- **At-Risk High-Value (1,002 customers, 37.5% of revenue):** Win back urgently. They previously spent heavily but have not purchased for a median of 252 days. Use targeted reactivation campaigns and investigate reasons for churn
- **Dormant Low-Value (820 customers, 3.8% of revenue):** Use low-cost automated reactivation only and avoid expensive discounts because expected return is low

### Task 3: Cleaning Messy Data
Cleaning of the Dirty Cafe Sales dataset by recovering missing values, removing invalid entries, correcting data types, and producing a clean dataset ready for analysis.
[Watch Task 3 Demo on YouTube](https://youtu.be/KeYy5AzDgWQ)

**Key insights:**
- Numeric values were largely recoverable because each item has a fixed price and Total = Quantity x Price held with zero mismatches in 8,544 valid rows
- Using these relationships, missing Quantity fell from 479 to 23, Price from 533 to 6, and Total from 502 to 23. A further 489 missing Items were recovered from unique prices
- Only 26 rows (0.26%) were dropped because their transaction amounts could not be recovered without guessing
- Payment Method (31.78% invalid) and Location (39.61% invalid) were labelled Unknown rather than deleted or mode-imputed, since both would have distorted balanced categories
- The 268 IQR outliers in Total Spent were all legitimate transactions of 25.0 currency units (5 Salads at 5.0 each) and were retained
- Final cleaned dataset: 9,974 rows with correct data types. The only remaining missing values are 460 Transaction Dates, which cannot be honestly recovered or invented

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
