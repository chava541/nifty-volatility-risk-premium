# NIFTY Volatility Risk Premium

Two linked studies that test whether NIFTY 50 weekly options are mispriced against realised volatility, using minute-level data and a full Indian transaction cost model.

**Finding:** neither study shows a reliable edge. The first strategy loses money, and the second makes a small profit from only 25 trades.

| | 1. Regime-conditioned | 2. Maturity-matched |
|---|---|---|
| Notebook | [`01_regime_conditioned_volatility_strategy.ipynb`](01_regime_conditioned_volatility_strategy.ipynb) | [`02_maturity_matched_vrp_strategy.ipynb`](02_maturity_matched_vrp_strategy.ipynb) |
| Signal | Implied volatility minus 20-day realised volatility, plus implied volatility percentile | Implied volatility minus a forecast over the option's remaining life |
| Trades | 29 (5 long straddles, 24 short strangles) | 25 (all short strangles) |
| Net P&L on INR 1,000,000 | INR -20,833 | INR +16,147 |
| Win rate | 62% | 72% |
| Profit factor | 0.80 | 1.13 |

Trades cover January 2024 to November 2025.

![Equity curve of the regime-conditioned strategy](figures/01_equity_curve.png)

## Study 1: regime-conditioned strategy

- Buys an at-the-money straddle when volatility looks cheap, and sells a 25-delta strangle when it looks rich.
- Signals use the last bar before 10:00, entries happen one minute later, and exits are checked every minute.
- Only 2 of 12 threshold combinations are profitable.
- The walk-forward test gains INR 17,295, but on 20 trades, which is too few to confirm an edge.
- The full write-up is in [`docs/regime_strategy_documentation.pdf`](docs/regime_strategy_documentation.pdf).

![Parameter sensitivity](figures/01_parameter_sensitivity.png)

## Study 2: maturity-matched forecast

Compares HAR-RV, EWMA, GJR-GARCH and a random walk at horizons of 7 to 15 sessions, then trades on the best forecast.

- HAR-RV has the lowest average QLIKE (0.245, against 0.265 for the random walk).
- The random walk is still better on RMSE (0.052 against 0.062) and on MAE.
- Larger premiums did not lead to better trades. The correlation between premium and P&L is -0.37.

![Forecast errors by horizon](figures/02_forecast_errors.png)

## Known issues

- **One trade is missing from the study 2 performance table.** It closed on Saturday 1 February 2025, a special session that is not in the notebook's daily calendar. The table and equity curve therefore end at INR 1,007,263, while the trade log gives INR 1,016,147. The figure in the table above uses the trade log.
- **Study 2 forecasts intraday variance only.** Implied volatility also covers overnight moves, so the measured premium is biased upward.
- **Lot sizes differ.** Study 1 uses 25 before January 2025 and 75 after. Study 2 uses 75 throughout.
- Fills use last traded prices plus slippage, because the data has no bid and ask quotes.
- Positions are not delta hedged, and drawdowns use realised P&L only.

## Data

The market data is not included. To run the notebooks, supply your own files and edit `SPOT_PATH` and `OPTIONS_ROOT`:

- **Spot:** one CSV with `date, open, high, low, close, volume`, one row per minute.
- **Options:** `<YYYYMMDD>/<strike><CE or PE>_<YYYYMMDD>.csv` with `Date, Timestamp, Open, High, Low, Close, Volume, OI, Ticker`.

All results are saved inside the notebooks, so you can read them without the data. Trade logs and summary tables are in [`results/`](results).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```
