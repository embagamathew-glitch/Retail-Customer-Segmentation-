# Retail-Customer-Segmentation-
Problem Statement
In Nigeria, many small-to-medium retail and POS businesses treat all customers equally, using one-size-fits-all marketing strategies. This project uses machine learning to solve this over-generalization problem by segmenting customers based on their purchasing behaviors using transaction data.
A comprehensive Python and data science solution designed to generate, analyze, clean, and segment retail transaction data. The project calculates Recency, Frequency, and Monetary (RFM) metrics and uses the K-Means Clustering algorithm to segment customers into actionable business personas.
📋 Features
•	Data Generation: Creates a realistic synthetic dataset of 6,500 transactions spanning 550 customers across major Nigerian cities. 
•	RFM Matrix Calculation: Calculates Recency (days since last purchase), Frequency (total transaction count), and Monetary value (total amount spent in NGN) per customer. 
•	Feature Scaling: Uses StandardScaler to prepare RFM variables for machine learning models. 
•	Automated K-Means Optimization: Evaluates Silhouette Scores across a range of $K$ values to determine the optimal cluster size. 
•	Cluster Evaluation: Validates clustering performance using:
o	Silhouette Score
o	Calinski-Harabasz Index
•	Customer Persona Mapping: Translates mathematical clusters into clear, actionable marketing strategies (e.g., High-Value Loyalists, At-Risk/Dormant, Regular/Casual Shoppers). 
🛠️ Tech Stack & Dependencies
The notebook is written in Python 3 and relies on the following core libraries: 
•	numpy — Numerical operations & synthetic data generation 
•	pandas — Data manipulation, aggregation, and CSV export 
•	matplotlib & seaborn — Statistical visualisations and charts 
•	scikit-learn — Data preprocessing (StandardScaler), clustering (KMeans), and evaluation metrics (silhouette_score, calinski_harabasz_score) 
🚀 Execution Flow
1.	Synthetic Data Generation: Generates transaction data with realistic distributions (e.g., exponential distribution for amounts spent, location probabilities skewed towards major commercial hubs). 
2.	Data Cleaning & RFM Aggregation: Filters invalid transactions, computes a snapshot reference date, and aggregates transaction histories to a customer-level RFM matrix. 
3.	Data Preprocessing & Model Selection: Normalizes data using StandardScaler and loops through $K \in [2, 6]$ to find the optimal cluster count using the Silhouette Score. 
4.	Model Training & Metric Evaluation: Fits the final $K$-Means model and computes performance evaluation metrics. 
5.	Persona Assignment: Maps the resulting clusters to marketing customer personas based on median Recency, Frequency, and Monetary values. 
📈 Sample Results & Key Outputs
Model Evaluation Metrics
•	Optimal Clusters ($K$): 3 
•	Silhouette Score: ~0.3510 
•	Calinski-Harabasz Index: ~380.61 
Example Customer Personas
•	High-Value Loyalists: Target with VIP rewards, exclusive access, and early product releases. 
•	Regular / Casual Shoppers: Target with cross-selling, bundle offers, and upsells. 
•	At-Risk / Dormant: Target with re-engagement campaigns and targeted win-back discounts. 
