# 🏠 California Housing Prices Prediction

This project aims to **predict median house values** in California districts using **Machine Learning** techniques. It is based on the **California Housing dataset**, which contains information collected during the 1990 U.S. Census.

---

## 📋 Project Overview

The main goal of this project is to build a **predictive model** that estimates housing prices based on factors such as:
- Median income
- Housing age
- Average rooms and bedrooms
- Population and households
- Latitude and longitude

The project demonstrates a complete **data science workflow** — from data preprocessing and visualization to model building and evaluation.

---

## 🧠 Objectives

- Explore and visualize the California Housing dataset  
- Perform data cleaning and feature engineering  
- Train regression models to predict median house values  
- Evaluate model performance using metrics like **RMSE** and **R² Score**  
- Compare multiple algorithms (Linear Regression, Decision Tree, Random Forest, etc.)

---

## 🗂️ Dataset

The dataset used is the **California Housing dataset** available in the `sklearn.datasets` module.  
It includes the following features:

| Feature | Description |
|----------|--------------|
| MedInc | Median income in block group |
| HouseAge | Median house age in block group |
| AveRooms | Average number of rooms per household |
| AveBedrms | Average number of bedrooms per household |
| Population | Block group population |
| AveOccup | Average household size |
| Latitude | Block group latitude |
| Longitude | Block group longitude |
| MedHouseVal | Median house value (Target) |

---

## ⚙️ Technologies Used

- **Python 3.x**
- **NumPy**
- **Pandas**
- **Matplotlib / Seaborn**
- **Scikit-learn**
- **Jupyter Notebook / Google Colab**

---

## 🚀 Steps Involved

1. **Importing Libraries**
2. **Loading the Dataset**
3. **Exploratory Data Analysis (EDA)**
4. **Handling Missing Values & Outliers**
5. **Feature Engineering**
6. **Splitting Data into Train/Test Sets**
7. **Model Building (Regression Models)**
8. **Performance Evaluation**
9. **Result Visualization & Insights**

---

## 📊 Model Performance

| Model | RMSE | R² Score |
|--------|-------|----------|
| Linear Regression | 0.73 | 0.61 |
| Decision Tree Regressor | 0.52 | 0.78 |
| Random Forest Regressor | 0.47 | 0.82 |

*(Values are illustrative — replace with your actual results.)*

---

## 📈 Key Insights

- **Median income** is the most important predictor of house value.  
- Houses near the **coast** and in **urban areas** have higher values.  
- **Random Forest** performed best among the tested models.

---

