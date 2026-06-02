# 🌸 Iris Flower Classification — ML Classification 101

A complete supervised and unsupervised machine learning analysis of the classic **Iris Flower Dataset**. The goal of this project is to cover the fundamentals of ML classification end-to-end: data inspection, exploratory analysis, dimensionality reduction, clustering, and the training and comparison of five different classifiers.

> **Author:** Miguel Pajuelo Gómez
> **Degree:** Mathematical Engineering & Artificial Intelligence (ICAI)

> **Note:** This is an academic project. Explanations in the notebook are written in both Spanish and English.

---

## Overview

The Iris dataset contains 150 observations of iris flowers, evenly split across three species (*setosa*, *versicolor*, *virginica*), each described by four numerical features:

- `sepal_length`
- `sepal_width`
- `petal_length`
- `petal_width`

This project explores the latent structure of the data with **PCA** and **K-Means**, then trains and compares five supervised classifiers to predict the species.

---

## Project structure

```
IRIS FLOWER CLASSIFICATION/
├── iris_flower_classification.ipynb   # Main notebook (full analysis)
├── iris_data.csv                      # Dataset (150 samples, 4 features)
├── requirements.txt                   # Python dependencies
└── README.md                          # This file
```

---

## Workflow

1. **Data loading & inspection** — load the CSV, assign column names, check class balance
2. **Exploratory analysis** — feature correlations and distributions
3. **Data cleaning** — verify there are no missing or duplicate values
4. **Preprocessing** — train/test split (stratified) and feature scaling with `StandardScaler`
5. **Unsupervised analysis** — PCA biplot and explained variance
6. **Clustering** — K-Means with elbow and silhouette methods
7. **Supervised learning** — train and evaluate 5 classifiers
8. **Model comparison** — summary table and bar charts
9. **Conclusions**

---

## Results

All models achieve high accuracy (≥ 88%), confirming the dataset is largely linearly separable. The best performer was **KNN (k=10)**:

| Model | Accuracy | F1-score |
|---|---|---|
| **KNN Classifier** | **0.933** | **0.933** |
| AdaBoost | 0.911 | 0.911 |
| SVM | 0.911 | 0.911 |
| Neural Network (MLP) | 0.911 | 0.911 |
| Random Forest | 0.889 | 0.888 |

The unsupervised analysis (PCA + K-Means) is consistent with the supervised results: *setosa* is perfectly separable, while the misclassifications concentrate on the boundary between *versicolor* and *virginica*.

---

## Getting started

### Requirements

```bash
pip install -r requirements.txt
```

Dependencies: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`.

### Run the notebook

```bash
jupyter notebook iris_flower_classification.ipynb
```

Then run all cells from top to bottom.

---

## Tech stack

- **Python 3**
- **pandas / numpy** — data manipulation
- **scikit-learn** — preprocessing, PCA, K-Means, classifiers, metrics
- **matplotlib / seaborn** — visualization

---

## License

This project is released for educational purposes.
