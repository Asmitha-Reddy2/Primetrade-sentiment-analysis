# Trader Performance vs Market Sentiment Analysis

## Objective
Analyze how market sentiment (Fear vs Greed) relates to trader behavior and performance on Hyperliquid, with the goal of identifying actionable insights that can inform trading strategies.

---

## Datasets

### 1. Bitcoin Market Sentiment (Fear/Greed)
- Columns: Date, Classification
- Sentiment classified as `Fear` or `Greed`
- Source: Provided by Primetrade.ai

### 2. Historical Trader Data (Hyperliquid)
- Fields include: Account, Symbol, Execution Price, Size, Side, Time, Closed PnL, etc.
- Covers historical trade-level activity for multiple traders

---

## Methodology

### Data Preparation
- Loaded both datasets using pandas
- Checked dataset dimensions, missing values, and duplicates
- Converted timestamps to datetime format
- Aggregated trader data to daily level
- Aligned both datasets on date for analysis

### Feature Engineering
Key metrics derived:
- Daily PnL per trader
- Win rate (percentage of profitable trades)
- Number of trades per day
- Average trade size
- Long/Short trade ratio
- Trade frequency per account

Sentiment was encoded as:
- `Fear = 0`
- `Greed = 1`

---

## Analysis & Insights

### Performance vs Sentiment
- Trader PnL shows higher volatility during Fear periods
- Median performance is generally stronger or more stable during Greed regimes
- Win rates do not significantly improve during Fear despite increased activity

### Behavioral Changes
- Traders tend to increase trade frequency during Fear
- Trade sizes are more variable during Fear regimes
- Frequent traders adapt better across sentiment regimes than infrequent traders

### Trader Segments
- Frequent vs infrequent traders
- Consistent vs inconsistent performers
- High activity traders show more stable outcomes across regimes

---

## Strategy Recommendations

### Strategy 1: Risk Adjustment During Fear
During Fear regimes, reduce average trade size—especially for high-frequency traders—to limit drawdown risk without exiting the market entirely.

### Strategy 2: Sentiment-Based Participation Filtering
Infrequent traders should prioritize participation during Greed regimes, while frequent traders can remain active across regimes with adjusted risk exposure.

---

## Limitations
- Leverage-based analysis was limited due to incomplete leverage data
- Results are based on historical patterns and do not guarantee future performance

---

## How to Run

1. Clone the repository
2. Create a virtual environment (optional but recommended)
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn

---

## Tools & Environment
- Python 3.x
- pandas, numpy, matplotlib
- Jupyter Notebook
- OS: Windows 11

