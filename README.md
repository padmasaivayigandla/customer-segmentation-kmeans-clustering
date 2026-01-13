# Customer Segmentation using K-Means Clustering
Project Overview:
This project applies **K-Means clustering** to an online retail transactional dataset to segment customers based on their purchasing behavior.  
The goal is to identify distinct customer groups that can be used for **targeted marketing, customer retention, and business strategy**.

The dataset represents transactions from a UK-based online retail company selling unique, all-occasion gift items. A significant portion of customers are wholesalers, making customer segmentation particularly valuable.

# Business Problem

Retail businesses often treat all customers the same, which leads to inefficient marketing and poor customer engagement.  
By segmenting customers into meaningful clusters, the business can:
- Identify high-value customers
- Understand purchasing patterns
- Design personalized marketing strategies
- Improve customer retention and revenue

# Approach & Methodology
The analysis follows a structured data science workflow:

1. **Data Understanding**
   - Explored transactional data structure
   - Identified key fields such as customer ID, quantity, invoice date, and revenue

2. **Data Cleaning**
   - Removed cancelled transactions and invalid records
   - Handled missing values
   - Filtered out negative quantities and prices

3. **Feature Engineering**
   - Created **RFM (Recency, Frequency, Monetary)** features
   - Standardized features for clustering

4. **Modeling**
   - Applied **K-Means clustering**
   - Used the **Elbow Method** and **Silhouette Score** to identify the optimal number of clusters

5. **Final Analysis & Recommendations**
   - Interpreted clusters in business terms
   - Identified high-value, regular, and low-engagement customers

Key Insights:
- Customers can be clearly segmented into multiple behavioral groups
- A small percentage of customers contribute a large share of revenue
- Certain clusters represent high-frequency, high-value customers ideal for loyalty programs
- Low-engagement clusters may require reactivation campaigns or cost optimization

# Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

# Data Availability
**Note:**  
The dataset used in this project is part of an academic / proprietary assignment and **cannot be shared publicly**.

To run this project:
- Use a similar online retail transactional dataset
- Ensure it contains customer IDs, transaction dates, quantities, and prices

# Outcomes
- Successfully segmented customers using unsupervised learning
- Translated technical clusters into actionable business insights
- Demonstrated end-to-end clustering workflow suitable for real-world business problems

Author

Padma Sai Vayigandla 

Data Analyst | Machine Learning Enthusiast
