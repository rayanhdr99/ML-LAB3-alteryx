# ML-LAB3-alteryx

## Real Estate Price Prediction using Linear Regression

This repository contains an Alteryx workflow for predicting real estate prices using linear regression analysis.

### Project Overview

This project implements a machine learning workflow that:
- Analyzes real estate data with multiple features
- Performs correlation analysis to identify key predictive variables
- Trains a linear regression model to predict property prices
- Evaluates model performance on test data

### Files in this Repository

- `Rayan Haidar-ML-LAB3.yxmd` - Alteryx workflow file containing the complete ML pipeline
- `final_real_estate.csv` - Dataset containing real estate property information

### Dataset Features

The dataset includes the following variables:
- **price** (Target variable) - Property sale price
- **year_sold** - Year the property was sold
- **property_tax** - Annual property tax
- **insurance** - Insurance cost
- **beds** - Number of bedrooms
- **baths** - Number of bathrooms
- **sqft** - Square footage
- **year_built** - Year the property was built
- **lot_size** - Size of the lot
- **basement** - Basement indicator
- **Age** - Age of the property
- **Popular_Home** - Indicator for popular home type
- **Recession_Period** - Indicator if sold during recession
- **Bunglow** - Property type indicator
- **Condo** - Property type indicator

### Workflow Steps

1. **Data Input**: Load the real estate dataset
2. **Data Type Conversion**: Convert all fields to appropriate data types (Int64)
3. **Correlation Analysis**: Analyze relationships between features and price using Pearson correlation
4. **Train-Test Split**: Split data into 80% training and 20% testing sets
5. **Model Training**: Train linear regression model on training data
6. **Prediction**: Generate predictions on test data
7. **Error Calculation**: Calculate absolute error between predictions and actual prices
8. **Evaluation**: Review model performance metrics and visualizations

### Requirements

- Alteryx Designer 2025.1 or later
- Predictive Tools installed in Alteryx

### How to Use

1. Open `Rayan Haidar-ML-LAB3.yxmd` in Alteryx Designer
2. Ensure the CSV file path is correctly set in the Input Data tool
3. Run the workflow to execute the complete analysis
4. View the Browse tools to see:
   - Correlation analysis results
   - Model report with coefficients and performance metrics
   - Test predictions with error calculations

### Model Details

- **Algorithm**: Linear Regression
- **Features Used**: All 14 variables listed above
- **Train-Test Split**: 80-20
- **Standardization**: Predictors are standardized
- **Validation**: Internal cross-validation enabled

### Author

Rayan Haidar

---

*This project was completed as part of ML Lab 3*
