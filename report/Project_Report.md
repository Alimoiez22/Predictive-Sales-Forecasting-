# Predictive Sales Forecasting

Testing ARIMA against a simple guess

**Ali Moiez** | Time-series project, 2025

[Download as PDF](Project_Report.pdf) | [Repository](https://github.com/Alimoiez22/Predictive-Sales-Forecasting-)

I forecast six months of sales with an ARIMA model. Its average error is 8.06%, but repeating the last known month does just as well, so this model adds nothing on this data.

| 36 | 8.06% | 8.06% | 6 |
|---|---|---|---|
| months of history | ARIMA error (MAPE) | repeating last month | months tested |

## The problem

Shops need to know what they will sell in the coming months to plan stock and budgets.

## Results

Trained on 30 months, tested on the last 6:

| Method | RMSE | MAPE |
|---|---:|---:|
| **ARIMA(1,1,1)** | **2,657** | **8.06%** |
| Repeat the last known month | 2,657 | 8.06% |
| Same month last year | 5,180 | 15.01% |
| Average of all training months | 5,608 | 15.61% |

The forecast is a flat line, which is why the first two rows match. The next step is a seasonal model.

## Charts

![Actual and forecast sales](../images/forecast-vs-actual.png)

*Actual and forecast sales*

![Trend, seasonal and remaining parts](../images/decomposition.png)

*Trend, seasonal and remaining parts*

## Data

36 months of sales from a fictional electronics shop.

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas | Loading the data and handling dates |
| statsmodels | Stationarity test, seasonal decomposition, ARIMA |
| scikit-learn | RMSE and MAPE |
| Matplotlib, Seaborn | Charts |
| Google Colab | Running the notebook |

## How I built it

1. **Looked at the series.** Sales rise over the three years, with a yearly pattern.
2. **Tested for stationarity.** The Dickey-Fuller test gave p = 0.998, so the series is not stationary. After one difference, p = 0.001.
3. **Split it into trend, season and noise.**
4. **Fitted ARIMA(1,1,1).** The middle 1 is that difference.
5. **Tested on the last six months.**
6. **Refitted on all 36 months** to forecast January to June 2025.

## Problems found and how they were handled

| Problem | How it showed up | Solution |
|---|---|---|
| The forecast came out empty | RMSE failed with "Input contains NaN", and all six forecast values were missing | Wrapping the forecast in a new DataFrame with a different column name dropped the values. I kept it as a Series and gave it the test dates instead |
| The error hid in later steps | Dropping the empty rows left zero rows to score | Checking shapes and missing values step by step showed where the values were lost |
| Wrong column names | `set_index("Date")` and `set_index("Month")` failed | The month was already the index |
| The model ignores the season | The forecast is a flat line at about 32,806 | Not solved yet. The next step is SARIMA with a 12-month season |
| No baseline in the first version | 8.06% looked good on its own | Compared with simple methods above, which changed the conclusion |

## Limits

- Fictional data, with one six-month test period.
- The model ignores the yearly season.

## How this was built

This is a 2025 learning project. Its README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in the repository.

---

Report drafted in December 2026 with an AI assistant (Claude) from this repository's documentation and result files.
