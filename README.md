# Used Car Price Prediction

A machine learning project that predicts the resale price of a used car based on factors such as its current market price, kilometers driven, fuel type, seller type, transmission, ownership history, and vehicle age.

The project explores multiple regression algorithms, compares their predictive performance, and deploys the best-performing model through an interactive Streamlit web application.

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
- Boxplot analysis of selling prices.
- Pairplot to explore relationships between numerical variables.
- Correlation heatmap to examine feature relationships.

### 3. Model Development

Four regression algorithms were trained and evaluated:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

The dataset was divided into training and testing sets using an 80:20 split.

### 4. Model Evaluation

The models were compared using the R² score on the test dataset.

| Model | R² Score |
|---|---:|
| Linear Regression | 0.6791 |
| Random Forest Regressor | 0.7201 |
| Gradient Boosting Regressor | 0.8667 |
| XGBoost Regressor | **0.8887** |

XGBoost achieved the highest R² score of approximately **0.889** and was selected for the prediction application.

### 5. Feature Importance

The XGBoost model's feature importance analysis indicated that:

- `Present_Price` was the most influential feature.
- `Age` was the second most influential feature.
- Other features included kilometers driven, fuel type, seller type, transmission, and previous ownership.

These importance scores describe the model's reliance on features and should not be interpreted as causal relationships.

## Streamlit Application

The trained XGBoost model was integrated into a Streamlit application that allows users to enter vehicle details and obtain an estimated resale price.

**Application inputs:**
- Present price
- Kilometers driven
- Fuel type
- Seller type
- Transmission
- Number of previous owners
- Year of manufacture

The application calculates vehicle age from the manufacturing year and uses the trained model to generate a predicted selling price.

## Repository Structure

```text
Used-Car-Price-Prediction/
│
├── FY_Project.ipynb       # Data analysis, preprocessing and model training
├── Car_Price_Predictor.py # Streamlit application
├── xgb_model.json         # Saved XGBoost model
└── README.md              # Project documentation
```

## Running the Application Locally

### 1. Clone the repository

```bash
git clone https://github.com/laybaali/Used-Car-Price-Prediction.git
cd Used-Car-Price-Prediction
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost streamlit joblib
```

### 3. Configure the model path

Ensure that the application points to the correct location of `xgb_model.json`. A relative path is recommended so the project can run on different systems.

### 4. Launch the Streamlit application

```bash
streamlit run Car_Price_Predictor.py
```

## Key Learnings

- Understanding and preprocessing real-world tabular data.
- Performing exploratory data analysis to identify patterns and relationships.
- Implementing and comparing multiple regression algorithms.
- Evaluating model performance using R² scores.
- Interpreting feature importance from an ensemble model.
- Integrating a trained machine learning model into a Streamlit application.

## Limitations and Future Improvements

- Include the original dataset or provide a clear source and download instructions.
- Use a consistent reference year when calculating vehicle age during training and prediction.
- Implement cross-validation for more robust model evaluation.
- Evaluate models using additional metrics such as MAE and RMSE.
- Perform systematic hyperparameter tuning.
- Improve model deployment portability by using relative file paths.
- Add input validation and improve the application's user interface.

## Author

**Layba Ali**

- GitHub: [@laybaali](https://github.com/laybaali)

