# Vendor-Performance-Analysis
1. Project Overview

The Vendor Performance Analysis project evaluates vendor efficiency and contribution using purchase and sales data. The goal is to identify key vendors that contribute significantly to business revenue and detect vendors with low performance or low turnover.

By analyzing vendor-level metrics such as Total Purchase Dollars, Total Sales Dollars, Gross Profit, and Profit Margin, the project provides insights into how different vendors impact overall business profitability.

The analysis was performed using **Python data analysis tools such as pandas, numerical computing with NumPy, statistical analysis using SciPy, and visualization using Matplotlib and Seaborn. Results can also be visualized in interactive dashboards using Power BI.

2. Project Objectives

The main objectives of this project are:

Analyze vendor purchase and sales performance
Identify top vendors contributing the majority of purchases
Detect low-turnover vendors
Evaluate brand-level performance
Calculate profit margins across vendors
Compare top and low vendors using statistical confidence intervals
Generate insights for better vendor management decisions
3. Dataset Description

The dataset contains vendor-level transactional information used to evaluate business performance.

Key Columns
Column Name	Description
VendorName	Name of the vendor supplying products
Brand	Brand associated with the product
TotalPurchaseDollars	Total amount spent purchasing from the vendor
TotalSalesDollars	Total revenue generated from vendor products
GrossProfit	Profit generated from vendor products
ProfitMargin	Profit percentage for each vendor
PurchaseContribution%	Vendor's contribution to total purchases
4. Data Analysis Process

The analysis process included several key steps:

Data Cleaning
Removed missing values
Corrected column names
Ensured numeric data types
Feature Engineering

Calculated important business metrics such as:

Gross Profit
Profit Margin
Purchase Contribution
Vendor Segmentation

Vendors were categorized into:

Top Vendors
Low Vendors
Low Turnover Vendors
Statistical Analysis

Confidence interval analysis was applied to compare profit margins between vendor groups.

5. Key Analyses Performed
Vendor Performance

Evaluated vendors based on purchase and sales contributions.

Purchase Contribution Analysis

Identified vendors responsible for the highest percentage of total purchases.

Brand Performance Analysis

Analyzed brand-level purchase and sales performance.

Low Turnover Vendor Detection

Identified vendors with very low stock turnover ratios.

Confidence Interval Analysis

Compared the profit margins of top vendors vs low vendors to evaluate statistical differences.

<img width="1304" height="734" alt="Vendor Performance Analysis" src="https://github.com/user-attachments/assets/b910f5bd-a757-4eca-8c2c-fc278ad50b60" />


6. Key Insights

Some important insights from the analysis include:

A small number of vendors contribute the majority of purchases, indicating a strong vendor concentration.
Top vendors generate consistent profit margins, making them critical to business operations.
Some vendors show low turnover despite high purchase values, indicating possible inventory inefficiencies.
Low vendors have higher variability in profit margins, which may indicate unstable pricing or demand patterns.
7. Conclusion

The Vendor Performance Analysis provides valuable insights into vendor contributions and profitability.

By identifying top-performing vendors and detecting low-performing ones, businesses can:

Optimize vendor relationships
Improve procurement strategies
Reduce dependency risks
Increase overall profitability

The results of this analysis can be integrated into business intelligence dashboards using Power BI for real-time monitoring and decision-making.
