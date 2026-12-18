---
title: "Applied Machine Learning (AML)"
icon: material/brain
---

<h1 style="text-align: left; margin-bottom: 0px;">Applied Machine Learning (AML)</h1>

<p style="text-align: center;">
  <img src="../../assets/images/ods_stickers.jpg" alt="" style="display: block;">
  
  <sub>Image source: <a href="https://ods.ai" target="_blank">Open Data Science community (ods.ai)</a></sub>
</p>

<div style="text-align: center;" markdown="span">

[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)](https://numpy.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=python&logoColor=white)](https://matplotlib.org)
[![Seaborn](https://img.shields.io/badge/Seaborn-4c72b0?style=flat&logo=python&logoColor=white)](https://seaborn.pydata.org)

<br>

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)](https://colab.research.google.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com)

</div>

## Introduction

**Description.** This course provides a comprehensive overview of Machine Learning (ML), bridging foundational theory and practical implementation. The curriculum focuses on core techniques and algorithms, enabling learners to master exploratory data analysis, data preprocessing, and systematic model development. Alongside theoretical foundations, it offers step-by-step guidance on training, tuning, and evaluating end-to-end ML models through hands-on practice.

**Target Audience.** Designed for beginners entering the fields of Artificial Intelligence (AI) and Machine Learning. Learners with existing foundational knowledge can also use this material as a structured, practical reference.

**Structure.** Organized as a continuous progression from foundational concepts to production deployment (the notes cover key topics detailed in [syllabus](#aml-syllabus):

- **Foundations & Environment:** Core ML taxonomy, problem formulation, and Python data science workspace setup.
- **Data Exploration & Engineering:** Exploratory data analysis (EDA), data cleaning, and feature engineering.
- **Supervised Learning:** Evaluation metrics, cross-validation, regression/classification algorithms, and hyperparameter tuning.
- **Unsupervised Learning:** Clustering algorithms and dimensionality reduction techniques.
- **Pipelines & Deployment:** Automated Scikit-learn pipelines and API-based model serving.

## What will you learn?

Upon completing this course, you will be able to:

- Master the mathematical principles and mechanics of core ML algorithms: Linear Regression, Support Vector Machines (SVM), Decision Trees, and k-Means Clustering.
- Proficiently apply exploratory data analysis (EDA), data cleaning, class imbalance handling, and feature engineering techniques.
- Master the end-to-end workflow for model building, cross-validation, and hyperparameter tuning from raw data to final evaluation.
- Proficiently implement models in Python using standard scientific libraries: Scikit-learn, NumPy, Pandas, and Matplotlib.

## Prerequisites

To get the most out of this course, learners should prepare the following foundational background:

- **Python Programming:** Familiarity with core data structures, loops, functions, and basic object-oriented programming (OOP); prior exposure to NumPy and Pandas is a plus.
- **Foundational Mathematics:** Basic working knowledge of linear algebra (matrices, vectors), calculus (derivatives, gradients), and probability & statistics.
- **Experimental Mindset:** Willingness to read technical documentation, execute code, and analyze experimental results on real-world datasets.

## Syllabus { #aml-syllabus }

| Topics | Status | Key Concepts |
| :--- | :---: | :--- |
| **Lecture 01**. Introduction to Machine Learning | :material-close: | <ul><li>ML taxonomy: Supervised, Unsupervised, and Reinforcement Learning</li><li>Problem formulation & core engineering challenges</li></ul> |
| **Lecture 02**. ML Development Roadmap | :material-close: | <ul><li>End-to-end ML lifecycle</li><li>Core pillars: Data, Model, and Compute</li><li>MLOps fundamentals (Machine Learning Operations)</li></ul> |
| **Lecture 03**. Python for Data Science | :material-close: | <ul><li>Environment setup: Anaconda, Jupyter, Google Colab, and Kaggle</li><li>Core ecosystem: NumPy (linear algebra), Pandas (data manipulation), Matplotlib & Seaborn (visualization)</li></ul> |
| **Lecture 04**. Exploratory Data Analysis (EDA) | :material-close: | <ul><li>Univariate & multivariate analysis</li><li>Distribution visualization & correlation matrix</li><li>Data splitting strategies (Train/Val/Test) & data leakage prevention</li></ul> |
| **Lecture 05**. Data Cleaning & Preprocessing | :material-close: | <ul><li>Outlier detection & handling</li><li>Missing data imputation & deduplication</li><li>Class imbalance handling techniques</li></ul> |
| **Lecture 06**. Feature Engineering | :material-close: | <ul><li>Feature selection: RFE (Recursive Feature Elimination), Feature Importance</li><li>Feature transformation: Scaling, Encoding</li><li>Feature creation & extraction</li></ul> |
| **Lecture 07**. Model Evaluation & Cross-Validation | :material-close: | <ul><li>Bias-Variance Tradeoff & Learning Curves</li><li>Cross-validation strategies: K-Fold, Stratified K-Fold</li><li>Evaluation metrics: Regression (MAE, MSE, RMSE, $R^2$) & Classification (Confusion Matrix, Precision, Recall, F1-Score, ROC-AUC, PR-AUC)</li></ul> |
| **Lecture 08**. Linear Models | :material-close: | <ul><li>Linear & Logistic Regression</li><li>Optimization methods: Gradient Descent, Normal Equation</li><li>Regularization: Ridge (L2), Lasso (L1), Elastic Net</li></ul> |
| **Lecture 09**. Support Vector Machines (SVM)<br>[[notes](09-support-vector-machines.md)] [[code](https://)] | :material-check-all: | <ul><li>Hard Margin & Soft Margin principles</li><li>Kernel Trick & non-linear classification</li></ul> |
| **Lecture 10**. Tree-based Models<br>[[notes](10-decision-trees.md)] [[code](https://)] | :material-check-all: | <ul><li>Decision Tree architectures: CART, ID3</li><li>Ensemble learning: Random Forest, Gradient Boosting</li><li>Overfitting control & pruning strategies</li></ul> |
| **Lecture 11**. Instance-based & Probabilistic Models | :material-close: | <ul><li>k-Nearest Neighbors (k-NN) & distance metrics</li><li>Probabilistic classification with Naive Bayes (Gaussian, Multinomial)</li></ul> |
| **Lecture 12**. Hyperparameter Tuning & Model Selection | :material-close: | <ul><li>Model Parameters vs. Hyperparameters</li><li>Hyperparameter search strategies: Grid Search, Random Search</li><li>Model comparison and selection workflows</li></ul> |
| **Lecture 13**. Clustering Algorithms | :material-close: | <ul><li>Centroid-based clustering: k-Means, k-Medoids</li><li>Density-based clustering: DBSCAN</li><li>Clustering evaluation with Silhouette Score</li></ul> |
| **Lecture 14**. Dimensionality Reduction | :material-close: | <ul><li>Principal Component Analysis (PCA)</li><li>Non-linear dimensionality reduction & manifold learning with t-SNE</li></ul> |
| **Lecture 15**. ML Pipelines & Deployment | :material-close: | <ul><li>Automating preprocessing & training with Scikit-learn Pipelines</li><li>Model serialization: Pickle, Joblib</li><li>API serving fundamentals & model deployment</li></ul> |

## Acknowledgments

This course gratefully acknowledges the classic textbooks and open academic resources in Machine Learning that shaped its curriculum and pedagogical structure. Specifically, the content synthesizes statistical foundations and algorithmic intuition from ([James et al., 2021](https://www.statlearning.com/)), advanced probabilistic theory from ([Bishop, 2006](https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/)), optimization principles from Stanford's CS229 lecture series ([Ng, 2000](https://cs229.stanford.edu/)), and practical engineering patterns for end-to-end ML pipelines from ([Géron, 2022](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/)).

## References

[1] Gareth James, Daniela Witten, Trevor Hastie & Robert Tibshirani. ["An Introduction to Statistical Learning: With Applications in R."](https://www.statlearning.com/) 2nd ed., Springer, 2021.

[2] Aurélien Géron. ["Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow."](https://www.oreilly.com/library/view/hands-on-machine-learning/9781098125967/) 3rd ed., O'Reilly Media, Inc., 2022.

[3] Christopher M. Bishop. ["Pattern Recognition and Machine Learning."](https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/) Springer, 2006.

[4] Andrew Ng. ["CS229 Lecture Notes: Machine Learning."](https://cs229.stanford.edu/main_notes.pdf) Stanford University, 2023.
