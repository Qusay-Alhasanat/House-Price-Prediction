# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict house prices using Machine Learning techniques based on property characteristics and location information.

The dataset contains housing information such as:

* Living Area
* Lot Size
* Number of Bedrooms
* Number of Bathrooms
* House Condition
* Waterfront Status
* View Quality
* Property Location

The objective is to build and compare multiple machine learning models to estimate house prices accurately and identify the factors that influence property values the most.

---

# 🎯 Business Problem

House prices are influenced by multiple factors including location, size, condition, and neighborhood characteristics.

Accurate house price prediction can help:

* Buyers estimate fair property values
* Sellers determine competitive listing prices
* Real estate companies analyze market trends
* Investors identify potential opportunities

This project focuses on developing a machine learning solution capable of predicting house prices using available housing features.

---

# 📊 Dataset Information

### Dataset Source

Kaggle Housing Dataset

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

The project follows a complete end-to-end Data Science workflow:

## 1. Business Understanding

* Defined project objectives
* Identified prediction target
* Understood the real estate business context

---

## 2. Data Understanding

Performed:

* Dataset inspection
* Data type analysis
* Statistical summaries
* Feature exploration

### Key Findings

* No missing values
* Multiple numerical and categorical features
* Target variable is house price
* Presence of invalid and extreme values requiring investigation

---

## 3. Data Cleaning

Several data-quality issues were identified and addressed.

### Removed

#### Invalid Records

* Houses with `price = 0`

#### Extreme Outliers

Two highly suspicious properties were removed:

* Price ≈ $12.9 Million
* Price ≈ $26.5 Million

These properties exhibited unrealistic relationships between house characteristics and selling price and were treated as probable data-quality issues.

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

#### Log Transformation

```python
log_price = np.log1p(price)
```

Applied logarithmic transformation to reduce target skewness and improve model stability.

---

#### House Age

```python
house_age = sale_year - yr_built
```

Represents the age of the property at the time of sale.

---

#### City Encoding

Target Encoding was applied to transform city information into a numerical feature.

Each city was represented by its average house price calculated from the training set only.

---

#### Renovation Indicator

```python
is_renovated
```

Binary feature:

* 1 = Renovated
* 0 = Not Renovated

---

#### Date Features

Extracted:

* sale_year
* month

---

## Data Leakage Prevention

To ensure realistic model evaluation, Target Encoding was performed after the train-test split.

City average prices were calculated using training data only and then applied to both training and testing sets.

This prevents information leakage from the test set into the training process.

---

# 🤖 Machine Learning Models

Three regression models were trained and compared.

---

## 1. Linear Regression

Baseline model.

### Results

| Metric | Value |
| ------ | ----- |
| MAE    | 0.226 |
| RMSE   | 0.307 |
| R²     | 0.693 |

---

## 2. Random Forest Regressor

### Results

| Metric | Value |
| ------ | ----- |
| MAE    | 0.193 |
| RMSE   | 0.281 |
| R²     | 0.744 |

---

## 3. XGBoost Regressor ⭐

Best performing model.

### Results

| Metric | Value |
| ------ | ----- |
| MAE    | 0.187 |
| RMSE   | 0.266 |
| R²     | 0.770 |

---

# 🏆 Best Model

## XGBoost Regressor

### Performance

| Metric | Value |
| ------ | ----- |
| MAE    | 0.187 |
| RMSE   | 0.266 |
| R²     | 0.770 |

The model explains approximately 77% of the variance in house prices.

---

# 📈 Feature Importance Analysis

Feature importance was analyzed using Random Forest.

### Top Features

| Rank | Feature      |
| ---- | ------------ |
| 1    | sqft_living  |
| 2    | city_encoded |
| 3    | sqft_lot     |
| 4    | house_age    |
| 5    | yr_built     |

---

## Key Insight

The most influential factors affecting house prices were:

* Property size
* Location
* Property age

Living area and location together account for the majority of the model's predictive power.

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

### Insight 6

Data quality and feature engineering contributed more to performance improvements than changing algorithms alone.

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

```text
House_Price_Prediction/

├── data/
├── notebooks/
├── images/
├── README.md
├── requirements.txt
└── model_results.md
```

---

# 🚀 Version 2 Roadmap

Future improvements planned:

* Cross Validation
* Hyperparameter Tuning
* Advanced Feature Engineering
* Feature Selection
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
* Data Leakage Prevention
* Machine Learning Workflow Design

---

# ✅ Final Result

This project successfully developed a reliable machine learning solution for house price prediction while following a complete end-to-end Data Science workflow.

The project serves as Version 1 of a larger roadmap that will continue with model optimization, validation, and deployment in future versions.
