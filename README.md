# Predictive Sales Forecasting

**[Project report (PDF)](report/Project_Report.pdf)** · [read it on GitHub](report/Project_Report.md)

Forecasting six months of sales for a fictional electronics shop from 36 months of history, with an ARIMA model.

**Main finding:** the model reaches 8.06% MAPE, but so does simply repeating the last known month. A non-seasonal ARIMA adds nothing on this data.

## Results

Trained on the first 30 months and tested on the last 6:

| Method | RMSE | MAPE |
|---|---:|---:|
| **ARIMA(1,1,1)** | **2,657** | **8.06%** |
| Repeat the last known month | 2,657 | 8.06% |
| Same month last year | 5,180 | 15.01% |
| Average of all training months | 5,608 | 15.61% |

![Forecast against actual sales](images/forecast-vs-actual.png)

The red line is the reason: the forecast is flat. The ARIMA row comes from the notebook. I added the other three in December 2026 as a check.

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

![Trend, seasonal and residual parts](images/decomposition.png)

## Problems found and how I solved them

| Problem | How it showed up | Solution |
|---|---|---|
| The forecast came out empty | RMSE failed with "Input contains NaN", and all six forecast values were missing | Wrapping the forecast in a new DataFrame with a different column name dropped the values. I kept it as a Series and gave it the test dates instead |
| The error hid in later steps | Dropping the empty rows left zero rows to score | Checking shapes and missing values step by step showed where the values were lost |
| Wrong column names | `set_index("Date")` and `set_index("Month")` failed | The month was already the index |
| The model ignores the season | The forecast is a flat line at about 32,806 | Not solved yet. The next step is SARIMA with a 12-month season |
| No baseline in the first version | 8.06% looked good on its own | Compared with simple methods above, which changed the conclusion |

With only 36 months, the test covers one half-year. A real comparison would repeat it over several periods.

## Run it

Open the [notebook](Predictive_Sales_Forecasting%20%281%29.ipynb) in Google Colab and upload `electronics_monthly_sales_36m.csv` when asked. There is also a [report](Predictive_Sales_Forecasting_Report.docx) and a [slide deck](Predictive_Sales_Forecasting_Slides.pptx).

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
