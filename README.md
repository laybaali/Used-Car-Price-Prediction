# Used Car Price Prediction

A machine learning project that predicts the resale price of a used car based on factors such as its current market price, kilometers driven, fuel type, seller type, transmission, ownership history, and vehicle age.

The project explores multiple regression algorithms, compares their predictive performance, and deploys the best-performing model through an interactive **Streamlit web application**.

## Project Overview

Estimating the resale value of a used car can be challenging because prices depend on several factors, including depreciation, vehicle condition, usage, and market demand.

This project uses historical car sales data to build a regression model that estimates a vehicle's selling price based on its characteristics.

**Objectives:**
- Explore and understand the factors influencing used car prices.
- Perform exploratory data analysis (EDA) and data preprocessing.
- Train and compare multiple regression models.
- Identify the best-performing model using the R² score.
- Deploy the trained model using Streamlit for interactive predictions.

## Tech Stack

| Category | Tools & Libraries |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Model Deployment | Streamlit |
| Model Serialization | Joblib |

## Dataset

The project uses a used car dataset containing **301 records and 9 columns**.

The dataset includes the following attributes:

| Feature | Description |
|---|---|
| Car_Name | Name of the car |
| Year | Year of manufacture |
| Selling_Price | Resale price of the car (target variable) |
| Present_Price | Current ex-showroom price |
| Kms_Driven | Total kilometers driven |
| Fuel_Type | Fuel type (Petrol, Diesel, CNG) |
| Seller_Type | Type of seller (Dealer, Individual) |
| Transmission | Transmission type (Manual, Automatic) |
| Owner | Number of previous owners |

*Note: The dataset file (`car data.csv`) is not currently included in this repository.*

## Project Workflow

### 1. Data Preprocessing
- Checked the dataset for missing values.
- Created a new feature, `Age`, using the manufacturing year.
- Removed the original `Year` column after feature creation.
- Applied label encoding to categorical variables.
- Filtered out selected high-value observations from the target variable.

### 2. Exploratory Data Analysis
Performed exploratory analysis to understand the dataset and identify patterns.

Visualizations included:
- Distribution plots of selling price, present price, kilometers driven, and car age.
- Count plots for fuel type, seller type, transmission, and car name.
- Boxplot analysis of
