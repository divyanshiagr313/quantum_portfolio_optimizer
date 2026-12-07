# quantum_portfolio_optimizer
I'm comparing a normal method and a quantum method for choosing stocks.

The question behind it is simple: if you have some money and a few stocks, how much should you put in each one so you get a good return without taking on too much risk? I'm solving this twice, once with the classical approach (Markowitz portfolio optimization) and once with a small quantum algorithm, and then comparing the two.

This is my first finance and quantum project, so I'm learning as I build it.


## Plan
1. **Classical optimizer:** find the weights that give the lowest risk for a given return, using `mu` and `Sigma`.
2. **Quantum version:** rewrite the same problem so a quantum algorithm (QAOA or VQE) can solve it. This will be limited to a few assets because quantum simulators can only handle small problems.
3. **Compare:** do the two methods agree, which one is faster, and where does the quantum version struggle?

I expect the classical method to win at this size. The point of the project is to understand both approaches and see the difference for myself, not to claim a quantum advantage.

## Files
| File | What's in it |
|---|---|
| `01_data_and_returns.ipynb` | Downloads prices, calculates returns, expected returns, covariance, heatmap |
| `02_classical_optimizer.ipynb` | Random portfolios, scipy optimizer, efficient frontier |
| `03_quantum.ipynb` | Yes/no version of the problem, brute force, Qiskit exact solver, QAOA |
| `mu.npy`, `sigma.npy` | Expected returns and covariance matrix saved from notebook 02, so notebook 03 can load them |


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

## Part 1: Data and returns
Raw prices can't be compared directly, since IDBI trades around ₹80 and Maruti is above ₹10,000. So I converted everything to daily percentage returns, which puts all five stocks on the same scale. From the returns I calculated:

- **Expected return (`mu`):** average daily return × 252 trading days
- **Covariance matrix (`Sigma`):** how the stocks move together, also × 252

These two are the only inputs the optimizer needs.

**What I found**

- IDBI is by far the most volatile, with daily swings of up to roughly 15%. Its yearly volatility is around 45%.
- Wipro's expected return came out negative (roughly -12% a year) over this period, which matters later.
- Every correlation is positive but low. The highest looks like IDBI and IOC at about 0.4 (both are government-linked, which might be why), and the lowest is Nestle and Wipro at about 0.1. So the sector mix did give some real diversification.
- An equal split across all five gives about a 6.3% yearly return with about 17.8% risk. That risk is a lot lower than the average of the five stocks on their own, which is diversification showing up in my own numbers.

## Part 2: Classical optimizer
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

## Part 3: Quantum version (QAOA)
Quantum algorithms like yes/no choices, so I had to simplify the problem. Instead of picking exact weights, each stock is one qubit: **1 means include it, 0 means leave it out**. I ask for exactly **3 stocks** (k = 3), each included stock gets an equal share, and the risk-aversion setting is q = 0.5. The score I minimize is `q × risk − return`, same idea as before but for yes/no choices.

That's a different (smaller) problem than the scipy one, so the two parts aren't directly comparable. Here I'm comparing the quantum method against classical methods on this smaller problem.

I solved it three ways:

1. **Brute force:** with 5 stocks and k = 3 there are only 10 valid combinations, so I checked all of them.
2. **Qiskit's exact solver:** a classical reference to make sure I'd set the problem up correctly.
3. **QAOA:** run on a simulator on my laptop, not real quantum hardware.

The best combination from all three is **IOC.NS, MARUTI.NS and NESTLEIND.NS**, with a cost of -0.2286.

### QAOA runs
I ran QAOA with 1 and 2 layers and four different random seeds each:

| Layers | Seed | Found the best? | Probability of that answer | Time |
|---|---|---|---|---|
| 1 | 1 | Yes | 0.000 | 5.8s |
| 1 | 7 | Yes | 0.002 | 3.7s |
| 1 | 42 | Yes | 0.003 | 2.7s |
| 1 | 123 | Yes | 0.007 | 4.0s |
| 2 | 1 | Yes | 0.003 | 10.4s |
| 2 | 7 | Yes | 0.076 | 12.5s |
| 2 | 42 | Yes | 0.001 | 10.6s |
| 2 | 123 | Yes | 0.004 | 7.9s |

In a separate timing run, the exact solver took **0.035 s** and QAOA took **5.243 s**.

## Tools
Python, pandas, numpy, matplotlib, yfinance, Qiskit, time, itertools


## How to run
```
pip install yfinance pandas numpy matplotlib scipy qiskit qiskit-aer qiskit-algorithms qiskit-optimization
```

Run the notebooks in order: `01`, then `02` (which saves `mu.npy` and `sigma.npy`), then `03`. I used Python 3.14 with Qiskit 2.6.2, qiskit-algorithms 0.4.0 and qiskit-optimization 0.7.0. Qiskit's imports change a lot between versions, so other versions may need small changes.
