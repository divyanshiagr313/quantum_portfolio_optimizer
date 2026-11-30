# quantum_portfolio_optimizer
I'm comparing a normal method and a quantum method for choosing stocks.

The question behind it is simple: if you have some money and a few stocks, how much should you put in each one so you get a good return without taking on too much risk? I'm solving this twice, once with the classical approach (Markowitz portfolio optimization) and once with a small quantum algorithm, and then comparing the two.

This is my first finance and quantum project, so I'm learning as I build it.

## Status

- [x] Download and clean stock price data
- [x] Calculate returns, expected returns and the covariance matrix
- [x] Correlation heatmap
- [x] Classical portfolio optimizer
- [ ] Quantum version (Qiskit, simulator)
- [ ] Comparison of the two
- [ ] Final write-up of results

## The stocks

I picked five Indian companies (NSE) from different sectors, so there's actual diversification to find:

| Company | Ticker | Sector |
| IDBI Bank | IDBI.NS | Banking |
| Wipro | WIPRO.NS | IT |
| Nestle India | NESTLEIND.NS | FMCG |
| Maruti Suzuki | MARUTI.NS | Auto |
| Indian Oil Corporation | IOC.NS | Energy |

Data: daily closing prices from 29 Nov 2024 to 27 Nov 2026 (494 trading days), downloaded with `yfinance`.

## What the notebook does so far

`01_data_and_returns.ipynb` covers the data side:

1. **Download prices** for the five stocks and check for missing values (there were none).
2. **Convert prices to daily returns.** Raw prices can't be compared because they're on totally different scales (IDBI is around ₹80, Maruti is above ₹10,000). Percentage returns put every stock on the same scale.
3. **Calculate expected returns (`mu`)** as the average daily return multiplied by 252 trading days.
4. **Calculate the covariance matrix (`Sigma`)** from the daily returns, also scaled by 252. It shows how the stocks move together, and it's the key input for the optimizer.
5. **Plot a correlation heatmap** to see which stocks move together and which don't.

## What I found so far

- IDBI is the most volatile of the five, with daily swings of up to around 15%. NESTLE is the the least volatile of all.
- The most correlated pair I found was IDBI and IOC. The least correlated pair was NESTLEIND and WIPRO. I analysed this using the heatmap i generated.

## Classical optimizer

I solved the portfolio problem two ways:

1. **Random search:** I generated 10,000 random weight combinations and scored each one for return and risk.
2. **scipy optimization:** I used `scipy.optimize.minimize` (SLSQP) to find the exact best weights.

I looked for two portfolios:
- **Minimum risk:** the lowest-volatility mix of the five stocks
- **Maximum Sharpe ratio:** the best return per unit of risk (risk-free rate assumed at 6%)

### Results

| Stock | Min risk | Max Sharpe |
|---|---|---|
| IDBI.NS | 0.004 | 0.000 |
| IOC.NS | 0.161 | 0.000 |
| MARUTI.NS | 0.227 | 0.632 |
| NESTLEIND.NS | 0.359 | 0.368 |
| WIPRO.NS | 0.249 | 0.000 |

| | Return | Risk | Sharpe |
|---|---|---|---|
| Min risk | 0.06 | 0.1529 | -0.0 |
| Max Sharpe | 0.1416  | 0.189 | 0.432 |

## Tools

Python, pandas, numpy, matplotlib, yfinance. Qiskit will come in for the quantum part.

## Plan

1. **Classical optimizer:** find the weights that give the lowest risk for a given return, using `mu` and `Sigma`.
2. **Quantum version:** rewrite the same problem so a quantum algorithm (QAOA or VQE) can solve it. This will be limited to a few assets because quantum simulators can only handle small problems.
3. **Compare:** do the two methods agree, which one is faster, and where does the quantum version struggle?

I expect the classical method to win at this size. The point of the project is to understand both approaches and see the difference for myself, not to claim a quantum advantage.

## Limitations

- This uses past prices, which don't predict the future.
- Markowitz optimization is sensitive to its inputs, so small changes in the data can change the result.
- The quantum part runs on a simulator, not a real quantum computer.
- This is a learning project, not investment advice.

## How to run

```
pip install yfinance pandas numpy matplotlib
