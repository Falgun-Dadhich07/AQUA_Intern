# Quantitative Research Portfolio

This repository showcases my work during my Quantitative Research Internship at AQUA, where I focused on building machine learning-driven trading strategies for the Indian market. For further context on the metrics and methodologies applied across these projects, please refer to the detailed breakdown in image_588e03.png.

---

### Project 1: AQUA_Project
**Link:** https://github.com/Falgun-Dadhich07/AQUA_Project

This project focused on building a robust quantitative pipeline for forecasting Value-at-Risk (VaR) and developing machine learning-driven NIFTY options trading strategies. Key highlights include:
* **Advanced Modeling:** Designed LSTM-MDN variants to model nonlinear dynamics and heavy-tailed return distributions.
* **Stress Testing:** Evaluated systemic risk across five sectors by stress-testing deep learning models (LSTM) against macro-shocks.
* **Performance:** Achieved a 45% backtesting pass rate during macro-shocks (Covid-19) using LSTM-MDN, significantly outperforming the 15% GARCH baseline.

---

### Project 2: AQUA_Greeks
**Link:** https://github.com/Falgun-Dadhich07/AQUA_Greeks

This project centered on the execution of data-driven trading strategies, specifically focusing on dynamic market alignment and Greeks computation. Key highlights include:
* **Market Regime Alignment:** Deployed HMM/GMM machine learning to dynamically align trading strategies with active market regimes, executing walk-forward training with an 87.7% classification confidence.
* **Backtesting & Analysis:** Backtested a $5,00,000 portfolio over 3 years (2022–2024), constructing synthetic Implied Volatility to compute daily Greeks.
* **Impact:** Drove a 47% net P&L surge and 72% win rate by optimizing trade execution and deploying dynamic "REGIME EXIT" protocols. This approach slashed maximum drawdown by 77% and stop-loss triggers by 96%, transforming loss-making strategies into profitable ones.