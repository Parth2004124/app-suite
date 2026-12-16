# Fixed quant notebooks

Corrected copies of nine of the Colab notebooks linked from the Quant Projects page. Each was re-run on 16 December 2026 with the same inputs as the saved Colab run, so the outputs reflect current Yahoo Finance data.

To use one, open it in Colab (File > Upload notebook, or `https://colab.research.google.com/github/Parth2004124/app-suite/blob/main/quant-ml/notebooks/<file>.ipynb`) and save it over the Drive copy the page links to.

| Notebook | What changed |
|---|---|
| event_driven_backtester | Max drawdown was computed in rupees on the portfolio value and printed as a percentage (the saved run showed 7,087,858%). It is now measured on the equity curve as a fraction of the running peak (25.6% on the same TCS run). The loop no longer uses deprecated positional Series indexing. |
| trading_battle_simulator | Final values were printed with `$` for NSE tickers; the currency now follows the exchange (₹ for .NS/.BO). |
| monte_carlo_options | Same currency fix. "Fair price to pay" is now "simulated value", and the stray `$` in the drift chart title is gone. |
| stock_price_predictor | Same currency fix. Adds a naive "tomorrow = today" benchmark next to the model's MSE and R², with a note that R² on price levels is high for almost any model. On the re-run the regression did not beat the naive benchmark (MSE 2,466 vs 2,444). |
| black_scholes_visualizer | Removed `matplotlib.use('TkAgg')` and the "close the plot window" prompt, which only make sense for a desktop script. |
| pairs_trading | The "Overbought (Z-Score > {threshold})" line was missing its `f` prefix and printed the braces literally. |
| market_regime_detection | Output said "BUY", "EXIT", "BUY ALL" and "EXIT ALL", which reads as trading advice. It now prints the regime label (bull, bear, neutral) and states that it is not a recommendation. |
| value_at_risk | Removed a leftover debug print of the DataFrame's column index. |
| markowitz_portfolio_optimizer | Silences the yfinance "possibly delisted" errors that appeared for every NSE ticker while the tool tried the bare symbol first. |

Not changed: basket trading (Bayesian optimisation), Smart Predict-then-Optimize and RL hedging. The last two need PyTorch, which could not be installed in the environment used for the re-runs, so they were left as they are. One observation on RL hedging: after its short training run, the DQN's P&L standard deviation (21.86) was about five times delta hedging's (4.30), so more training episodes would likely be needed before it hedges competitively.
