# VolatilityQuant

Stock Volatility Forecasting Using Statistical Modeling and Machine Learning

Project Overview
Volatility Quant is a collaborative quantitative finance project focused on forecasting stock market volatility through statistical modeling and machine learning techniques.

The project explores several approaches to volatility forecasting:
- Historical volatility estimation
- Generalized Autoregressive Conditional Heteroskedasticity (GARCH) models
- Machine learning-based prediction using XGBoost
The broader project aims to develop an interactive platform incorporating volatility forecasting, options pricing, implied volatility analysis, dynamic delta-hedging strategies, and historical stress testing.

Individual Contributions
My contributions focused on Feature 1A and Feature 1B, involving the development and evaluation of volatility forecasting models.
Feature 1A: Single-Stock Model Development
- Developed and compared Historical Baseline, GARCH, and XGBoost volatility forecasting models using NVIDIA (NVDA) stock data.
- Implemented historical volatility estimation using rolling 20-day standard deviations of log returns.
- Developed forecasting workflows and evaluated model performance using Mean Absolute Error (MAE).
- Created comparative visualizations to assess forecasting accuracy across models.
Key Result: The Historical Baseline model achieved the lowest MAE in the single-stock NVDA evaluation.

Feature 1B: Multi-Stock Model Evaluation
- Extended model evaluation across five equities: AAPL, MSFT, NVDA, TSLA, and SPY.
- Compared Historical Baseline, GARCH, and XGBoost forecasting performance across multiple assets.
- Implemented model evaluation using MAE, RMSE, bias, and QLIKE.
- Developed comparative visualizations to assess model accuracy across assets.
Key Result: XGBoost achieved the lowest MAE across all five assets in the multi-stock evaluation.

Project Notebooks

The following notebooks contain my individual contributions:
Feature 1A: Single-Stock Model Development
Feature 1B: Multi-Stock Model Evaluation

Visualizations
The following visualizations were developed as part of my contributions:
- NVDA Model Comparison: Historical Baseline, GARCH, and XGBoost forecasting accuracy.
- Five-Stock Model Comparison: Comparative MAE performance across AAPL, MSFT, NVDA, TSLA, and SPY.

Acknowledgments
This was a collaborative project developed as part of Team 11 through the Erdős Institute. The repository represents the broader team's work, while the contributions described above identify my individual work on Features 1A and 1B.

