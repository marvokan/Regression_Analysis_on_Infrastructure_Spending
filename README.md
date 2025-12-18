# Infrastructure Spending Prediction Project

A machine learning project that predicts infrastructure spending based on sociological and geographic features, with applications to forecasting future infrastructure needs for Greece and Lebanon.

## Overview

This project analyzes infrastructure spending patterns across U.S. states from 2003-2021 and develops predictive models using geographic and demographic features. The trained model is then applied to forecast infrastructure spending needs for Greece and Lebanon from 2022-2050 under climate change scenarios.

## Features

The predictive models use the following features:

- **Population**: State/country population over time
- **Land Area**: Total area in square miles
- **Average Elevation**: Mean elevation in feet
- **Average Temperature**: Annual average temperature in Fahrenheit

All expenditure amounts are adjusted for inflation to 2021 dollars.

## Models Implemented

### Model 1: Simple Linear Regression
- **Features**: Elevation only
- **Purpose**: Establish baseline performance
- **Split**: 80% training / 20% testing

### Model 2: Multiple Linear Regression
- **Features**: All features (population, area, elevation, temperature)
- **Purpose**: Improve accuracy with multiple predictors
- **Split**: 80% training / 20% testing

### Model 3: Random Forest Regression (Best Performance)
- **Features**: All features
- **Configuration**: 40 decision trees with out-of-bag scoring
- **Split**: 85% training / 15% testing
- **Advantages**: Captures non-linear relationships and feature interactions

## Project Structure

```
Final Project/
├── README.md                           # This file
├── project_code.ipynb                  # Main analysis notebook
├── Original_project_code.ipynb         # Original version
├── FinalData.csv                       # Consolidated dataset
├── StateExpenditureData.csv           # U.S. infrastructure spending by state
├── AverageElevationData.csv           # Average elevation by state
├── PopDataPreSorted.csv               # Population data (census years)
├── SpendingTempsPerYearByState.csv    # Temperature data by state/year
├── united-states-by-area.csv          # Land area by state
├── GreeceProjectedAvgTemp.csv         # Greece temperature projections (2022-2050)
├── LebanonProjectedAvgTemp.csv        # Lebanon temperature projections (2022-2050)
├── GreeceProjectedPopTotalDensity.csv # Greece population projections
├── LebanonProjectedPopTotalDensity.csv# Lebanon population projections
└── Report and Presentation Docs/
    ├── CS 345 - Final Report.pdf
    ├── CS 345 - Final Report.docx
    └── Final Project (...).pptx
```

## Key Results

The Random Forest Regression model achieved the best performance and was used to predict infrastructure spending needs:

- **Greece (2022-2050)**: $3,293,216,657
- **Lebanon (2022-2050)**: $1,748,608,855

These predictions are based on SSP2-4.5 climate scenario projections and demographic forecasts.

## Installation & Requirements

### Dependencies

```
pandas
numpy
matplotlib
scikit-learn
```

### Installation

```bash
pip install pandas numpy matplotlib scikit-learn
```

Or install from requirements file:

```bash
pip install -r requirements.txt
```

## Usage

1. Clone or download this repository
2. Ensure all CSV data files are in the same directory as the notebook
3. Open `project_code.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells sequentially

The notebook will:
- Load and preprocess all data sources
- Train three different regression models
- Generate visualizations comparing predicted vs. actual spending
- Output performance metrics (MSE, MAE, RMSE, MAPE)
- Produce infrastructure spending forecasts for Greece and Lebanon

## Data Processing

The project includes six custom helper functions:

- `inflation()`: Adjusts expenditure amounts for inflation to 2021 dollars
- `elevation_conversion()`: Expands elevation data to match the 18-year timespan
- `area_conversion()`: Expands area data to match the 18-year timespan
- `populationconversion()`: Formats population data across census years
- `c_to_f_converter()`: Converts temperature from Celsius to Fahrenheit
- `data_adder()`: Replicates values across multiple rows for consistent structure

## Evaluation Metrics

Models are evaluated using:

- **Mean Squared Error (MSE)**: Average squared difference between predicted and actual values
- **Mean Absolute Error (MAE)**: Average absolute difference
- **Root Mean Squared Error (RMSE)**: Square root of MSE
- **Mean Absolute Percentage Error (MAPE)**: Average percentage error
- **D² Absolute Error Score**: Goodness of fit measure
- **Out-of-Bag Error**: Random Forest validation metric

## Climate Scenario

International projections use the **SSP2-4.5 climate scenario**, which represents:
- Medium population growth
- Medium socioeconomic development
- Moderate greenhouse gas emissions
- Temperature increase of approximately 2.7°C by 2100

## License

This project was created for educational purposes.

## Acknowledgments

Data sources include U.S. government databases, climate projections, and demographic forecasts for analysis and model training.
