# 👟 Sneakers and Footwear – Data Mining Project

## 1. Project Overview

This project explores a Sneakers and Footwear dataset to identify patterns in product pricing, discounts, customer ratings, reviews, and brand performance.

The goal is to apply data mining techniques and Exploratory Data Analysis (EDA) to extract meaningful insights and answer business-related questions about the sneaker market.

The analysis focuses on understanding pricing strategies, customer satisfaction, customer engagement, and discount distribution across different brands.

## 2. Business Objectives

This project addresses the following business questions:

- **Customer Satisfaction:** Identify products with customer ratings below 3.5.
- **Customer Engagement:** Examine products with fewer than 100 customer reviews.
- **Discount Analysis:** Investigate discount distributions and identify the most common discount percentages.
- **Pricing Relationships:** Analyze relationships between listing prices, sale prices, and discounts.
- **Product Performance:** Identify the 10 highest-rated products and 15 most-reviewed products.
- **Brand Performance:** Determine which brands offer the highest average discounts.
- **Market Insights:** Explore product distribution across different brands.

## 3. Dataset Description

The original dataset contains **3,268 records and 8 columns**.

| Column | Description |
|---|---|
| Product Name | Name of the sneaker or footwear product |
| Product ID | Unique product identification code |
| Listing Price | Original product price |
| Sale Price | Final selling price |
| Discount | Discount percentage |
| Brand | Product brand or category |
| Rating | Average customer rating |
| Reviews | Number of customer reviews |

## 4. Technologies and Libraries

The project was developed using Python and Jupyter Notebook.

**Tools and Libraries:**
- Python
- Jupyter Notebook
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical data visualization

## 5. Project Methodology

### A. Exploratory Data Analysis (EDA)

- Examined dataset dimensions, data types, and column names.
- Generated descriptive statistics.
- Identified numerical and categorical variables.
- Investigated missing values and zero values.
- Examined duplicate records.
- Analyzed distributions and outliers.

### B. Data Cleaning and Preparation

Several data preparation techniques were applied:

- Removed duplicate records.
- Standardized categorical values by removing extra spaces and converting text to lowercase.
- Investigated zero values in listing prices, ratings, and reviews.
- Replaced invalid zero listing prices with missing values.
- Used median imputation to handle missing listing prices.
- Converted zero ratings to missing values when both ratings and reviews were zero.
- Applied logarithmic transformation to listing and sale prices.
- Created a new feature called `Discount_Amount` to calculate the difference between listing price and sale price.
- Investigated outliers using the Interquartile Range (IQR) method.

### C. Data Visualization

Different visualization techniques were used to understand the dataset:

- Histograms to examine variable distributions.
- Bar charts to analyze categorical values and discount frequencies.
- Scatter plots to explore relationships between numerical variables.
- Correlation matrices and heatmaps to identify relationships among variables.

### D. Data Mining and Business Questions

The analysis explored:

1. Which brand has the highest number of products?
2. How many products have zero listing prices?
3. What are the distributions and skewness of numerical variables?
4. What percentage of products have listing prices below 15,000?
5. What percentage of products have sale prices below 15,000?
6. How many products have discounts of at least 50%?
7. How many products have ratings below 3.5?
8. How many products have fewer than 100 reviews?
9. What are the three most common discount percentages?
10. Which numerical variables have the strongest positive and negative correlations?
11. What are the ten highest-rated products?
12. Which fifteen products have the highest number of reviews?
13. Which brand offers the highest average discount?

## 6. Key Findings

The analysis revealed several interesting insights:

- **Product Distribution:** Adidas CORE / NEO has the highest number of products, with 1,111 records.
- **Missing and Invalid Values:** Zero listing prices and zero ratings were investigated to distinguish missing information from meaningful values.
- **Discount Distribution:** The three most common discount levels are 0%, 50%, and 40%.
- **Customer Ratings:** Products with ratings below 3.5 were identified for further customer satisfaction investigation.
- **Customer Engagement:** Most products have fewer than 100 reviews.
- **Positive Correlation:** Log Listing Price and Log Sale Price have a strong positive correlation of approximately **0.80**.
- **Negative Correlation:** Discount and Log Sale Price have a moderate negative correlation of approximately **-0.61**.
- **Brand Discount Analysis:** Adidas CORE / NEO has an average discount of approximately 36.30%, followed by Adidas Sport Performance at 31.73% and Adidas Originals at 31.11%.

## 7. Skills Demonstrated

Through this project, I applied and developed practical skills in:

- Data Mining
- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Missing Value Handling
- Outlier Detection
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Business Problem Solving
- Python Programming

## 8. Project Files

- `Sneakers_Data_Mining.ipynb` – Jupyter Notebook containing the analysis and visualizations.
- `sneakers.csv` – Original dataset.

## 9. Conclusion

This project demonstrates how data mining and exploratory data analysis can transform raw product data into meaningful business insights.

By examining product prices, discounts, customer ratings, reviews, and brand performance, the analysis provides a better understanding of sneaker market characteristics and customer engagement.

It also strengthened my practical experience in Python, data preprocessing, statistical analysis, and data visualization.

---

**Project Category:** Data Mining | Exploratory Data Analysis | Python

**Author:** Mays Alkhwitar
