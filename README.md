# Electric Motor Winding Temperature Prediction

## Project Overview

This project explores the application of supervised machine learning to predict electric motor winding temperature under varying operating conditions.

Inspired by an industrial reliability problem at GE Power Systems, the project aims to estimate internal winding temperature using electrical, mechanical and thermal operating parameters.

The project compares Linear Regression and Random Forest Regression to evaluate their predictive performance and ability to generalise to unseen motor operating sessions.

## Problem Statement

Excessive winding temperature can degrade motor insulation and lead to unexpected downtime. However, directly measuring internal winding temperature in a running motor can be difficult and expensive.

The objective is to develop a machine learning-based soft sensor that estimates winding temperature from readily available operating signals.

## Project Objectives

- Analyse motor operating data using exploratory data analysis (EDA).
- Identify relevant features for winding temperature prediction.
- Implement and compare supervised regression models.
- Evaluate model performance using MAE, RMSE and R².
- Assess model generalisation on unseen operating sessions.

## Dataset

The dataset contains 194,993 recorded samples across 11 motor operating profiles.
**DATASET SOURCE:** "C:\Users\HP\OneDrive\Attachments\motor pro\gen_electric_dataset.csv"

### Input Features

| Feature | Description |
|---|---|
| `ambient` | Ambient temperature |
| `coolant` | Coolant temperature |
| `motor_speed` | Motor rotational speed |
| `torque` | Motor load torque |
| `u_d` | D-axis voltage |
| `u_q` | Q-axis voltage |
| `i_d` | D-axis current |
| `i_q` | Q-axis current |

**Target variable:** `stator_winding` (°C)

Other internal temperature measurements were excluded to reduce target leakage. The `profile_id` variable was used for session-based validation.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow

1. Dataset loading and inspection
2. Data quality assessment
3. Exploratory data analysis
4. Correlation analysis and visualisation
5. Feature selection
6. Model training
7. Model evaluation
8. Group-based validation
9. Feature importance analysis
10. Temperature prediction

## Machine Learning Models

### Linear Regression

Implemented as a baseline model to establish an interpretable relationship between motor operating parameters and winding temperature.

### Random Forest Regression

Implemented as an ensemble model using 100 decision trees to capture nonlinear relationships between the input features and the target variable.

## Model Performance

### Random Train-Test Split

| Model | MAE (°C) | RMSE (°C) | R² |
|---|---:|---:|---:|
| Linear Regression | 5.62 | 9.52 | 0.882 |
| Random Forest | 0.21 | 1.22 | 0.998 |

### Unseen Session Validation

| Model | MAE (°C) | R² |
|---|---:|---:|
| Linear Regression | 9.35 | 0.791 |
| Random Forest | 15.72 | 0.490 |

### Key Findings

- Random Forest achieved excellent performance on the random train-test split.
- Linear Regression demonstrated better generalisation on unseen operating sessions.
- Random splitting can produce overly optimistic results when consecutive sensor readings are highly similar.
- Session-based validation provides a more realistic assessment of model reliability.

## Data Visualisation

The notebook includes:

- Winding temperature distribution
- Correlation heatmap
- Actual vs. predicted temperature plots
- Feature importance analysis
- Model performance comparison

## Limitations

- The dataset contains only 11 operating profiles.
- Model performance varies across unseen sessions.
- Random Forest has limited extrapolation capability.


## Conclusion

This project demonstrates the potential of machine learning for electric motor temperature estimation.

Although Random Forest achieved superior results on randomly split data, Linear Regression performed more consistently on unseen operating sessions.

The results highlight the importance of appropriate validation strategies when developing machine learning models for real-world engineering applications.
