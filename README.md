# Ola Rides Analysis & Prediction

This repository contains data analysis, visualization, and regression modeling for ride sharing (Ola) datasets. It includes data preprocessing, feature engineering, and model training/evaluation using multiple algorithms.

## Project Structure
- `main (1) (1).py`: Python script performing the core data preprocessing, visualization, feature engineering, and training of various machine learning models (Linear Regression, Lasso, Ridge, and Random Forest).
- `ola.csv`: The primary dataset containing rides/trips data.
- `requirements (1).txt`: Python dependencies needed to run the project.

## Requirements
Ensure you have Python installed. You can install all necessary packages using:
```bash
pip install -r "requirements (1).txt"
```

## Data Analysis & Feature Engineering
The analysis script performs the following actions:
1. **Datetime Processing**: Parses dates, hours, weekdays, weekends, and Indian public holidays.
2. **Data Cleaning**: Drops redundant features and filters outliers (e.g., windspeed/humidity outliers).
3. **Exploratory Data Analysis (EDA)**: Generates plots to analyze count trends based on factors like weather, season, weekday/weekend, hour of day, and temperature.
4. **Correlation Analysis**: Explores correlations to prevent multicollinearity.
5. **Model Training & Evaluation**: Splits dataset into training and validation sets, normalizes features with `StandardScaler`, and evaluates:
   - Linear Regression
   - Lasso Regression
   - Ridge Regression
   - Random Forest Regressor

## Usage
Run the analysis script:
```bash
python "main (1) (1).py"
```
