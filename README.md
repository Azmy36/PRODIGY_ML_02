# Customer Segmentation using K-Means Clustering
**Machine Learning | Retail Analytics**

## 1. Project Description
This project focuses on identifying distinct groups within a retail customer base using unsupervised learning. By applying K-Means clustering, the system segments customers based on their annual income and spending patterns, enabling businesses to design targeted marketing strategies and improve customer relationship management.

The implementation follows a classic data science pipeline: exploratory data analysis, optimal cluster identification, and segment visualization.

## 2. Objectives
- Group retail customers into meaningful segments based on purchasing behavior.
- Utilize the K-Means algorithm to find natural clusters in the data.
- Determine the optimal number of clusters using the Elbow Method.
- Visualize customer segments to provide actionable insights for retail stakeholders.

## 3. Dataset
### Mall Customers Dataset
- **Annual Income (k$)**: The annual earnings of the customer.
- **Spending Score (1-100)**: A value assigned based on customer behavior and spending nature.
- **Age/Gender**: Metadata used for secondary analysis and demographic profiling.

The dataset is analyzed to understand distributions and correlations before clustering is applied.

## 4. Methodology
### 4.1 Data Preparation
- Feature selection focusing on Income and Spending Score.
- Data scaling (standardization) to ensure the distance-based K-Means algorithm treats features equally.
- Visualization of the raw data to identify potential clusters.

### 4.2 Model Architecture
- **Algorithm:** K-Means Clustering.
- **Initialization:** K-Means++ to avoid sub-optimal local minima.
- The model iteratively assigns data points to centroids and updates centroids to minimize within-cluster variance.

### 4.3 Training
- Determining the optimal `k` (Number of Clusters) via the **Elbow Method** (plotting WCSS vs. k).
- Fitting the K-Means model with the selected `k`.

## 5. Evaluation and Results
The segments are evaluated based on their distinctiveness and business relevance:
- **WCSS (Within-Cluster Sum of Squares):** To gauge the compactness of the clusters.
- **Cluster Visualization:** 2D scatter plots showing clearly defined segments (e.g., "High Income, High Spending", "Target Customers").

## 6. Limitations and Future Work
- **Limitations:** K-Means assumes spherical clusters and is sensitive to outliers.
- **Future Work:** Implementing Hierarchical Clustering or DBSCAN for more complex cluster shapes. Integrating demographic data for multi-dimensional segmentation.

## 7. Implementation Environment
- **Languages:** Python.
- **Libraries/Tools:** NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn.
- **Platform:** Jupyter Notebook.

## 8. Author
**Youssef Moussa**
