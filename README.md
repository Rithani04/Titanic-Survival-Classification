# Titanic Survival Prediction 🚢

This project is a machine learning classification task based on the famous **Titanic dataset** from Kaggle.  
The objective is to predict whether a passenger survived the Titanic disaster using demographic and socio-economic features.

This repository contains the complete workflow including **Exploratory Data Analysis (EDA)**, **feature engineering**, **handling class imbalance**, **model training**, and **evaluation**.

---

## 📌 Problem Statement

Build a machine learning model that predicts passenger survival (`Survived = 1`) or death (`Survived = 0`) based on available passenger information such as age, gender, ticket class, fare, and family relationships.

---

## 📊 Dataset Overview

- **Source**: Kaggle – Titanic: Machine Learning from Disaster  
- **Total samples**: 891  
- **Target variable**: `Survived`
- **Features**:
  - Numerical: `Age`, `Fare`, `SibSp`, `Parch`
  - Categorical: `Sex`, `Embarked`, `Pclass`
- **Challenges**:
  - Missing values (Age, Embarked)
  - Categorical features
  - Class imbalance between survived and non-survived passengers

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:
- Survival rate analysis based on **gender**, **passenger class**, and **age**
- Distribution analysis of numerical features
- Correlation analysis between features and target variable
- Visualization using **Matplotlib** and **Seaborn**

Key insights:
- Females had a significantly higher survival rate
- First-class passengers survived more than third-class passengers
- Children had better survival chances compared to older passengers

---

## 🛠 Feature Engineering & Preprocessing

- Handled missing values using statistical methods
- Converted categorical features using encoding techniques
- Binned continuous features like `Age` using discretization
- Scaled numerical features using `StandardScaler`
- Addressed **class imbalance** to improve model fairness

All preprocessing steps were implemented using **Scikit-learn Pipelines** to avoid data leakage.

---

## 🤖 Models Implemented

Multiple classification models were trained and compared:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- XGBoost Classifier

Hyperparameter tuning was performed using:
- `GridSearchCV`
- `StratifiedKFold` cross-validation

---

## 🧪 Libraries & Tools Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

