# Crypto Sentiment & Trading Behavior Analysis

A data analysis project exploring how the **Fear & Greed Index** affects crypto trader performance and behavior across multiple accounts.

---

## Project Structure

```
├── full_analysis.py        # Complete analysis script (Parts A, B, C)
├── README.md               # This file
└── WRITEUP.md              # Methodology, insights, strategy recommendations
```

---

## Setup

### Requirements

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### Data needed (not included)
Place these two CSV files in the same folder before running:
- `fear_greed_index.csv` — daily Fear & Greed Index values
- `historical_data.csv` — trade-level data with columns: `Timestamp`, `Account`, `Closed PnL`, `Size USD`, `Start Position`, `Direction`

---

## How to Run

### Option 1 — Jupyter Notebook
1. Open `full_analysis.py` in Jupyter
2. Copy each section into a separate cell
3. Run cells top to bottom (Shift + Enter)

### Option 2 — Script
```bash
python full_analysis.py
```

### Before running — update the file paths
Edit lines 18–19 in the script to point to your CSV files:
```python
sentiment = pd.read_csv("path/to/fear_greed_index.csv")
trades    = pd.read_csv("path/to/historical_data.csv")
```

Also verify your sentiment score column name (line ~70):
```python
SENTIMENT_COL = 'value'   # change if your column is named differently
```

---

## Output

Running the script produces **6 charts** saved to your working directory:

| File | Contents |
|---|---|
| `chart1_performance.png` | Avg PnL, Win Rate, Drawdown — Fear vs Greed |
| `chart2_pnl_boxplot.png` | PnL distribution boxplot by sentiment |
| `chart3_behavior.png` | Trade frequency, leverage, position size by sentiment |
| `chart4_long_short.png` | Long/Short ratio by sentiment |
| `chart5_segments.png` | Trader segment comparison (3 segments) |
| `chart6_leverage_scatter.png` | Leverage vs Total PnL coloured by consistency |

---

## Skills Demonstrated
`Python` `Pandas` `NumPy` `Matplotlib` `Seaborn` `SciPy` `EDA` `Feature Engineering` `Statistical Testing` `Data Cleaning`
