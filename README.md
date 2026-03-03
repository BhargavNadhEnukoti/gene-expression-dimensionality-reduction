# Comprehensive Dimensionality Reduction Analysis for Gene Expression Cancer Classification

## Overview

This project presents a complete experimental framework for analyzing the impact of dimensionality reduction techniques on high-dimensional gene expression data for cancer classification and clustering.

The dataset contains over 20,000 gene features, and this study evaluates how reducing dimensionality affects:

- Classification accuracy
- Clustering performance
- Variance preservation
- Computational efficiency
- Statistical significance

---

## Methods Implemented

### Feature Extraction Techniques
- Principal Component Analysis (PCA)
- Independent Component Analysis (ICA)
- Singular Value Decomposition (SVD)

### Feature Selection Techniques
- Univariate ANOVA (F-test)
- Mutual Information
- Recursive Feature Elimination (RFE)

---

## Classification Models

- Random Forest
- Support Vector Machine (RBF kernel)
- Logistic Regression
- K-Nearest Neighbors

Evaluation is performed using 5-fold stratified cross-validation.

---

## Clustering Evaluation

- K-Means Clustering
- Silhouette Score
- Adjusted Rand Index (ARI)

---

## Statistical Analysis

- Paired t-tests
- Bonferroni correction for multiple comparisons
- Effect size (Cohen’s d)

---

## Research Questions Addressed

1. How do dimensionality reduction techniques affect classification accuracy?
2. Which methods best preserve discriminative information?
3. How is unsupervised clustering performance impacted?
4. What is the trade-off between variance preservation and predictive performance?
5. What practical recommendations can be derived for real-world applications?

---

## Key Findings (n = 50 components)

- Maintained >99% classification accuracy after dimensionality reduction
- Feature selection methods outperformed feature extraction techniques
- Significant computational speedup compared to original 20,000+ dimensional data
- Improved clustering quality using selected features
- Statistically significant differences confirmed via paired testing

---

## Project Structure
