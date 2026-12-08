# MLE_CASE_STUDY_4

## Project Overview

This project explores customer segmentation using an online retail transaction dataset. It applies RFM (Recency, Frequency, and Monetary) analysis to convert transaction-level sales data into customer-level behavioral features, then uses unsupervised machine learning to group customers with similar purchasing patterns.

The analysis in `CaseStudy4.ipynb` includes:

- Loading and cleaning the retail dataset
- Removing cancelled orders and invalid transactions
- Calculating customer recency, purchase frequency, and total monetary value
- Scaling and transforming RFM features
- Segmenting customers with K-Means and DBSCAN clustering
- Reducing dimensions with PCA for visualization
- Comparing the resulting customer clusters

The goal is to identify meaningful customer segments that can support targeted marketing, customer retention, and sales strategies.
