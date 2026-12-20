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

## Real cases added (20 December 2026)

Five notebooks now end with a "Real case" section that runs the tool on a named market case and keeps its output. Each was re-run on 20 December 2026 on Yahoo Finance data.

| Notebook | Real case | Result on this run |
|---|---|---|
| markowitz_portfolio_optimizer | The ten largest NIFTY 50 constituents (NSE factsheet, 30 Nov 2026), five years to 30 Nov 2026, beside their index weights rescaled to 100% | Max-Sharpe mix drops HDFC Bank, Reliance, L&T, SBI and Kotak. Largest gap: Axis Bank, +23.18 percentage points over its rescaled index weight |
| pairs_trading | HDFC Bank and ICICI Bank, tested on each twelve-month window from Dec 2023 to Nov 2026 | Not cointegrated at 5% in any of the three windows (p = 0.57, 0.57, 0.49) |
| value_at_risk | Tata Steel. VaR estimated on Feb 2018 to Jan 2020, then tested on Feb to Apr 2020; repeated for 2026 | 99% historical VaR (5.72%) breached on 10 of 57 days in the crash, against 0.6 expected (Kupiec p < 0.001). In 2026: 2 breaches against 2.2 expected |
| event_driven_backtester | TCS 10/30 crossover, 2020 to 2022, against NIFTYBEES buy-and-hold as a NIFTY 50 total-return proxy (the NSE TRI file was unreachable) | Strategy +10.93% against the proxy's +53.02%, trailing by 42.09 percentage points |
| market_regime_detection | NIFTY 50 (^NSEI), Jun 2019 to Nov 2026 | The only Bear days are in 2020 (29); 21 of the 37 trading days from 15 Feb to 15 Apr 2020 are labelled Bear |

Also fixed: in the optimiser and pairs tools, a bare symbol was looked up before its `.NS` form, so `INFY` resolved to Infosys's NYSE ADR in dollars. NSE is now tried first.

Not done: the Black-Scholes comparison against NSE option settlement prices, because NSE's F&O bhavcopy could not be downloaded from the environment used for these runs.
