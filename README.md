# Linear-Regression
# 🏠 House Price Prediction Using Linear Regression

## 📌 Project Overview

This project is part of **Task 3 – AI & ML Internship at Elevate Labs**.

The objective of this project is to implement and understand **Simple Linear Regression and Multiple Linear Regression** using Python and Scikit-learn.

A Housing Dataset is used to develop machine learning models that predict house prices based on different property characteristics, such as area, number of bedrooms, bathrooms, stories, parking facilities, and other features.

The project covers data exploration, preprocessing, model development, evaluation, and visualization.

## 🎯 Objectives

- Understand the fundamentals of Linear Regression.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the housing dataset.
- Convert categorical variables into numerical representations.
- Implement Simple Linear Regression.
- Implement Multiple Linear Regression.
- Split the dataset into training and testing sets.
- Evaluate model performance using MAE, MSE, and R² Score.
- Visualize predictions and interpret model coefficients.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Google Colab | Development environment |
| Git & GitHub | Version control and project hosting |

## 📂 Dataset Description

**Dataset:** Housing.csv

The project uses a housing dataset containing 545 records and 13 columns.

The dataset includes different characteristics of residential properties.

### Dataset Features

| Feature | Description |
|---|---|
| price | Target variable – House price |
| area | Total area of the house |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| mainroad | Whether the property is connected to the main road |
| guestroom | Availability of a guest room |
| basement | Availability of a basement |
| hotwaterheating | Availability of hot water heating |
| airconditioning | Availability of air conditioning |
| parking | Number of parking spaces |
| prefarea | Whether the property is in a preferred area |
| furnishingstatus | Furnishing condition of the property |

**Target Variable:** `price`

The objective is to predict the house price using the available property features.

## 🔍 Project Implementation

### 1. Importing Libraries

Imported the necessary Python libraries for data analysis, visualization, preprocessing, machine learning, and model evaluation.

### 2. Loading the Dataset

- Uploaded and extracted the Housing.csv dataset.
- Loaded the dataset using Pandas.
- Displayed the first five records.
- Checked dataset dimensions, column names, and data types.

### 3. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the structure and characteristics of the dataset.

The following analyses were performed:

- Dataset shape and information.
- Statistical summary using `describe()`.
- Missing value analysis.
- Duplicate record detection.
- House price distribution visualization.
- House area vs. house price scatter plot.
- Correlation heatmap to understand relationships between numerical variables.

### 4. Data Preprocessing

Prepared the dataset for machine learning.

- Separated independent variables (X) and dependent variable (y).
- Selected `price` as the target variable.
- Identified numerical and categorical features.
- Converted categorical variables into numerical format using Pandas `get_dummies()`.
- Used `drop_first=True` to avoid redundant dummy variables.

### 5. Train-Test Splitting

Split the dataset into training and testing sets using Scikit-learn's `train_test_split()`.

- Training data: 80%
- Testing data: 20%
- Random state: 42

This allows the models to be evaluated using unseen data.

### 6. Simple Linear Regression

Implemented Simple Linear Regression using:

- Independent variable: `area`
- Dependent variable: `price`

The model learns the relationship between house area and house price.

The mathematical representation is:

`y = mx + c`

Where:
- y = Predicted house price
- x = House area
- m = Slope (coefficient)
- c = Intercept

### 7. Multiple Linear Regression

Implemented Multiple Linear Regression using all available preprocessed input features.

The model considers multiple property characteristics to predict house prices.

The mathematical representation is:

`y = b0 + b1x1 + b2x2 + ... + bnxn`

This model helps understand how multiple independent variables contribute to the prediction.

### 8. Model Evaluation

Evaluated model performance using the following regression metrics:

**Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted values.

**Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted values. Larger prediction errors receive greater penalties.

**R² Score (Coefficient of Determination)**

Measures how much variation in the target variable is explained by the regression model.

These metrics help compare the performance of Simple and Multiple Linear Regression.

### 9. Data Visualization

Used Matplotlib and Seaborn to visualize:

- Distribution of house prices.
- Relationship between house area and price.
- Correlation between numerical features.
- Actual vs. predicted house prices.
- Regression line for Simple Linear Regression.

### 10. Model Interpretation

Examined regression coefficients and the intercept to understand how input features influence predicted house prices.

## 📊 Evaluation Metrics

The models are evaluated using:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute prediction error |
| MSE | Penalizes larger prediction errors |
| R² Score | Measures the explanatory power of the model |


