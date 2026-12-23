# Customer Segmentation using Unsupervised Machine Learning

> **An end-to-end Machine Learning project that transforms retail transaction data into actionable business insights through customer segmentation.**

---

# Project Overview

In today's competitive retail industry, understanding customer behavior is essential for improving marketing performance, increasing customer retention, and maximizing revenue. However, many organizations continue to treat every customer identically despite significant differences in purchasing patterns.

This project leverages **Unsupervised Machine Learning (K-Means Clustering)** to identify distinct customer groups based on purchasing behavior. Rather than predicting a target variable, the objective is to discover hidden customer segments that enable businesses to make informed, data-driven decisions.

The project follows a complete machine learning workflow—from raw transactional data to business recommendations—placing greater emphasis on solving a real business problem than simply building a clustering model.

---

# Business Problem

The retail company collects thousands of customer transactions every month but lacks a clear understanding of customer purchasing behavior.

As a result, the business faces several challenges:

- Marketing campaigns are sent to every customer regardless of their buying habits.
- High-value customers are not identified or rewarded.
- Customer retention strategies are ineffective because at-risk customers remain unnoticed.
- Promotional discounts are offered to customers who may not need incentives.
- Inventory planning becomes difficult due to limited knowledge of purchasing patterns.

Without customer segmentation, the organization relies on assumptions rather than data, resulting in increased marketing costs, lower customer engagement, and missed revenue opportunities.

---

# Business Objectives

The primary objective of this project is to discover meaningful customer segments that support strategic business decision-making.

Specifically, the project aims to:

- Identify customers with similar purchasing behavior.
- Understand spending and purchasing patterns.
- Improve customer retention strategies.
- Personalize marketing campaigns.
- Increase marketing ROI.
- Support inventory planning.
- Improve customer lifetime value (CLV).
- Enable data-driven business decisions.

---

# Project Workflow

## 1. Data Understanding

The project begins with an exploratory analysis of the Online Retail dataset containing customer transaction records.

Each transaction includes information such as:

- Customer ID
- Invoice Number
- Product Purchased
- Quantity
- Unit Price
- Invoice Date
- Country

Since clustering operates on customer behavior rather than individual transactions, the dataset was transformed into customer-level information.

---

## 2. Data Cleaning

High-quality data is essential for reliable clustering.

The preprocessing stage included:

- Removing missing Customer IDs
- Removing duplicate records
- Excluding cancelled transactions
- Removing invalid quantities and prices
- Correcting data types
- Validating data consistency

This ensured that the dataset accurately represented customer purchasing behavior.

---

## 3. Feature Engineering

The original transactional data was aggregated into customer-level behavioral features.

Key engineered features include:

- **Total Spending**
- **Total Quantity Purchased**
- **Number of Orders**
- **Average Order Value**
- **Average Basket Size**
- **Unique Products Purchased**
- **Recency**
- **Purchase Frequency**

These features provide a comprehensive representation of each customer's shopping behavior and serve as the foundation for clustering.

---

## 4. Feature Scaling

Since clustering algorithms rely on distance calculations, all numerical features were standardized using **StandardScaler**.

Feature scaling prevents variables with larger numerical ranges from dominating the clustering process and ensures each feature contributes equally.

---

## 5. Customer Segmentation

Customer segmentation was performed using the **K-Means Clustering** algorithm.

The optimal number of clusters was determined through iterative experimentation and cluster evaluation rather than arbitrary selection.

The clustering quality was assessed using:

- Silhouette Score
- Cluster Separation
- Business Interpretability

The final model successfully grouped customers with similar purchasing behaviors into meaningful business segments.

---

# Customer Segments

## Cluster 1 — High-Value Bulk Buyers

### Characteristics

- Highest overall spending
- Largest purchase quantities
- Fewer shopping visits
- High-value transactions

### Business Recommendations

- VIP membership programs
- Exclusive wholesale pricing
- Dedicated customer support
- Early access to new products
- Long-term retention initiatives

---

## Cluster 2 — Medium-Value Customers

### Characteristics

- Moderate spending
- Consistent purchasing activity
- Stable customer behavior

### Business Recommendations

- Personalized product recommendations
- Cross-selling campaigns
- Bundle promotions
- Upselling strategies
- Membership incentives

---

## Cluster 3 — Loyal Frequent Customers

### Characteristics

- Frequent purchases
- Smaller basket sizes
- Consistent shopping behavior

### Business Recommendations

- Loyalty reward programs
- Cashback offers
- Personalized coupons
- Subscription-based benefits
- Frequency-based rewards

---

## Cluster 4 — Low-Value / Inactive Customers

### Characteristics

- Low spending
- Low purchase frequency
- Limited engagement

### Business Recommendations

- Re-engagement campaigns
- Seasonal promotional offers
- Reminder emails
- Discount coupons
- Win-back marketing strategies

---

# Business Insights

The clustering model generated valuable business intelligence by revealing hidden customer behavior patterns.

Key insights include:

- A small percentage of customers contribute a significant portion of total revenue.
- Frequent customers are not always the highest spenders.
- Bulk buyers require different retention strategies than regular shoppers.
- Low-value customers should receive targeted reactivation campaigns instead of expensive marketing efforts.
- Different customer segments require different promotional strategies to maximize marketing effectiveness.

These insights enable the business to move from generic marketing toward personalized customer engagement.

---

# Business Value

Implementing this customer segmentation solution can provide measurable business benefits, including:

- Improved customer retention
- Higher customer lifetime value (CLV)
- Increased marketing efficiency
- Better allocation of marketing budgets
- More personalized customer experiences
- Improved inventory planning
- Stronger customer loyalty
- Data-driven strategic decision-making

---

# Machine Learning Pipeline

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Feature Scaling
- K-Means Clustering
- Cluster Evaluation (Silhouette Score)
- Cluster Profiling
- Business Insight Generation
- Business Recommendations

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- StandardScaler
- K-Means Clustering

---

# Key Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Customer Analytics
- Unsupervised Machine Learning
- Cluster Evaluation
- Business Intelligence
- Data Visualization
- Business Problem Solving
- End-to-End Machine Learning Pipeline

---

# Conclusion

This project demonstrates how machine learning can generate strategic business value beyond predictive modeling. By transforming raw retail transaction data into meaningful customer segments, the solution enables organizations to understand customer behavior, optimize marketing strategies, improve customer retention, and support data-driven decision-making.

Rather than focusing solely on algorithm implementation, this project emphasizes translating machine learning outputs into practical business actions—bridging the gap between data science and real-world business impact.