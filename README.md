# Smart Campus Energy Prediction

Predict energy consumption in campus buildings using Machine Learning.

## Algorithms
| Algorithm | Notes |
|-----------|-------|
| **Linear Regression** | Baseline model — fast, interpretable |
| **Polynomial Regression (degree 2)** | Captures quadratic patterns |
| **Polynomial Regression (degree 3)** | Captures higher-order non-linearity |

## Features Used
| Feature | Description |
|---------|-------------|
| `hour` | Hour of the day (0–24) |
| `temperature` | Outdoor temperature (°C) |
| `occupancy` | Number of people in building |
| `day_of_week` | 0 = Monday … 6 = Sunday |
| `humidity` | Relative humidity (%) |

## Target
`energy_kwh` — estimated energy consumption in kilowatt-hours

## Setup & Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the prediction system
python energy_prediction.py
```

## Output
- Printed metrics (R², MAE, RMSE) for all models
- Model comparison table
- Building-level prediction demo
- `campus_energy_dashboard.png` — 6-panel visualisation dashboard

## Dashboard Panels
1. Actual vs Predicted — Linear Regression
2. Actual vs Predicted — Poly (d=2)
3. Actual vs Predicted — Poly (d=3)
4. Residual distribution comparison
5. R² score bar chart (train vs test)
6. Energy vs Temperature trend (all models overlaid)

## Notes
- Synthetic data is generated using a realistic non-linear formula
- Re-running produces fresh data (different random seed each time)
- Best model is auto-selected by R² on the test set
