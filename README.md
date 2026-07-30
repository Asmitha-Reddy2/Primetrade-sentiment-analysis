# 📊 Trader Performance vs. Market Sentiment Analysis

![Python](https://img.shields.io/badge/python-3.x-blue)
![Jupyter](https://img.shields.io/badge/notebook-Jupyter-orange)
![Status](https://img.shields.io/badge/status-analysis%20complete-brightgreen)

An exploratory data analysis of how Bitcoin market sentiment (Fear vs. Greed) relates to trader behavior and performance on Hyperliquid, based on data provided by Primetrade.ai.

## Table of Contents
- [Why This Project Exists](#why-this-project-exists)
- [Datasets](#datasets)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Running the Analysis](#running-the-analysis)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Why This Project Exists

Market sentiment is widely believed to influence trading behavior, but that relationship is rarely tested against real trade-level data. This project pairs a daily Fear/Greed sentiment index with historical Hyperliquid trade records to see whether sentiment regimes actually correspond to measurable differences in trader activity and performance — and to practice the full applied-analytics workflow: cleaning, feature engineering, aggregation, and insight generation with pandas.

## Datasets

| Dataset | Contents | Source |
|---|---|---|
| `Data/fear_greed_index.csv` | Daily date + Fear/Greed classification | Provided by Primetrade.ai |
| `Data/historical_data.csv` | Trade-level records (account, symbol, price, size, side, time, closed PnL) | Hyperliquid |

## Methodology

**Data preparation.** Load both datasets, check for missing values and duplicates, convert timestamps, aggregate trades to a daily level, and align both datasets by date.

**Feature engineering.** Derive daily PnL per trader, win rate, trade count, average trade size, and long/short ratio. Sentiment is encoded as `Fear = 0`, `Greed = 1`.

**Analysis.** Compare performance and behavior across sentiment regimes and trader segments (frequent vs. infrequent, consistent vs. inconsistent).

## Key Findings
- PnL is more volatile during Fear periods; median performance tends to be stronger during Greed.
- Trade frequency and trade-size variability both increase during Fear, without a corresponding improvement in win rate.
- Frequent traders adapt more consistently across sentiment regimes than infrequent traders.

Full reasoning and charts are in [`notebooks/analysis.ipynb`](notebooks/analysis.ipynb).

## Project Structure

```
.
├── Data/
│   ├── fear_greed_index.csv     # Daily sentiment classification
│   └── historical_data.csv      # Hyperliquid trade-level data (~45 MB)
├── notebooks/
│   └── analysis.ipynb           # Full data prep, feature engineering, and analysis
├── requirements.txt
└── README.md
```

## Installation

**Requirements:** Python 3.x, Jupyter Notebook.

```bash
git clone https://github.com/Asmitha-Reddy2/Primetrade-sentiment-analysis.git
cd Primetrade-sentiment-analysis
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux
pip install pandas numpy matplotlib seaborn jupyter
```

Note: `requirements.txt` is currently empty — install the packages above directly, or populate the file yourself with `pip freeze > requirements.txt` after installing.

## Running the Analysis

```bash
jupyter notebook notebooks/analysis.ipynb
```

Run all cells in order — later cells depend on the aggregated dataframes built earlier in the notebook.

## Limitations
- Leverage-based analysis was limited due to incomplete leverage data.
- Findings are based on historical patterns only and are not predictive of future performance.
- This is exploratory analysis, not a trained predictive model.

## Troubleshooting

| Symptom | Likely Cause |
|---|---|
| Notebook is slow to load/run | `historical_data.csv` is ~45 MB — allow extra time for `pandas.read_csv` |
| `FileNotFoundError` for a CSV | Run Jupyter from the repository root so relative paths resolve correctly |
| Missing package errors | Re-run the `pip install` command under Installation |

## License

No license file is currently included in this repository — all rights reserved by default.
