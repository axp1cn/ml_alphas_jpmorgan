# Data Directory

This directory should contain the input data files required to run the analysis.

## Required Files

| File | Description |
|------|-------------|
| `stocks_small_sectors.csv` | Daily stock returns with sector classifications |
| `etf_returns.csv` | ETF benchmark returns (SPY, QQQ, IWM, etc.) |

## Data Schema

### `stocks_small_sectors.csv`
- `date`: Trading date (YYYY-MM-DD)
- `ticker`: Stock ticker symbol
- `return`: Daily return (decimal)
- `sector`: GICS sector classification

### `etf_returns.csv`
- `date`: Trading date (YYYY-MM-DD)
- Columns for each ETF ticker with daily returns

## Data Sources

Data can be obtained from:
- **Yahoo Finance** (free): via `yfinance` Python package
- **WRDS/CRSP** (academic): institutional access required
- **Bloomberg/Refinitiv** (commercial): subscription required

## Example: Fetching Data with yfinance

```python
import yfinance as yf
import pandas as pd

# Example: Download stock data
tickers = ['AAPL', 'MSFT', 'GOOGL', 'AMZN']
data = yf.download(tickers, start='2020-01-01', end='2024-01-01')
returns = data['Adj Close'].pct_change().dropna()
returns.to_csv('data/stocks_small_sectors.csv')
```

## Note

The actual data files are excluded from this repository to avoid licensing issues and keep the repo lightweight. Please source your own data using the schema above.
