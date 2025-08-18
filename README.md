# 📊 Predictive Sales Forecasting – Electronics (36 Months)

## 📌 Project Overview
This project demonstrates time series forecasting for a fictional electronics retailer using 36 months of sales data. We built and validated an ARIMA model to forecast the next 6 months of sales, enabling data-driven planning for procurement, staffing, and inventory management.

## 🎯 Learning Objectives
- Perform time series analysis (trend, seasonality, stationarity).
- Apply ARIMA modeling with differencing and parameter tuning.
- Validate model accuracy using RMSE and MAPE.
- Translate statistical results into actionable business insights.

## 🗂️ Dataset
- **File:** `electronics_monthly_sales_36m.csv`  
- **Columns:**  
  - `Month` (datetime)  
  - `Sales` (float, monthly sales)

## 🔬 Methodology
1. **Exploratory Analysis**  
   - Visualized sales trends over 36 months.  
   - Applied seasonal decomposition (trend, seasonal, residual).  

2. **Stationarity Testing**  
   - Augmented Dickey-Fuller (ADF) test → p-value = 0.9976 → non-stationary.  
   - Differencing applied to achieve stationarity.  

3. **Modeling & Validation**  
   - Chosen model: **ARIMA(1,1,1)**.  
   - Train: first 30 months, Test: last 6 months.  
   - Evaluation: RMSE = **2657**, MAPE = **8.06%**.  

4. **Forecasting**  
   - Refitted on full dataset (36 months).  
   - Forecasted 6 months ahead with **95% confidence intervals**.  

## 📈 Results & Business Implications
- **Peak demand**: seasonal uplift at year-end.  
- **Recommendations**:  
  - Align procurement with forecasted peaks, especially for high-margin items.  
  - Run promotional campaigns in off-peak months to smooth demand.  
  - Use forecast range for **scenario planning and safety stock policies**.  

## 🛠️ Tools & Technologies
- Python (Pandas, Statsmodels, Matplotlib, Seaborn)  
- Jupyter/Google Colab  
- Time Series Analysis & ARIMA modeling  

## 📂 Project Structure
