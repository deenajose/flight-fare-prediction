# ✈️ Flight Fare Prediction (PRCP-1025)

An end-to-end machine learning project that predicts domestic Indian flight ticket prices from pre-booking details, and analyses what drives fares.

## Dataset

10,683 flight tickets (March to June 2019) with airline, route, journey date, departure and arrival time, duration, stops, additional info and price. After cleaning, 10,461 rows remain.

## Approach

- **Cleaning:** removed duplicates, a missing row and an impossible 5-minute flight; standardised city names; separated cabin class from airline names.
- **Feature engineering:** 25 inputs, including date and time parts, duration in minutes, stop count, layover-hub flags and cabin class.
- **EDA:** distributions, correlations and statistical tests. Stops, duration and airline drive fares.
- **Modelling:** leak-free scikit-learn pipeline, log-transformed price, 5-fold cross-validation.
- **Models compared:** Linear, Ridge, Lasso, KNN, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, HistGradientBoosting and XGBoost, plus a mean baseline. The top two families were tuned with randomised search.

## Results

| Model                         | Test R²  | Test MAE (₹) | Test MAPE |
| ----------------------------- | -------- | ------------ | --------- |
| **XGBoost (tuned), selected** | **0.93** | **614**      | **7.0%**  |
| Extra Trees                   | 0.92     | 570          | 6.5%      |
| Linear Regression             | 0.70     | 1,588        | 18.3%     |

93% of predictions fall within ±20% of the true fare.

## Extras

- Permutation importance and error analysis by airline, stops and price band
- Conformalised 80% prediction intervals (about 81% coverage)
- Saved model with a `predict_fare()` function for customers

## Limitations

The data covers only four months and has no booking date. Premium fares above ₹20k are under-predicted. The model should be retrained on current data before real use.

## How to run

```bash
pip install -r requirements.txt
```

Keep `Flight_Fare.xlsx` in the same folder, then open `Flight_Fare_Prediction_PRCP-1025.ipynb` and run all cells.
