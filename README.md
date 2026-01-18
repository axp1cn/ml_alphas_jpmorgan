# Statistical Arbitrage via Pairs Trading and Cointegration

This repository implements a quantitative equity strategy based on JPMorgan's research on machine learning alphas, focusing on pairs trading with cointegration-based signal generation and PCA-driven market/sector neutralization.

## What This Demonstrates

- **Cointegration-based pairs trading**: Identifying statistically related equity pairs using Engle-Granger methodology
- **Market/sector neutralization**: Isolating idiosyncratic returns via PCA regression to remove systematic risk factors
- **Signal construction**: Building mean-reversion signals from spread z-scores with adaptive hedge ratios
- **Backtesting framework**: Walk-forward validation with rolling lookback windows
- **Risk analytics**: Correlation persistence analysis and out-of-sample beta stability tests

## Key Results

- PCA-based sector hedging outperforms ETF regression for isolating idiosyncratic returns
- Hedge ratio persistence decays predictably with lookback window length
- Intra-sector pairs exhibit higher signal persistence than cross-sector pairs

See full analysis in [`notebooks/jpm_alpha_report.ipynb`](notebooks/jpm_alpha_report.ipynb)

## Repository Layout

```
ml_alphas_jpmorgan/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── jpm_alpha_report.ipynb      # Main analysis notebook
│   └── jpm_alpha_report_new_lambda.ipynb # Lambda parameter sensitivity
├── data/
│   └── README.md                         # Data sourcing instructions
├── reports/
│   └── JPmorgan.pdf                      # PDF research paper
```

## Quickstart

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ml_alphas_jpmorgan.git
cd ml_alphas_jpmorgan

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook notebooks/jpm_alpha_report.ipynb
```

### Demo: Generate Synthetic Pairs Signal

```python
import numpy as np
import pandas as pd

# Simulate cointegrated pair
np.random.seed(42)
n = 252
noise = np.random.randn(n)
x = np.cumsum(np.random.randn(n))
y = 0.8 * x + noise  # Cointegrated with x

# Compute spread z-score
spread = y - 0.8 * x
zscore = (spread - spread.mean()) / spread.std()

# Signal: short when zscore > 1.5, long when < -1.5
signal = np.where(zscore > 1.5, -1, np.where(zscore < -1.5, 1, 0))
print(f"Signal distribution: Long={sum(signal==1)}, Short={sum(signal==-1)}, Flat={sum(signal==0)}")
```

## Method Overview

1. **Data Preparation**: Winsorize returns (5th/95th percentile), z-score normalize
2. **Factor Extraction**: PCA on full universe for market factor, PCA within sectors for sector factors
3. **Idiosyncratic Returns**: Regress out market + sector factors from each stock
4. **Pair Selection**: Compute rolling correlations and cointegration tests on idiosyncratic returns
5. **Signal Generation**: Calculate hedge ratio via OLS, form spread, compute z-score
6. **Entry/Exit**: Enter when |z| > threshold, exit at mean reversion

## Notes & Limitations

- **No live trading code**: This is a research/backtesting framework only
- **Data not included**: Proprietary data excluded; see `data/README.md` for sourcing
- **Transaction costs**: Not modeled in current implementation
- **Survivorship bias**: Sample may contain survivorship bias depending on data source
- **Parameter sensitivity**: Results sensitive to lookback window, z-score thresholds

## References

- Avellaneda, M., & Lee, J. H. (2010). Statistical arbitrage in the US equities market. *Quantitative Finance*.
- Gatev, E., Goetzmann, W. N., & Rouwenhorst, K. G. (2006). Pairs trading: Performance of a relative-value arbitrage rule. *The Review of Financial Studies*.

---

*This project is for educational and research purposes only. Not financial advice.*
