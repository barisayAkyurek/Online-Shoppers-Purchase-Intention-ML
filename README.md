# Online Shoppers Purchasing Intention Prediction

## Project Overview

This project aims to predict the purchasing intention of online shoppers using machine learning techniques. It was developed as an individual project for the BYM447 Machine Learning course.

The study focuses on comparative model evaluation, class imbalance, data leakage prevention, hyperparameter optimization, and model interpretability.

## Dataset

- Dataset: Online Shoppers Purchasing Intention
- Source: UCI Machine Learning Repository
- Number of observations: 12,330
- Original features: 17
- Target variable: Revenue
- Problem type: Binary Classification

Dataset link:
https://archive.ics.uci.edu/dataset/468

DOI:
https://doi.org/10.24432/C5F88Q

## Machine Learning Models

- Dummy Classifier (Baseline)
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting

## Methodology

- Exploratory Data Analysis (EDA)
- Data Leakage Prevention
- Feature Engineering
- Outlier Analysis
- Data Preprocessing Pipelines
- Class Imbalance Handling
- Stratified Group Cross-Validation
- Hyperparameter Optimization
- Independent Test Set Evaluation
- Ablation Study
- Learning Curve Analysis
- Validation Curve Analysis
- Error Analysis
- Feature Importance Analysis

## Final Model

Random Forest with Minimal Pipeline and class weighting was selected as the final model.

The PageValues feature was excluded due to potential target leakage.

## Final Test Results

| Metric | Score |
|---|---:|
| Accuracy | 0.7161 |
| Balanced Accuracy | 0.6959 |
| Precision | 0.3071 |
| Recall | 0.6667 |
| F1-Score | 0.4205 |
| ROC-AUC | 0.7886 |
| Average Precision | 0.3817 |

The mean cross-validation F1-Score was 0.4240.

## Project Structure

```text
BYM447_ML_Project/
├── figures/
├── results/
├── project.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open the project notebook:

```bash
jupyter notebook project.ipynb
```

Run the notebook cells sequentially.

The raw dataset and virtual environment are excluded from the repository.

## Reproducibility

The experimental workflow uses fixed random seeds, consistent cross-validation splits, and an independent test set to support reproducibility.

## Author

Rabia Ece Sert

Computer Engineering

Istanbul Health and Technology University

BYM447 - Machine Learning

2026