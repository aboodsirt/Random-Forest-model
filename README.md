# Used Cars Price Prediction

A machine learning project that predicts used car prices in Saudi Arabia based on car features such as make, type, year, mileage, engine size, fuel type, gear type, and more.

## Project Overview

The goal of this project is to build a regression model that estimates the price of used cars using historical listings data.

## Dataset

The dataset contains **8,035** car listings with features like:

- Make
- Type
- Year
- Origin
- Color
- Options
- Engine Size
- Fuel Type
- Gear Type
- Mileage
- Region
- Price
- Negotiable

## Data Cleaning & Preprocessing

Before training the model, I performed the following steps:

- Removed records with `Price = 0`
- Converted categorical boolean-like values to numeric format
- Dropped some columns that were not used in modeling (`Origin`, `Region`)
- Applied one-hot encoding to categorical features:
  - `Options`
  - `Color`
  - `Type`
  - `Make`
  - `Fuel_Type`

## Model Used

I trained a **Random Forest Regressor**:

```python
RandomForestRegressor(n_estimators=2000, random_state=67)
