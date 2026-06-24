# Portfolio Backtesting with Synthetic Financial Data
This project demonstrates how to construct, backtest, and evaluate portfolios using synthetic financial data.
We simulate asset price movements, compute returns, build portfolios, and analyze performance using:
Cumulative return
Sharpe ratio
Maximum drawdown
Monthly rebalancing
The goal is to understand how different portfolio construction choices affect long‑term performance.
## Dataset
The dataset synthetic_index_data.csv contains four synthetic assets:
Asset_A
Asset_B
Asset_C
Asset_D
Each asset has a simulated price series starting from 2021.
# 1. Asset Price Visualization
We begin by plotting the raw price series for all assets.
Interpretation:
The assets exhibit different levels of volatility and trend strength.
Asset_A and Asset_C show stronger upward drift.
Asset_D appears more volatile with noticeable fluctuations.
Visual inspection helps understand diversification potential.
# 2. Daily Returns
Daily percentage returns are computed using:
Code
returns = df.pct_change().dropna()
Interpretation:
Returns fluctuate around zero, as expected in synthetic financial data.
Some assets show higher volatility (larger swings), which will influence portfolio risk.
These returns form the basis for all portfolio calculations.
# 3. Equal‑Weighted Portfolio
We construct a simple equal‑weight portfolio:
Code
equal_weights = [0.25, 0.25, 0.25, 0.25]
equal_returns = returns @ equal_weights
# Cumulative Portfolio Growth
We compute and plot:
Code
(1 + equal_returns).cumprod()
Interpretation:
The equal‑weighted portfolio shows a steady upward trend, indicating positive average returns.
Diversification smooths out individual asset volatility.
The growth curve is less noisy than any single asset, demonstrating the benefit of combining assets.
# 4. Performance Metrics
Sharpe Ratio
Code
Sharpe Ratio: 1.98
Interpretation:
A Sharpe ratio near 2.0 is considered very strong in finance.
It means the portfolio generates high returns relative to its volatility.
This indicates an efficient risk‑adjusted performance.
Maximum Drawdown
Code
Max Drawdown: -8.66%
Interpretation:
The worst peak‑to‑trough decline is only ~8.7%, which is relatively mild.
This suggests the portfolio is stable and does not experience deep crashes.
Low drawdown + high Sharpe = a robust portfolio.
# 5. Monthly Rebalancing
We simulate monthly rebalancing:
Code
monthly_returns = returns.resample('M').apply(lambda x: (x + 1).prod() - 1)
rebalance_returns = monthly_returns @ equal_weights
# Rebalanced Portfolio Growth
Interpretation:
Monthly rebalancing keeps weights aligned and prevents drift.
The rebalanced portfolio often shows smoother growth and slightly improved risk control.
Rebalancing captures mean‑reversion effects and maintains diversification.
# Key Insights
Diversification works: The equal‑weighted portfolio is smoother and less volatile than individual assets.
Strong risk‑adjusted performance: A Sharpe ratio of ~2.0 indicates excellent efficiency.
Low drawdown: The portfolio avoids deep losses, making it suitable for risk‑averse strategies.
Rebalancing improves stability: Monthly rebalancing maintains balance and reduces risk drift.
Synthetic data behaves realistically: The simulation mimics real‑world asset behavior, making it useful for educational backtesting.
# Future Enhancements
Add different weighting schemes (risk parity, volatility targeting, momentum‑based weights).
Compare equal‑weight vs. market‑cap‑weight portfolios.
Add transaction costs to evaluate realistic performance.
Introduce Monte Carlo simulations for stress testing.
Expand to real market data (S&P 500, NIFTY, IDX Composite).
# Author
Rabiya Farheen MSc Data Science, Technical University of Braunschweig, Germany
