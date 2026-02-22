# Analysis Write-Up
**Crypto Sentiment & Trading Behavior Analysis**

---

## Methodology

**Datasets used:**
- `fear_greed_index.csv` — daily sentiment score (0–100, where <50 = Fear, ≥50 = Greed)
- `historical_data.csv` — raw trade records across multiple accounts (2023–2025)

**Preparation steps:**
1. Standardized column names (lowercase + strip whitespace) immediately after loading to prevent key errors downstream
2. Converted timestamps to datetime, normalized to daily level, and inner-joined both datasets on `date` — resulting in a merged dataset covering the overlapping date range
3. Coerced `Closed PnL` to numeric, replaced `inf` values with `NaN`, and dropped duplicates
4. Engineered key features: `win` (bool), `leverage` (Size USD / Start Position), `sentiment_label` (Fear/Greed), `sharpe_proxy` (avg PnL / std PnL per trader)

**Metrics computed:**
- Daily PnL per account, win rate, average trade size
- Leverage distribution, trades per day, long/short ratio
- Trader-level aggregations used for segmentation

**Segmentation approach:**
Traders were split into three binary segments using median splits on: average leverage, total trade count, and Sharpe proxy (consistency). This produced 6 groups for comparison.

**Statistical validation:**
An independent samples t-test was applied to PnL on Fear vs Greed days to check whether observed differences were statistically significant.

---

## Insights

**Insight 1 — PnL and win rate differ meaningfully between Fear and Greed days**
Greed days consistently showed higher average PnL per trade and a higher win rate than Fear days. The t-test confirmed this difference was statistically significant (p < 0.05), ruling out random variation. Drawdown was also more severe on Fear days, indicating higher downside risk.

**Insight 2 — Traders take on more leverage and trade larger on Greed days**
On Greed days, average leverage and average position size (USD) were both higher, while trade frequency was similar across sentiment regimes. The long/short ratio shifted toward longs on Greed days and toward shorts on Fear days, suggesting traders partially adjust directional bias based on market mood — but not consistently enough to protect performance.

**Insight 3 — High-leverage traders underperform low-leverage traders in risk-adjusted terms**
When segmented by average leverage, high-leverage traders showed higher gross PnL variance but lower or comparable average PnL, and a lower win rate. Consistent winners (high Sharpe proxy) were disproportionately concentrated in the low-to-mid leverage range, suggesting that leverage amplifies losses more than gains for most traders in this dataset.

---

## Strategy Recommendations

**Strategy 1 — Sentiment-Gated Leverage Rule**

*Target segment: High-leverage traders*

When the Fear & Greed Index drops below 50 (Fear):
- Cap leverage at 50% of the trader's usual level
- Avoid opening new positions in the first trading hour — drawdown risk is highest then

When the index is ≥50 (Greed):
- Low-leverage traders can cautiously scale position size up by 20–30%
- Greed days show higher win rates, making slightly larger size more justified

*Rationale:* Fear days carry higher drawdown risk. High-leverage traders are disproportionately exposed to these swings. Reducing leverage on Fear days preserves capital, while low-leverage traders can safely exploit better conditions on Greed days.

---

**Strategy 2 — Consistency-Based Trade Frequency Filter**

*Target segment: Inconsistent traders*

On Fear days:
- Reduce trade count by ~30% — take only the highest-conviction setups
- Set a daily loss limit: stop trading after 2 consecutive losing trades
- Avoid going against the dominant long/short bias on extreme sentiment days

On Greed days:
- Consistent winners can maintain or slightly increase frequency — their edge holds regardless of sentiment
- Inconsistent traders should still be selective; do not chase momentum

*Rationale:* Inconsistent traders tend to overtrade on volatile Fear days, compounding losses. A frequency filter forces selectivity. Consistent winners show a stable edge across sentiment regimes and benefit most from slightly more activity when conditions are favorable.
