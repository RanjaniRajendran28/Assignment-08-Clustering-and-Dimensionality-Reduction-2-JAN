# Assignment-08-Clustering-and-Dimensionality-Reduction-2-JAN

# Mall Customer Segmentation Using Unsupervised Learning

## Project Overview

This project focuses on segmenting mall customers based on their demographic and spending behaviour using unsupervised machine learning algorithms.

Customer segmentation helps businesses understand different customer groups, improve marketing strategies, provide personalized offers, and make better business decisions.

## Problem Statement

Mall businesses collect customer information such as age, annual income, and spending scores. However, identifying customer groups manually can be difficult.

The objective of this project is to apply clustering algorithms to identify meaningful customer segments and understand their spending patterns.

## Dataset Description

**Dataset:** Mall Customer Spend Dataset

**Source:** [Mall Customer Spend Dataset](https://github.com/GeethaGunasekaran1/Dataset_rep/raw/refs/heads/main/mall_customer_spend.xlsx)

The dataset contains customer-related information, including:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Project Objectives

1. Explore and understand the customer dataset.
2. Perform data cleaning and preprocessing.
3. Apply K-Means clustering.
4. Perform Hierarchical clustering.
5. Apply DBSCAN clustering.
6. Use PCA and t-SNE for dimensionality reduction and visualization.
7. Analyze customer segments and spending behaviour.
8. Provide business recommendations based on the identified clusters.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- OpenPyXL

## Machine Learning Algorithms

### 1. K-Means Clustering

K-Means groups customers into a predefined number of clusters based on similarities in their features.

Techniques used:
- Random Initialization
- K-Means++ Initialization
- Elbow Method
- Silhouette Score

### 2. Hierarchical Clustering

Hierarchical clustering groups customers by creating a hierarchy of clusters.

Techniques used:
- Ward Linkage
- Dendrogram
- Agglomerative Clustering

### 3. DBSCAN Clustering

DBSCAN is a density-based clustering algorithm that identifies dense customer groups and detects noise or outliers.

Parameters:
- Epsilon (eps)
- Minimum Samples (min_samples)

### 4. Dimensionality Reduction

PCA and t-SNE are used to reduce the feature dimensions and visualize customer clusters.

- Principal Component Analysis (PCA)
- t-Distributed Stochastic Neighbor Embedding (t-SNE)

## Project Workflow

1. Data Loading
2. Data Exploration
3. Data Cleaning
4. Feature Selection
5. Feature Scaling
6. K-Means Clustering
7. Hierarchical Clustering
8. DBSCAN Clustering
9. Dimensionality Reduction
10. Cluster Analysis
11. Customer Segmentation
12. Business Recommendations

## Customer Segmentation

Based on the clustering results, customers can be grouped into segments such as:

- **Premium Customers:** Customers with high annual income and high spending scores.
- **Potential Customers:** Customers with high annual income and low spending scores.
- **Enthusiastic Spenders:** Customers with lower annual income and high spending scores.
- **Budget-Conscious Customers:** Customers with lower annual income and lower spending scores.

These segment names are illustrative and should be assigned based on the actual cluster profiles.

## Evaluation Metrics

The following techniques are used to evaluate clustering results:

- **WCSS / Inertia:** Measures the compactness of K-Me
