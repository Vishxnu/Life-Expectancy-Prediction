# 🧠 Life Expectancy Prediction using Multiple Linear Regression

## 📊 Project Overview

This project analyzes the **Life Expectancy Dataset (WHO)** to identify the factors that influence life expectancy across different countries. Using **Multiple Linear Regression**, it predicts life expectancy based on various health, economic, and social indicators.

**Dataset:** [Life Expectancy (WHO) – Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

---

## 🎯 Objectives

* Analyze the correlation between socio-economic and health factors with life expectancy.
* Handle missing data efficiently for accurate modeling.
* Build and evaluate a **Multiple Linear Regression model**.
* Compare model performance with **Ridge** and **Lasso Regression**.

---

## 🧰 Tools & Libraries Used

| Category      | Libraries                 |
| ------------- | ------------------------- |
| Data Handling | `pandas`, `numpy`         |
| Visualization | `matplotlib`, `seaborn`   |
| Modeling      | `sklearn`                 |
| Evaluation    | `r2_score`, `RMSE`, `MAE` |
| Others        | `warnings`, `datetime`    |

---

## 🔍 Workflow Summary

### 1. Data Cleaning

* Loaded dataset and checked for null values.
* Replaced missing values using **median imputation**.
* Removed unnecessary columns.

### 2. Exploratory Data Analysis (EDA)

* Used **heatmaps** and **pairplots** to study feature relationships.
* Identified strong correlations between health indicators and life expectancy.

### 3. Feature Engineering

* Encoded categorical variables.
* Split dataset into **train (70%)** and **test (30%)** subsets.

### 4. Model Building

* Built baseline **Multiple Linear Regression model**.
* Compared results with **Ridge** and **Lasso Regression** for regularization.

### 5. Model Evaluation

| Model             | R² Score | RMSE   | MAE    |
| ----------------- | -------- | ------ | ------ |
| Linear Regression | 0.8316   | 3.9104 | 2.8904 |
| Ridge Regression  | 0.8316   | 3.9104 | 2.8902 |
| Lasso Regression  | 0.8316   | 3.9104 | 2.8897 |

### 6. Conclusion

* The model explains **~83%** of the variance in life expectancy.
* Factors like **GDP**, **BMI**, and **Education** have strong positive impacts.
* Regularization didn’t significantly change performance, indicating model stability.

---

## 📈 Key Insights

* Higher **education** and **income levels** are linked to greater life expectancy.
* **Immunization coverage** and **health expenditure** strongly influence longevity.
* Lifestyle and economic stability contribute significantly to life expectancy.

---

## 🚀 Future Enhancements

* Add **Polynomial Regression** for non-linear effects.
* Apply **Feature Selection** (RFE) for optimization.
* Experiment with **Random Forest** or **XGBoost** for better performance.

---


## 🧾 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

## 👨‍💻 Author

**Vishnu Raj**
📫 [LinkedIn](https://www.linkedin.com/in/vishxnu) | [GitHub](https://github.com/Vishxnu)

---

⭐ *If you like this project, don’t forget to give it a star on GitHub!*
