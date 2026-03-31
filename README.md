# 🏠 House Price Prediction using Machine Learning

## 🚀 Project Overview

Developed an end-to-end **machine learning regression system** to accurately predict residential property prices using structured housing data.

This project emphasizes:

* Robust **feature engineering**
* Systematic **model experimentation**
* Building a **scalable and interpretable ML pipeline**

Built on the Kaggle *House Prices: Advanced Regression Techniques* dataset, the model achieves strong predictive performance and demonstrates real-world applicability.

---

## 📊 Dataset

* **Source:** Kaggle – House Prices Dataset
* **Features:** 79 explanatory variables
* Includes property characteristics like area, location, quality, and amenities

---

## 🎯 Key Results

* **Best Model:** Gradient Boosting Regressor
* **Evaluation Metric:** R² Score
* **Achieved Performance:** **0.87+ R² Score**

---

## 🧠 ML Pipeline Architecture

### 1. Exploratory Data Analysis (EDA)

* Distribution analysis using histograms and boxplots
* Correlation heatmaps to identify feature relationships
* Missing data pattern analysis

### 2. Data Preprocessing

* Missing value imputation (mean, median, domain-based)
* One-hot encoding for categorical variables
* Feature scaling using standardization

### 3. Feature Engineering

* Log transformation for skewed features
* Creation of derived attributes
* Removal of redundant and low-importance features

### 4. Model Experimentation

Evaluated multiple regression models:

* Linear Regression
* Support Vector Regressor (SVR)
* KNN Regressor
* Decision Tree
* Random Forest
* Gradient Boosting
* XGBoost
* MLP Regressor

✔ Used **cross-validation** for reliable model comparison

---

## 🏆 Final Model Selection

* **GradientBoostingRegressor** chosen
* Provides optimal trade-off between **bias and variance**
* Captures complex non-linear relationships effectively

---

## 📁 Project Structure

```
House-Price-Prediction/
│── house_price_prediction.ipynb   # Full ML workflow
│── gbr.pkl                        # Trained model
│── submission.csv                 # Predictions
│── README.md
```

---

## ⚙️ Tech Stack

* **Language:** Python
* **Libraries:** NumPy, Pandas, Scikit-learn
* **Visualization:** Matplotlib, Seaborn
* **Advanced Models:** XGBoost

---

## 📈 Real-World Applications

* Real estate price estimation systems
* Property valuation tools
* Integration into web apps (Flask/Django)
* API-based prediction services

---

## 🔬 Key Learnings

* Importance of **feature engineering in tabular ML**
* Comparative analysis of multiple regression algorithms
* Practical understanding of **model selection & evaluation**
* Handling real-world noisy datasets

---

## ⭐ Highlights for Recruiters

✔ End-to-end ML pipeline development
✔ Strong model experimentation and evaluation
✔ Clean, modular, and reproducible workflow
✔ Focus on both **performance and interpretability**

---

## 👤 Author

**Kartikey Chaturvedi**
B.Tech (IT) | Machine Learning & Software Development

GitHub: https://github.com/Kartikeyji17

---

## ⚠️ Note

This project is developed for educational purposes and demonstrates applied machine learning concepts on real-world datasets.
