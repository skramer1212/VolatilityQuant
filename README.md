# VolatilityQuant

Project Overview
Volatility Quant is a collaborative quantitative finance project focused on forecasting stock market volatility through statistical modeling and machine learning techniques.

The project explores several methods for volatility forecasting:
- Historical volatility estimation
- Generalized Autoregressive Conditional Heteroskedasticity (GARCH) models
- Machine learning-based prediction using XGBoost
The broader project aims to develop an interactive platform incorporating volatility forecasting, options pricing, implied volatility analysis, dynamic delta-hedging strategies, and historical stress testing.

Individual Contributions
My contributions focused on Feature 1A and Feature 1B (in the notebooks folder), involving the creation and analysis of volatility forecasting models.

Feature 1A: 
- Developed and compared Historical Baseline, GARCH, and XGBoost volatility forecasting models using NVIDIA (NVDA) stock data.
- Implemented historical volatility estimation using rolling 20-day standard deviations of log returns.
- Developed forecasting workflows and evaluated model performance using Mean Absolute Error (MAE).
- Created comparative graphs to assess forecasting accuracy across models.
Key Result: The Historical Baseline model achieved the lowest MAE in the single-stock NVDA evaluation.

Feature 1B: 
- Extended model evaluation across five equities: AAPL, MSFT, NVDA, TSLA, and SPY.
- Compared Historical Baseline, GARCH, and XGBoost forecasting performance across multiple assets.
- Implemented model evaluation using MAE, RMSE, bias, and QLIKE.
- Developed comparative graphs to assess model accuracy across assets.
Key Result: XGBoost achieved the lowest MAE across all five assets in the multi-stock evaluation.

Project Notebooks

Feature1A_Model_Development_Clean.ipynb

Feature1B_Multi_Ticker_Clean_(1) (1).ipynb

Graphs
The following graphs were developed as part of my contributions:
- NVDA Model Comparison: Historical Baseline, GARCH, and XGBoost forecasting accuracy.
- Five-Stock Model Comparison: Comparative MAE performance across AAPL, MSFT, NVDA, TSLA, and SPY.

Acknowledgment

This was a collaborative project developed through the Erdős Institute. The repository represents the team's work, while the contributions described above identify my individual work on Features 1A and 1B.

