## Trader Behavior vs Bitcoin Market Sentiment

This mini-project explores how trader performance on Hyperliquid relates to the Bitcoin Fear & Greed Index.

### Files

- **`trader_sentiment_analysis.ipynb`**: Main analysis notebook (data loading, cleaning, joins, plots, and summary table).
- **`data/hyperliquid_trades.csv`**: Historical trader data from Hyperliquid (as provided).
- **`data/fear_greed_index.csv`**: Bitcoin Fear & Greed index history.

### How to run

1. Create and activate a Python environment (3.9+ recommended).
2. Install basic dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. From the project folder, launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `trader_sentiment_analysis.ipynb` and run all cells.

### Analysis outline

The notebook:
- Cleans and standardizes the Hyperliquid trade data (timestamps, PnL, sizes).
- Aggregates PnL, win rate, and volume at the `(account, day)` level.
- Joins each trading day with the corresponding Fear & Greed index value and classification.
- Visualizes how **daily PnL, win rate, and trading volume** vary across sentiment regimes (Extreme Fear → Extreme Greed).
- Produces a **summary table** with mean/median PnL, win rate, and activity by sentiment regime to support written insights.

You can extend it with:
- Simple predictive models (e.g., logistic/linear regression based on `fg_value` and trader features).
- Cohort-level analyses (e.g., top vs bottom PnL traders, high vs low leverage users).
- A short written section (in markdown) with 3–5 key, actionable insights for trading strategy and risk management.

