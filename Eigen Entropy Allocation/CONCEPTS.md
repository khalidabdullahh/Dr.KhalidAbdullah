# Concepts and facts behind the paper

## The question
Can a "market temperature" built from how closely stocks move together replace temperatures taken from external economic indices? Do eigen-entropy features tell us more than plain mean correlation?

## Concepts
- **Mean correlation (mu):** the average correlation between all pairs of stocks in a time window. High mu means stocks move together and diversification is weaker.
- **Eigen-entropy:** take the leading eigenvector of the element-wise squared correlation matrix, normalise it to sum to one, and compute its Shannon entropy. It measures how evenly stocks take part in that pattern.
- **Market mode:** the part of the correlation matrix explained by its largest eigenvalue.
- **Entropy residual:** the part of the eigen-entropy gap that mean correlation does not explain.
- **Market states:** three groups found by a Gaussian mixture model, ordered by mean correlation and refitted each year on past data only.
- **Free energy:** the quantity the portfolio minimises: minus expected return, plus a risk penalty, plus temperature-weighted penalties.
- **Allocation temperature:** pushes weights toward a reference portfolio (here 50/50).
- **Return temperature:** penalises skewness and excess kurtosis (the penalty used here treats both directions of skew alike).
- **Out-of-sample R²:** how much a forecast reduces squared error against a simpler benchmark, on data not used to fit it.
- **Placebo test:** shift the signal in time; a useful signal should beat most shifted copies.

## Setup
- Weekly U.S. equity (S&P 500) and 3-year Treasury proxy, 2001 to September 2026.
- Signals from a public panel of 347 S&P 500 stocks.
- Main period 2018 to September 2026; earlier period 2008 to 2017.
- One-week execution delay, 5 basis points trading cost.
- Design A: mean and standard deviation. Design B: mean and variance, **added after seeing Design A**.

## Facts found
| Finding | Number |
|---|---|
| Sharpe difference, internal minus external, Design A | -0.25 (95% interval -0.525 to -0.004) |
| Sharpe difference, internal minus external, Design B | -0.19 (95% interval -0.52 to 0.10) |
| Gain in out-of-sample R² for future correlation from adding mu, 2018-2026 | 10.2% |
| Extra gain from eigen-entropy and network features beyond mu | at most 0.4% |
| Placebo shifts doing at least as well as the internal signal | 42% (A), 33% (B) |
| Static 60/40 Sharpe, 2018-2026 | 0.69, above the main internal and external models |

## What this does not show
- It does not show that eigen-entropy is useless in every market or task.
- It does not test the geographical portfolios of Nayar and Koneru or the fund-overlap method of Lakhani and Lakhani.
- It uses one equity index, a synthetic bond return, a survivor stock panel, third-party data mirrors and non-real-time external series.
