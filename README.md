# Customer Segmentation with Unsupervised Learning

## 📌 Project Overview
This project focuses on customer segmentation using unsupervised learning techniques.  
The goal is to identify distinct groups of customers based on their purchasing behavior, enabling better decision-making for marketing strategies and customer relationship management.

## 📊 Dataset
The dataset contains customer purchase history with the following main variables:
- **CustomerID**: Unique identifier for each customer.
- **Recency**: Days since the last purchase.
- **Frequency**: Number of purchases made by the customer.
- **Monetary**: Total amount spent by the customer.

Derived variables:
- PCA components for dimensionality reduction.

## ⚙️ Methodology
1. **Data Preparation**
   - RFM (Recency, Frequency, Monetary) features created.
   - Standardization applied.
   - Dimensionality reduction with PCA.

2. **Clustering Methods Tested**
   - KMeans
   - DBSCAN
   - Agglomerative Clustering
   - Gaussian Mixture Models (GMM)
   - MeanShift

3. **Evaluation Metrics**
   - Silhouette Score
   - Calinski-Harabasz Index
   - Davies-Bouldin Index
   - BIC/AIC (for GMM)

## 📈 Results
- **KMeans** performed best with a silhouette score close to **0.90**, showing well-defined clusters.  
- **DBSCAN** identified noise points effectively but was sensitive to parameter tuning.  
- **GMM** suggested 6 components (by BIC), though the silhouette score was lower (~0.10), indicating overlapping clusters.  
- **MeanShift** produced many clusters, not as interpretable.  

Overall, **KMeans clustering** was the most effective for segmenting customers in this dataset.

## 📉 Visualizations
Some plots included in the notebook:
- Distribution of RFM variables.
- PCA scatterplots colored by cluster labels.
- Cluster interpretations with Recency vs Monetary.
