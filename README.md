# Sweet Lift Taxi — Time Series Forecasting

## Project Overview

This project develops a machine learning model to forecast hourly taxi demand at airports, helping Sweet Lift Taxi optimize driver availability during peak demand periods.

## Business Objective

Predict the number of taxi orders for the next hour with a Root Mean Squared Error (RMSE) of 48 or less on the test dataset.

## Dataset

- Original observations: 26,496
- Hourly observations: 4,416
- Period: March–August 2018
- Target variable: `num_orders`
- Forecast horizon: 1 hour
- Test dataset: 10% of the original hourly observations

## Methodology

- Data preprocessing and hourly resampling.
- Exploratory data analysis.
- Trend and seasonality decomposition.
- Calendar feature engineering.
- Lag features and rolling averages.
- Time series cross-validation.
- Hyperparameter optimization using GridSearchCV.
- Model evaluation and baseline comparison.

## Models Evaluated

| Model | Validation RMSE |
|---|---:|
| Linear Regression | 22.50 |
| Random Forest | 22.71 |
| Decision Tree | 25.63 |
| Previous Day Baseline | 32.75 |
| Previous Hour Baseline | 37.29 |
| Constant Median Baseline | 41.46 |

## Final Results

Linear Regression was selected as the final model based on its validation performance and computational simplicity.

| Metric | Result |
|---|---:|
| Training RMSE | 21.63 |
| Validation RMSE | 22.50 |
| Test RMSE | 34.63 |
| Maximum acceptable RMSE | 48.00 |
| Improvement over best test baseline | 39.45% |

The model successfully achieved the project objective, performing 27.86% below the maximum acceptable RMSE.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## How to Run

1. Clone this repository.
2. Install the required dependencies:

   pip install -r requirements.txt

3. Obtain the original taxi.csv dataset from the TripleTen course.
4. Place taxi.csv in the project directory.
5. Open sweet_lift_taxi.ipynb.
6. Run all notebook cells in order.

## Limitations and Future Improvements

The model captures general demand patterns but tends to underestimate some extraordinary demand peaks.

Future improvements could include flight schedules, weather conditions, holidays, and special events, provided that this information is available at prediction time.

## Author

Misael Ramos

Data Science | Machine Learning | Python | Data Analytics

## Acknowledgments

This project was developed as part of the TripleTen Data Science Bootcamp — Sprint 16: Time Series.