# Food Delivery Time Prediction

A machine learning project that predicts food delivery time based on factors such as distance, weather conditions, traffic level, time of day, vehicle type, preparation time, and courier experience.

## Project Overview

The goal of this project is to build a machine learning model that can estimate the delivery time of a food order using various delivery-related factors.

The project includes data cleaning, exploratory data analysis (EDA), feature encoding, model training, model evaluation, visualization, and prediction on new orders.

## Dataset Features

The dataset contains the following features:

- Distance_km
- Weather
- Traffic_Level
- Time_of_Day
- Vehicle_Type
- Preparation_Time_min
- Courier_Experience_yrs
- Delivery_Time_min

`Delivery_Time_min` is the target variable that the model predicts.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Exploratory Data Analysis

EDA was performed to understand the relationships between different delivery factors and delivery time.

Some of the major observations were:

- Delivery time generally increases as delivery distance increases.
- Preparation time has a positive relationship with delivery time.
- Traffic conditions influence delivery time.
- Weather conditions such as snow, fog, and rain can increase delivery time.
- Courier experience has a small negative relationship with delivery time.

## Machine Learning Models

Two regression models were trained and evaluated:

1. Linear Regression
2. Random Forest Regressor

### Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 5.90 | 8.83 | 0.8262 |
| Random Forest Regressor | 7.14 | 10.32 | 0.7625 |

Linear Regression achieved the best performance and was selected as the final model.

## Model Evaluation

The final Linear Regression model achieved:

- MAE: 5.90 minutes
- RMSE: 8.83 minutes
- R² Score: 0.8262

This means the model explains approximately 82.6% of the variation in delivery time in the test data.

## Visualizations

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### Actual vs Predicted Delivery Time

![Actual vs Predicted](images/actual_vs_predicted.png)

## Sample Prediction

Example order:

- Distance: 8 km
- Weather: Rainy
- Traffic Level: High
- Time of Day: Evening
- Vehicle Type: Bike
- Preparation Time: 15 minutes
- Courier Experience: 3 years

Predicted delivery time:

**59.53 minutes**

## Project Structure

Delivery-time-prediction/
- Data/ - Dataset
- notebooks/ - Jupyter Notebook
- models/ - Saved machine learning model and feature columns
- images/ - Project visualizations
- README.md - Project documentation

## Conclusion

The project demonstrates an end-to-end machine learning workflow for predicting food delivery time. Linear Regression performed better than Random Forest on the test data and was selected as the final prediction model.

The trained model was saved using Joblib and can be reused to make predictions for new delivery orders.