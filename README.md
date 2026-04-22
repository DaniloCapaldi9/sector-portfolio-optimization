# Sector-Based Portfolio Optimization

## Objective
This project develops a sector-based portfolio allocation framework using modern portfolio theory and constrained optimization techniques. The goal is to construct diversified portfolios across sectors and evaluate their performance relative to a benchmark.

## Data
- Source: Yahoo Finance
- Period: 2021–2025
- Assets:
  - Equities grouped by sector (Tech, Financials, Healthcare, Energy)
  - Indices and ETFs (for benchmarking)
  - Currencies and crypto (for diversification analysis)
- Frequency: Daily data
- Transformation: Log returns

## Methodology

### 1. Sector-Level Portfolio Construction
For each sector:
- Expected returns and covariance matrices are estimated
- Efficient Frontier is computed using mean-variance optimization
- Minimum volatility portfolios are selected with L2 regularization

### 2. Performance Evaluation
Each sector portfolio is evaluated using:
- Annualized return
- Volatility
- Sharpe ratio

### Results (Sector Portfolios)
- Financials: Sharpe ~1.17  
- Energy: Sharpe ~0.98  
- Tech: Sharpe ~0.61  
- Healthcare: Sharpe ~0.62  

## 3. Benchmark Comparison
- Portfolios are compared against S&P 500 (SPY)
- Cumulative returns are analyzed to assess relative performance

## 4. Master Portfolio Construction
Sector portfolios are combined into a global allocation:

- Efficient Frontier applied at sector level
- Constraints:
  - Minimum weight: 10%
  - Maximum weight: 40%

### Optimal Allocation
- Financials: 40%  
- Energy: 40%  
- Tech: 10%  
- Healthcare: 10%  

- Expected Return: ~18.4%  
- Volatility: ~15.9%  
- Sharpe Ratio: ~1.15  

## 5. Asset-Level Decomposition
Final portfolio weights are decomposed into individual assets, producing a full allocation across securities.

## 6. Currency Exposure
- Portfolio exposure is analyzed by currency
- USD dominates (~93%), with minor EUR and GBP exposure

## 7. Risk Analysis
- Maximum Drawdown is computed
- Drawdown dynamics are visualized

## 8. Hedging Constraints
An alternative portfolio is constructed with:
- Minimum EUR exposure constraint
- Modified sector allocation to reduce currency risk

## 9. Alpha & Beta Analysis
Regression against S&P 500:

- Beta ≈ 0.81  
- Annualized Alpha ≈ 7.16%  

## Key Insights
- Sector allocation significantly impacts risk-adjusted performance  
- Financial and Energy sectors drive most of the Sharpe ratio  
- Diversification across sectors reduces volatility but does not eliminate benchmark dependence  
- Constraints (e.g. currency exposure) materially change optimal allocations  

## Tools & Libraries
- Python
- pandas, numpy
- yfinance
- PyPortfolioOpt
- matplotlib, seaborn
- statsmodels

## Disclaimer
This project is for research and educational purposes only and does not constitute financial advice.

## Disclaimer
This project is for research and educational purposes only and does not constitute financial advice.
