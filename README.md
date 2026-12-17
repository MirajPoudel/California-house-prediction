# California Housing Price Prediction

A machine learning regression project focused on predicting median house values in California using demographic, geographical, and housing-related features.

The project explores data preprocessing, feature transformation, categorical encoding, regression models, and model evaluation using Scikit-learn.

## 🎯 Project Objective

The objective is to develop a machine learning model that predicts the median house value of California districts based on different housing and demographic characteristics.

This project focuses on building a complete machine learning workflow, from exploratory data analysis to model evaluation.

## 📊 Dataset

**Source:** [Kaggle – California Housing Prices](https://www.kaggle.com/datasets/camnugent/california-housing-prices)

The dataset is based on the 1990 California Census.

| Description | Value |
|---|---:|
| Total records | 20,640 |
| Total columns | 10 |
| Numerical features | 9 |
| Categorical features | 1 |
| Target variable | `median_house_value` |

Each row represents a California district (census block group), not an individual house.

### Features Description

| Feature | Description |
|---|---|
| `longitude` | Geographic longitude |
| `latitude` | Geographic latitude |
| `housing_median_age` | Median age of houses in the district |
| `total_rooms` | Total rooms in the district |
| `total_bedrooms` | Total bedrooms in the district |
| `population` | Total population in the district |
| `households` | Number of households |
| `median_income` | Median household income |
| `ocean_proximity` | Distance category relative to the ocean |
| `median_house_value` | Target: median house value |

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 🔍 Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Understanding dataset structure and data types.
- Identifying missing values.
- Analyzing numerical feature distributions.
- Exploring categorical features.
- Studying correlations between numerical features.
- Understanding relationships between features and the target variable.

### 2. Data Preprocessing

- Separating features and target variables.
- Handling missing values using `SimpleImputer`.
- Scaling numerical features using `StandardScaler`.
- Encoding categorical features using `OneHotEncoder`.
- Using `ColumnTransformer` for different preprocessing operations.
- Building reusable preprocessing pipelines using `Pipeline`.

### 3. Feature Engineering

- Exploring relationships between housing features.
- Investigating potentially useful features.
- Understanding feature importance.
- Exploring transformations to improve model performance.

### 4. Model Development

Experimenting with regression algorithms to predict median house values.

Models to explore:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5. Model Evaluation

Evaluating regression performance using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Cross-validation


## 💡 Key Learning Outcomes

Through this project, I explored:

- Exploratory Data Analysis.
- Handling missing values.
- Numerical and categorical preprocessing.
- Feature scaling and encoding.
- Scikit-learn Pipeline and ColumnTransformer.
- Building regression models.
- Understanding regression evaluation metrics.
- Cross-validation.
- Feature selection and feature importance.

## 🚀 Future Improvements

- Perform hyperparameter tuning.
- Experiment with ensemble regression models.
- Apply feature
