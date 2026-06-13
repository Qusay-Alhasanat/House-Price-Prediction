# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict house prices using machine learning techniques.

The dataset contains housing information such as:

* Living Area
* Lot Size
* Number of Bedrooms
* Number of Bathrooms
* House Condition
* Waterfront Status
* View Quality
* Location Information

The objective is to build and compare multiple machine learning models to estimate house prices accurately and identify the factors that influence property values the most.

---

# 🎯 Business Problem

House prices are influenced by many factors including location, size, condition, and neighborhood characteristics.

Accurate house price prediction can help:

* Buyers estimate fair property values
* Sellers determine competitive listing prices
* Real estate companies analyze market trends
* Investors identify potential opportunities

This project focuses on developing a machine learning solution for predicting house prices based on available housing features.

---

# 📊 Dataset Information

Dataset Source: Kaggle

### Original Dataset

* Rows: 4,600
* Features: 18

### Target Variable

* `price`

### Main Features

* bedrooms
* bathrooms
* sqft_living
* sqft_lot
* floors
* waterfront
* view
* condition
* yr_built
* city
* statezip

---

# 🔍 Project Workflow

The project was completed using a complete Data Science workflow:

## 1. Business Understanding

* Defined project objectives
* Identified prediction target
* Understood real estate business context

---

## 2. Data Understanding

Performed:

* Dataset inspection
* Data type analysis
* Statistical summaries
* Feature exploration

Key findings:

* No missing values
* Multiple numerical and categorical features
* Target variable: house price

---

## 3. Data Cleaning

Several data quality issues were identified and addressed.

### Removed:

#### Invalid Records

* Houses with price = 0

#### Extreme Outliers

Two highly suspicious properties were removed:

* Price ≈ $12.9 Million
* Price ≈ $26.5 Million

These records showed unrealistic relationships between price and property characteristics and were treated as probable data-quality issues.

---

## 4. Exploratory Data Analysis (EDA)

Performed:

* Price distribution analysis
* Outlier investigation
* Correlation analysis
* Feature relationship analysis

### Main Findings

* House prices are positively skewed.
* Most houses fall between $300K and $600K.
* Living area strongly influences house prices.
* Location plays a major role in property valuation.

---

## 5. Feature Engineering

Several new features were created to improve model performance.

### Created Features

#### log_price

Applied logarithmic transformation to reduce skewness.

#### house_age

Calculated property age using:

house_age = year - yr_built

#### city_encoded

Target-based encoding using average city price.

#### is_renovated

Binary indicator:

* 1 = Renovated
* 0 = Not Renovated

#### Date Features

Extracted:

* year
* month

---

# 🤖 Machine Learning Models

Three models were trained and compared.

## 1. Linear Regression

Used as the baseline model.

### Results

* MAE = 0.224
* RMSE = 0.306
* R² = 0.696

---

## 2. Random Forest Regressor

### Results

* MAE = 0.195
* RMSE = 0.282
* R² = 0.742

---

## 3. XGBoost Regressor ⭐

Best performing model.

### Results

* MAE = 0.188
* RMSE = 0.269
* R² = 0.765

---

# 🏆 Best Model

## XGBoost Regressor

Performance:

| Metric | Value |
| ------ | ----- |
| MAE    | 0.188 |
| RMSE   | 0.269 |
| R²     | 0.765 |

XGBoost achieved the highest predictive performance among all tested models.

---

# 📈 Feature Importance Analysis

Using Random Forest Feature Importance:

### Top Features

| Rank | Feature      |
| ---- | ------------ |
| 1    | sqft_living  |
| 2    | city_encoded |
| 3    | sqft_lot     |
| 4    | house_age    |
| 5    | yr_built     |

### Key Insight

The most influential factors affecting house prices were:

* Property size
* Location
* Property age

---

# 📊 Key Project Insights

### Insight 1

Living area is the strongest predictor of house prices.

### Insight 2

Location significantly affects property value.

### Insight 3

Feature engineering improved predictive performance.

### Insight 4

Tree-based models outperformed Linear Regression.

### Insight 5

XGBoost delivered the best overall results.

---

# 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Jupyter Notebook

---

# 📂 Project Structure

House_Price_Prediction/

├── data/

├── notebooks/

├── images/

├── README.md

├── requirements.txt

└── model_results.md

---

# 🚀 Version 2 Roadmap

Future improvements planned:

* Cross Validation
* Hyperparameter Tuning
* Advanced Feature Engineering
* Additional Model Experiments
* Improved Location Encoding
* Model Optimization

---

# 🌐 Future Deployment

Planned deployment steps:

* Build an interactive Streamlit dashboard
* Create a prediction API using FastAPI
* Deploy the model online
* Enable real-time house price predictions

---

# 📚 What I Learned

Through this project I practiced:

* Data Cleaning
* Exploratory Data Analysis
* Feature Engineering
* Regression Modeling
* Model Evaluation
* Residual Analysis
* Feature Importance Analysis
* Machine Learning Workflow Design

This project represents a complete end-to-end Machine Learning pipeline for a real-world regression problem.
