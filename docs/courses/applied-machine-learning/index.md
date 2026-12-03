---
template: banner.html
title: "Applied Machine Learning (AML)"
icon: material/brain
url_img: "assets/images/ods_stickers.jpg"
color: "#eca62f"
---

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 6px; line-height: 0; width: 100%; margin: 12px 0;">
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://numpy.org"><img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy"></a>
  <a href="https://pandas.pydata.org"><img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white" alt="Pandas"></a>
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white" alt="scikit-learn"></a>
  <a href="https://matplotlib.org"><img src="https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=python&logoColor=white" alt="Matplotlib"></a>
  <a href="https://seaborn.pydata.org"><img src="https://img.shields.io/badge/Seaborn-4c72b0?style=flat&logo=python&logoColor=white" alt="Seaborn"></a>
  <a href="https://colab.research.google.com"><img src="https://img.shields.io/badge/Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white" alt="Colab"></a>
  <a href="https://www.kaggle.com"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white" alt="Kaggle"></a>
</div>

## Course Introduction

**Description.** This course provides a comprehensive overview of Machine Learning (ML), bridging foundational theory and practical implementation. The curriculum focuses on core techniques and algorithms, enabling learners to master exploratory data analysis, data preprocessing, and systematic model development. Alongside theoretical foundations, it offers step-by-step guidance on training, tuning, and evaluating end-to-end ML models through hands-on practice.

**Target Audience.** Designed for beginners entering the fields of Artificial Intelligence (AI) and Machine Learning. Learners with existing foundational knowledge can also use this material as a structured, practical reference.

**Structure.** Organized as a continuous progression from foundational concepts to production deployment, the notes cover key topics detailed in [[syllabus](#aml-syllabus)]:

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

<div class="grid cards" markdown>

-   :material-book-open-page-variant-outline: **Lecture 01. Introduction to Machine Learning**

    ---

    - ML taxonomy: Supervised, Unsupervised, and Reinforcement Learning.
    - Problem formulation & core engineering challenges.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 02. ML Development Roadmap**

    ---

    - End-to-end ML lifecycle.
    - Core pillars: Data, Model, and Compute.
    - MLOps fundamentals (Machine Learning Operations).

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 03. Python for Data Science**

    ---

    - Environment setup: Anaconda, Jupyter, Google Colab, and Kaggle.
    - Core ecosystem: NumPy (linear algebra), Pandas (data manipulation), Matplotlib & Seaborn (visualization).

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 04. Exploratory Data Analysis (EDA)**

    ---

    - Univariate & multivariate analysis.
    - Distribution visualization & correlation matrix.
    - Data splitting strategies (Train/Val/Test) & data leakage prevention.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 05. Data Cleaning & Preprocessing**

    ---

    - Outlier detection & handling.
    - Missing data imputation & deduplication.
    - Class imbalance handling techniques.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 06. Feature Engineering**

    ---

    - Feature selection: RFE (Recursive Feature Elimination), Feature Importance.
    - Feature transformation: Scaling, Encoding.
    - Feature creation & extraction.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 07. Model Evaluation & Cross-Validation**

    ---

    - Bias-Variance Tradeoff & Learning Curves.
    - Cross-validation strategies: K-Fold, Stratified K-Fold.
    - Evaluation metrics: Regression (MAE, MSE, RMSE, $R^2$) & Classification (Confusion Matrix, Precision, Recall, F1-Score, ROC-AUC, PR-AUC).

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 08. Linear Models**

    ---

    - Linear & Logistic Regression.
    - Optimization methods: Gradient Descent, Normal Equation.
    - Regularization: Ridge (L2), Lasso (L1), Elastic Net.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 09. Support Vector Machines (SVM)**

    ---

    - Hard Margin & Soft Margin principles.
    - Kernel Trick & non-linear classification.

    [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://)

-   :material-book-open-page-variant-outline: **Lecture 10. Tree-based Models**

    ---

    - Decision Tree architectures: CART, ID3.
    - Ensemble learning: Random Forest, Gradient Boosting.
    - Overfitting control & pruning strategies.

    [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://)

-   :material-book-open-page-variant-outline: **Lecture 11. Instance-based & Probabilistic Models**

    ---

    - k-Nearest Neighbors (k-NN) & distance metrics.
    - Probabilistic classification with Naive Bayes (Gaussian, Multinomial).

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 12. Hyperparameter Tuning & Model Selection**

    ---

    - Model Parameters vs. Hyperparameters.
    - Hyperparameter search strategies: Grid Search, Random Search.
    - Model comparison and selection workflows.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 13. Clustering Algorithms**

    ---

    - Centroid-based clustering: k-Means, k-Medoids.
    - Density-based clustering: DBSCAN.
    - Clustering evaluation with Silhouette Score.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 14. Dimensionality Reduction**

    ---

    - Principal Component Analysis (PCA).
    - Non-linear dimensionality reduction & manifold learning with t-SNE.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

-   :material-book-open-page-variant-outline: **Lecture 15. ML Pipelines & Deployment**

    ---

    - Automating preprocessing & training with Scikit-learn Pipelines.
    - Model serialization: Pickle, Joblib.
    - API serving fundamentals & model deployment.

    <!-- [[:material-file-document-outline: notes]](https://) &nbsp; [[:material-code-tags: code]](https://) -->

    :octicons-clock-16: **`Pending`**

</div>

## References

The course content is referenced, synthesized, and systematized from classic textbooks and reputable academic resources in Machine Learning, covering statistical foundations and algorithmic intuition ([James et al., 2021](#references))[^james], advanced probabilistic theory ([Bishop et al., 2006](#references))[^bishop], Stanford's optimization lecture series ([Ng et al., 2000](#references))[^ng], and practical engineering patterns for deploying ML pipelines ([Géron et al., 2022](#references))[^geron].

[^james]: James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer.
[^bishop]: Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.
[^ng]: Ng, A. Y. (2000). *Machine Learning*. Stanford University.
[^geron]: Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly Media.

