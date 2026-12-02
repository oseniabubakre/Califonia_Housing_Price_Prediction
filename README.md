# Califonia_Housing_Price_Prediction
An end-to-end machine learning project focused on California housing price prediction using Python and Scikit-learn. Covers exploratory data analysis, data preprocessing, feature engineering, regression modelling, cross-validation, hyperparameter tuning, feature importance analysis, and model evaluation.
# California Housing Price Prediction

## Project Overview

This project focuses on predicting median house values in California using machine learning techniques. It explores an end-to-end supervised learning workflow, from data exploration and preprocessing to model training, hyperparameter optimization and evaluation.

The project was developed using Python and Scikit-learn, following practical concepts from *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* by Aurélien Géron.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy and Pandas
- Matplotlib
- Scikit-learn
- SciPy
- Joblib

## Project Workflow

### 1. Data Exploration and Visualization
- Loaded and examined the California Housing dataset.
- Explored data distributions, statistical summaries and missing values.
- Visualized relationships between housing features and median house values.
- Investigated geographical patterns and feature correlations.

### 2. Data Preprocessing
- Split the dataset into training and test sets.
- Handled missing values using median imputation.
- Applied one-hot encoding to categorical variables.
- Standardized numerical features.
- Built preprocessing pipelines to automate data transformation.

### 3. Feature Engineering
Created additional features to improve predictive performance, including:
- Rooms per household.
- Population per household.
- Bedrooms per room.

### 4. Model Development
Trained and compared three regression algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5. Model Evaluation and Cross-Validation
- Evaluated models using Mean Squared Error (MSE) and Root Mean Squared Error (RMSE).
- Applied cross-validation to assess model generalization.
- Compared training and validation errors to identify overfitting.

### 6. Hyperparameter Optimization
Used GridSearchCV to identify promising Random Forest hyperparameters by testing different combinations of:
- Number of estimators (trees).
- Maximum features considered at each split.
- Bootstrap sampling settings.

### 7. Feature Importance Analysis
Examined feature importance scores to identify the variables that contributed most to the Random Forest predictions.

### 8. Final Model Evaluation
Evaluated the selected model on the held-out test dataset using RMSE and calculated an approximate 95% confidence interval around the estimated RMSE.

## Key Learning Outcomes

This project provided practical experience in:

- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Feature engineering.
- Scikit-learn pipelines.
- Regression modelling.
- Cross-validation and overfitting analysis.
- Hyperparameter tuning.
- Feature importance interpretation.
- Model evaluation and statistical uncertainty.

## Project Files

- `California_Housing_Prediction.ipynb` – Jupyter Notebook containing the analysis, implementation, visualizations and model evaluation.

## Learning Resource

*Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* by Aurélien Géron.
