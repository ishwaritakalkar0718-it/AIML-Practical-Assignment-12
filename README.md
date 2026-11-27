# AIML Practical Assignment No. 12

## Title
Apply PCA to Reduce Features to 2D and Visualize Clustering Using K-Means on the Wine Dataset.

## Objective
To apply Principal Component Analysis (PCA) to reduce the dimensions of the Wine dataset to two components and perform K-Means clustering to analyze cluster separation.

## Tools and Technologies
- Python
- NumPy
- Matplotlib
- Scikit-learn
- VS Code

## Dataset
The Wine dataset is loaded using `load_wine()` from Scikit-learn.

Dataset details:
- 178 samples
- 13 numerical features
- 3 wine classes

## Algorithms Used

### Principal Component Analysis (PCA)
PCA is a dimensionality reduction technique used to transform the original 13 features into two principal components while retaining as much variance as possible.

### K-Means Clustering
K-Means is used to group the PCA-transformed data into three clusters.

## Evaluation Metrics
1. Explained Variance Ratio
2. Silhouette Score
3. Adjusted Rand Index

## Result
The Wine dataset was successfully reduced from 13 dimensions to 2 dimensions using PCA. K-Means clustering was applied to the transformed data, and the clusters were visualized using scatter plots.

## Conclusion
PCA successfully reduced the dimensionality of the Wine dataset and made visualization easier. K-Means clustering identified three groups in the reduced feature space. The Silhouette Score and Adjusted Rand Index helped evaluate clustering quality and compare predicted clusters with actual classes.