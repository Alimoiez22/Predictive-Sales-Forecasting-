# Predictive Sales Forecasting

## 📌 Overview
This project forecasts future sales for an electronics company using statistical and machine learning models.  
The goal was to predict the next 6 months of sales with confidence intervals and provide insights for inventory planning.

## 🛠️ Tools & Technologies
- Python (Pandas, Statsmodels, XGBoost, Matplotlib)
- Google Colab
- GitHub

## 🔎 Methodology
1. **Data Preparation**: handled outliers, decomposed trend & seasonality, checked stationarity (ADF test).
2. **Modeling**: ARIMA(p,d,q) model tuned, compared with XGBoost regressor.
3. **Forecasting**: predicted 6 months ahead with 95% CI.
4. **Validation**: RMSE = 423.8, MAPE = 8.2%.

## 📊 Results
- Both ARIMA and XGBoost produced reliable forecasts.
- Clear seasonal patterns were captured.
- Recommendations: adjust inventory for seasonal peaks, prepare promotions in low-demand months.

## 📂 Deliverables
- [Notebook with Code](notebooks/sales_forecasting.ipynb)
- [Report PDF](report/Sales_Forecasting_Report.pdf)
- [Presentation Slides](presentation/Sales_Forecasting_Presentation.pdf)
- [Forecast Visualizations](visuals/)
