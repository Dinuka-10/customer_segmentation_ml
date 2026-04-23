🧠 Customer Segmentation using RFM & K-Means

📌 Project Overview

This project focuses on customer segmentation using unsupervised machine learning techniques.
Customers are grouped based on their purchasing behavior using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering.

The goal is to help businesses:

Identify high-value customers
Improve marketing strategies
Personalize customer experience

📂 Dataset
Source: Kaggle
Dataset: Online Retail Dataset

The dataset contains transactional data including:

CustomerID
InvoiceNo
InvoiceDate
Quantity
UnitPrice

⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Matplotlib / Seaborn
Scikit-learn

🔍 Steps Involved
1. Data Preprocessing
Removed missing values
Converted date columns to datetime format
Filtered valid transactions (removed negative/zero values)
2. Feature Engineering (RFM)

RFM stands for:

Recency (R) → Days since last purchase
Frequency (F) → Number of purchases
Monetary (M) → Total spending
Recency = (today_date - last_purchase_date).days
Frequency = total_transactions
Monetary = total_spending

3. Data Scaling
Applied StandardScaler to normalize RFM features
Ensures equal importance to all variables

5. Finding Optimal Clusters
Used Elbow Method to determine best K value
from sklearn.cluster import KMeans
Plotted WCSS (Within-Cluster Sum of Squares)

7. Model Building

Applied K-Means Clustering:

kmeans = KMeans(n_clusters=4, random_state=42)
kmeans.fit(rfm_scaled)

6. Customer Segmentation

Customers are grouped into segments such as:

🟢 High-Value Customers
🟡 Regular Customers
🔴 Low-Value Customers
🔵 At-Risk Customers

📊 Visualization
Elbow Curve
Cluster distribution plots
RFM scatter plots

📈 Results
Successfully segmented customers into meaningful groups
Helps businesses target customers effectively
Improves decision-making using data

📌 Conclusion

This project demonstrates how unsupervised learning can be used to extract valuable insights from customer data and improve business strategies.
