<h1 align="center">🧬 Life Expectancy Prediction using Multiple Linear Regression 🌍</h1>


<p align="center">
  <b>📊 A Data Science Project by <a href="https://github.com/Vishxnu">Vishnu Raj</a></b>
</p>

---

## 🌟 Project Overview

Life expectancy is a key indicator of a nation’s overall health and development. This project aims to **predict life expectancy** using **Multiple Linear Regression (MLR)** based on socio-economic and health factors.
Using the **WHO Life Expectancy Dataset**, we explore correlations, clean the data, visualize relationships, and build regression models for prediction.


---

## 🎯 Project Objectives

✅ Identify significant socio-economic and health predictors of life expectancy
✅ Build and evaluate a **Multiple Linear Regression** model
✅ Compare performance with **Ridge** and **Lasso Regression**
✅ Visualize patterns through **EDA** for clear interpretation

---

## ⚙️ Tools & Libraries Used

| Purpose       | Libraries                 |
| ------------- | ------------------------- |
| Data Handling | `pandas`, `numpy`         |
| Visualization | `matplotlib`, `seaborn`   |
| Modeling      | `scikit-learn`            |
| Evaluation    | `r2_score`, `RMSE`, `MAE` |
| Development   | Jupyter Notebook          |

---

## 📁 Dataset Information

📄 **Dataset:** [Life Expectancy (WHO) – Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)
🌍 **Records:** 2,930
🧩 **Features:** 22 (GDP, BMI, Schooling, Status, etc.)
🎯 **Target Variable:** Life Expectancy


---

## 🧹 Data Preprocessing Steps

✔ Replaced missing values using **median imputation**
✔ Encoded categorical variables (Status: Developed/Developing)
✔ Handled outliers using IQR
✔ Split data into **70% Train** and **30% Test** using `train_test_split`

---

## 📊 Exploratory Data Analysis (EDA)

Explored patterns between health and economic indicators:

* Correlation heatmaps 📈
* Pairplots for relationships 👥
* Schooling,Diphtheria Immunization  as key drivers

<p align="center">
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOWZ0bDUzYm41OTI4dmRhbTh6NHRjeTRmOXk3aWVvZm45YmpqZzJ2bSZlcD12MV9naWZzX3NlYXJjaCZjdD1n/Q7dgdKSHkhkN1DXTfW/giphy.gif" width="600px" alt="Heatmap Animation">
</p>

---

## 🧮 Model Development

| Model             | R²     | RMSE   | MAE    |
| ----------------- | ------ | ------ | ------ |
| Linear Regression | 0.8316 | 3.9104 | 2.8904 |
| Ridge Regression  | 0.8316 | 3.9104 | 2.8902 |
| Lasso Regression  | 0.8316 | 3.9104 | 2.8897 |


---

## 🧠 Key Insights

💡 Higher **education levels** and **income** = higher life expectancy.
💡 **Schooling**, **Health Expenditure**, and **Diphtheria Immunization** strongly correlate.
💡 Regularization (Ridge/Lasso) provided stable, consistent results.

</p>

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

## 🏁 Conclusion

✅ Achieved **R² ≈ 0.83**, showing strong predictive power
✅ Proved education, economy, and healthcare as vital for longer lives
✅ Demonstrated MLR’s simplicity and interpretability in social datasets

<p align="center">
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExNjNvdzdka3N1b2duZ2hvbG5yY2pudHVvNnA0Y3h6YzI3NjhjMnczMCZlcD12MV9naWZzX3NlYXJjaCZjdD1n/du3J3cXyzhj75IOgvA/giphy.gif" width="250px" alt="Conclusion Animation">
</p>

---

## 🙌 Author

**👨‍💻 Vishnu Raj**
🎓 *Data Science Project*
💼 [GitHub](https://github.com/Vishxnu) | [LinkedIn](https://linkedin.com/in/vishxnu) | 📧 [vishnuskillx@gmail.com](mailto:vishnuskillx@gmail.com)

<p align="center">
  <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExdDBkcTRsbjRuN2dqbWwzazRncTVhcG1oZ2x6cG9hN3ZyYWZsZ2d2NiZlcD12MV9naWZzX3NlYXJjaCZjdD1n/Or0zPlivgpncdPFOwN/giphy.gif" width="200px" alt="Thank You GIF">
</p>

---

⭐ *If you found this project helpful, please give it a star!* ⭐
