# Food Delivery Analytics: End-to-End Data Analysis Project

## Project Overview

This project performs an end-to-end analysis of food delivery operations using Python. The objective is to analyze delivery partner performance, operational factors, and customer ratings to generate actionable business insights. The project covers the complete data analytics lifecycle, including data cleaning, exploratory data analysis (EDA), feature engineering, statistical hypothesis testing, machine learning.

---

## Business Problem

Food delivery companies need to understand the factors affecting delivery partner ratings and operational efficiency. This project analyzes delivery data to identify patterns related to traffic conditions, weather, delivery distance, city-wise performance, and customer satisfaction.

---

## Dataset Information

**Dataset Size:** 11,399 records

### Features

* Delivery Person Age
* Delivery Person Ratings
* Restaurant Location
* Delivery Location
* Weather Conditions
* Road Traffic Density
* Vehicle Condition
* Type of Order
* Multiple Deliveries
* City
* Order Time
* Pickup Time

---

## Project Workflow

### 1. Data Cleaning

* Handled missing values
* Converted object columns to appropriate data types
* Treated categorical and numerical features
* Identified and analyzed outliers

### 2. Feature Engineering

* Created delivery distance using the Haversine Formula
* Extracted peak-hour information from order timestamps
* Generated additional operational features

### 3. Exploratory Data Analysis (EDA)

#### Univariate Analysis

* Distribution of ratings
* Age distribution
* Distance distribution

#### Bivariate Analysis

* City vs Ratings
* Distance vs Ratings
* Traffic Density vs Distance

#### Multivariate Analysis

* Correlation Analysis
* City, Traffic, and Rating relationships

### 4. Statistical Analysis

The following statistical tests were performed:

* Z-Test
* Independent T-Test
* ANOVA
* Chi-Square Test

### 5. Machine Learning

Model Used:

* Random Forest Regressor

Evaluation Metrics:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score

Feature Importance analysis was performed to identify key factors influencing delivery partner ratings.

---

## Key Insights

* Average delivery partner rating was approximately 4.63.
* Delivery ratings are generally high across all cities.
* Peak and non-peak hours showed no significant difference in delivery distance.
* Delivery partner ratings varied significantly across cities.
* Traffic density showed a significant association with city.
* Operational factors partially explain rating variation, while customer behavior and external factors also influence ratings.

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Statsmodels
* Scikit-learn

---

## Project Structure

```text
Food_Delivery_Analytics/
│
├── Dataset/
|   ├──FoodDelivery.csv 
├── notebooks/
│   ├── food_delivery_analytics.ipynb
│
└── README.md
```

---

## Future Improvements

* Incorporate real-time delivery tracking data
* Build advanced predictive models
* Deploy an interactive web dashboard
* Integrate geospatial visualization using Folium or Plotly Maps

---

## Author

S. Gayathri

B.Tech – Artificial Intelligence & Data Science
