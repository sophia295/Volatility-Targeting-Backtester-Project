# Volatility Targeting Backtester for NVIDIA

This project tests a volatility targeting strategy on NVIDIA shares in Python. The strategy holds less NVIDIA when it is volatile and more when it is calm, to keep risk steady. 
It is compared with buying and holding from 2015 to 2025.

**[Read the full report (PDF)](volatility_targeting_project.pdf)**

## Main results

| | Strategy | Buy and hold |
|:--|--:|--:|
| Annual return | 57.4% | 72.8% |
| Annual volatility | 34.0% | 48.8% |
| Sharpe ratio | 1.50 | 1.36 |
| Maximum drawdown | -40.6% | -66.3% |

The strategy made less money but took less risk. 

## What it covers

- **Strategy:** daily position sizing from 20-day volatility, with a trading delay and trading costs
- **Comparison:** buy and hold, and a fixed share of NVIDIA with the same volatility
- **Settings:** nine combinations of volatility target and window
- **VaR backtest:** 95% historical VaR, checked with the Kupiec test
- **Testing:** automatic checks each time the report is built, including one for look-ahead bias

