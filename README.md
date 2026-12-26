# Electric Motor Winding Temperature Prediction

## Project Overview

This project uses supervised machine learning to predict electric motor winding temperature under different operating conditions. It is inspired by a reliability problem in GE Power Systems, where overheating can degrade insulation and cause unexpected motor downtime.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Dataset

- Total samples: 194,993
- Driving profiles: 11
- Target variable: `stator_winding`
- Input features: 8

## Input Features

- Ambient temperature
- Coolant temperature
- Motor speed
- Load torque
- d-axis voltage
- q-axis voltage
- d-axis current
- q-axis current

## Machine Learning Models

- Linear Regression
- Random Forest Regressor

## Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Group-based validation

## Results

| Model | Random Split R² | Group Split R² |
|---|---:|---:|
| Linear Regression | 0.882 | 0.791 |
| Random Forest | 0.998 | 0.490 |

Random Forest achieved excellent performance on the random split, whereas Linear Regression demonstrated better generalisation on unseen driving sessions.

## Key Learnings

- Exploratory data analysis
- Feature selection
- Regression modelling
- Data leakage prevention
- Model performance evaluation
- Group-based cross-validation

## Future Improvements

- Feature engineering
- Hyperparameter tuning
- Gradient boosting models
- Time-series feature extraction

## Project Presentation

The project presentation is included in this repository.

## Author

Developed as part of the AI for Engineers course at Thapar Institute of Engineering and Technology.
