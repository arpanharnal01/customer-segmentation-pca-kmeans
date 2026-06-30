# Customer Segmentation using PCA and K-Means Clustering

## Project Overview

Customer segmentation is an important technique that helps businesses understand different groups of customers based on their purchasing behaviour. Instead of treating every customer the same, businesses can identify similar customer groups and make better marketing and business decisions.

In this project, I performed customer segmentation using the K-Means clustering algorithm. Before applying clustering, I cleaned and prepared the dataset, created customer-level features, standardized the data, and applied Principal Component Analysis (PCA) to reduce the dimensionality. The optimal number of clusters was selected using the Elbow Method and Silhouette Score. Finally, I analyzed each cluster and translated them into meaningful customer personas.

---

## Dataset

**Dataset Used:** Online Retail Dataset (UCI Machine Learning Repository)

The dataset contains online retail transactions, including invoice details, products, quantities, prices, customer IDs, and country information. These transaction records were transformed into customer-level features for clustering.

---

## Project Workflow

- Imported the required Python libraries.
- Loaded and explored the dataset.
- Cleaned missing values and duplicate records.
- Removed cancelled and invalid transactions.
- Created customer-level features such as Recency, Frequency, Monetary Value, Total Quantity, and Average Spend.
- Standardized the features using StandardScaler.
- Applied Principal Component Analysis (PCA).
- Used the Elbow Method and Silhouette Score to determine the optimal number of clusters.
- Performed customer segmentation using K-Means Clustering.
- Visualized customer clusters.
- Analyzed each customer segment and provided business recommendations.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Key Features

- Data Cleaning and Preprocessing
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Feature Scaling
- Principal Component Analysis (PCA)
- Elbow Method
- Silhouette Score
- K-Means Clustering
- Customer Segmentation
- Business Insights

---

## Results

The customer data was successfully divided into five different customer segments based on purchasing behaviour. Each cluster represents customers with similar shopping patterns, helping businesses better understand their customers and design more effective marketing strategies.

Some of the identified customer groups include:
- Premium Customers
- High-Value Bulk Buyers
- Active Customers
- Regular Customers
- Inactive Customers

---

## Business Recommendations

- Reward premium customers through loyalty programs and exclusive offers.
- Encourage regular customers with personalized promotions.
- Offer bulk purchase discounts to high-value buyers.
- Re-engage inactive customers using special discounts and reminder campaigns.
- Use customer segmentation to improve targeted marketing and customer retention.

---

## Conclusion

This project helped me understand how unsupervised machine learning techniques can be used to identify meaningful customer groups from transactional data. It also gave me hands-on experience with data preprocessing, PCA, and K-Means clustering while showing how data-driven insights can support better business decisions.

---

## Project Structure

```
DECODE LABS PROJECT 3
│
├── data
│   └── Online Retail.xlsx
│
├── notebook
│   └── Customer_Segmentation.ipynb
│
├── images
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Author

**Arpan Harnal**

B.Tech Computer Science Engineering (CSE)

