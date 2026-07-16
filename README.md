# E-Commerce Customer Segmentation

## Project Overview

This project focuses on customer segmentation for a UK-based online retail company. The goal is to transform transaction-level retail data into customer-level behavioral features and use clustering techniques to identify meaningful customer groups.

The project includes data understanding, data cleaning, exploratory data analysis, feature engineering, customer segmentation with K-Means, and business insight generation.

## Business Problem

The company wants to better understand its customer base and group customers according to their purchasing behavior. By identifying different customer segments, the business can create more targeted marketing, retention, growth, and risk-management strategies.

The main business questions are:

- Which customers are high-value and should be prioritized for retention?
- Which customers are inactive or low-value?
- Which customers have growth potential?
- Which customers show high return behavior and may affect profitability?


## Dataset

The dataset used in this project is the Online Retail II dataset, which contains transaction records from a UK-based online retail company.

The raw dataset includes invoice-level transaction data such as invoice number, product code, description, quantity, invoice date, unit price, customer ID, and country.

The original data is transaction-line level, while the final segmentation is performed at the customer level.



## Project Workflow

The project follows these main steps:

1. Data Understanding  
   Initial inspection of the dataset, missing values, duplicate records, transaction types, cancellations, returns, and data quality issues.

2. Data Cleaning  
   Removal of duplicate records, invalid prices, records without customer IDs, and non-customer transaction adjustments. Sales and return transactions were identified and kept in a clean transaction-level dataset.

3. Exploratory Data Analysis  
   Analysis of sales, returns, customer spending, order frequency, recency, revenue concentration, and return behavior.

4. Feature Engineering  
   Transaction-level data was transformed into customer-level features such as recency, frequency, monetary value, product diversity, order size, return amount, return rate, and customer lifetime.

5. Customer Segmentation  
   K-Means clustering was applied after feature selection, log transformation, and feature scaling. The number of clusters was selected using the elbow method, silhouette score, and business interpretability.

6. Business Insights  
   Final customer segments were interpreted and translated into actionable business recommendations.





## Customer Segments

The K-Means model identified four customer segments:

### 1. Loyal High-Value Customers

These customers are recent, frequent, high-spending, long-term customers with high product diversity.

Key characteristics:

- Low recency
- High frequency
- High monetary value
- High number of unique products
- Long customer lifetime
- Low return rate

This is the most valuable customer segment and should be prioritized for retention.

---

### 2. Regular Mid-Value Customers

This is the largest customer segment. These customers show moderate purchasing activity, moderate spending, and moderate product diversity.

Key characteristics:

- Moderate recency
- Moderate frequency
- Moderate monetary value
- Moderate product diversity
- Low return behavior

This segment has strong growth potential and can be targeted with cross-sell, upsell, and loyalty activation campaigns.

---

### 3. Inactive Low-Value Customers

These customers have low engagement, low spending, and have not purchased recently.

Key characteristics:

- High recency
- Low frequency
- Low monetary value
- Short customer lifetime
- Low product diversity

This segment should be targeted with low-cost reactivation campaigns, but expensive marketing efforts should be avoided if they remain unresponsive.

---

### 4. Return-Heavy Customers

This is a small but important segment with high return behavior.

Key characteristics:

- High return amount
- High return rate
- Moderate-low monetary value
- Low product diversity
- Moderate recency

This segment may negatively affect profitability and should be analyzed further to understand return reasons.





## Business Recommendations

### Loyal High-Value Customers

Recommended actions:

- Prioritize retention campaigns
- Offer loyalty program benefits
- Provide VIP offers and early access campaigns
- Use personalized product recommendations
- Monitor churn risk despite current high engagement

### Regular Mid-Value Customers

Recommended actions:

- Use cross-sell and upsell campaigns
- Offer basket-size incentives
- Recommend related products
- Encourage loyalty program participation
- Try to move these customers toward the high-value segment

### Inactive Low-Value Customers

Recommended actions:

- Use low-cost reactivation campaigns
- Send win-back emails
- Offer small discounts or free shipping
- Avoid expensive marketing campaigns for customers who remain inactive
- Separate potentially recoverable customers from permanently inactive customers

### Return-Heavy Customers

Recommended actions:

- Analyze return reasons
- Investigate product quality, sizing, and description issues
- Improve product information and expectation management
- Monitor possible return policy abuse
- Manage return-related costs carefully




## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- K-Means Clustering
- PCA
- Jupyter Notebook




## Project Structure

ecommerce-customer-segmentation/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_modeling_segmentation.ipynb
│   └── 06_business_insights.ipynb
├── reports/
├── README.md
├── requirements.txt
└── .gitignore







## Key Takeaways

- Transaction-level retail data was transformed into customer-level behavioral features.
- Customer segmentation was performed using K-Means clustering.
- Highly skewed variables were handled with log transformation.
- Features were scaled before clustering because K-Means is distance-based.
- Four interpretable customer segments were identified:
  - Loyal High-Value Customers
  - Regular Mid-Value Customers
  - Inactive Low-Value Customers
  - Return-Heavy Customers
- The largest segment was Regular Mid-Value Customers, representing 42.61% of customers.
- Loyal High-Value Customers represented 26.39% of customers and should be prioritized for retention.
- Inactive Low-Value Customers represented 29.17% of customers and should be targeted with low-cost reactivation strategies.
- Return-Heavy Customers represented only 1.83% of customers but may create profitability risk due to high return behavior.




## Limitations

- Customers without CustomerID were excluded from customer-level segmentation because they could not be linked to individual customers.
- Some sales-like transactions without CustomerID may represent valid revenue, but they could not be used for customer segmentation.
- The segmentation is based on historical transaction behavior and does not directly predict future customer actions.
- K-Means requires the number of clusters to be selected manually, so business interpretability was used together with elbow and silhouette analysis.
- PCA visualization is only a two-dimensional representation of a higher-dimensional clustering result, so some overlap between clusters is expected.





## Next Steps

Potential improvements for this project include:

- Testing alternative clustering algorithms such as DBSCAN, Gaussian Mixture Models, or hierarchical clustering.
- Comparing different feature sets to evaluate segment stability.
- Adding cohort analysis to understand customer retention over time.
- Building a dashboard to monitor segment size, revenue contribution, and return behavior.
- Creating targeted campaign simulations for each customer segment.




## Conclusion

This project demonstrates how raw retail transaction data can be transformed into meaningful customer segments. The final segmentation provides a practical framework for understanding customer behavior and supporting targeted marketing, retention, growth, and profitability strategies.



