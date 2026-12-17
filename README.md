# Prediction Market Research Framework

If Tesla rallies and the price of a related contract barely moves, can I still buy at the ask I saw? I built a Python backtester to check how quote age, the bid-ask spread and available size affect that trade.

Start with the [four-case execution notebook](notebooks/04_multi_position_execution_backtest.ipynb). I use **synthetic prices and order books** throughout. The generator updates the Yes price every four minutes using a delayed response to the underlying. That gives the engine a known lag to work with. Whether the lag exists in real markets remains an empirical question.

## Contracts and underlying markets

| Contract | Reference series | What matters for the signal |
|---|---|---|
| Tesla closes above $390 at the end of June 2026 | TSLA | The closing price determines the outcome. |
| Bitcoin reaches a new all-time high by 30 September 2026 | BTC-USD | A high between minute closes can be missed. |
| Crude oil reaches a new all-time high by 30 September 2026 | CL=F | The active futures contract can change during the window. |
| The Fed raises rates by 25 bp at its September 2026 meeting | ZT=F | I reverse the sign of the two-year Treasury futures return. |

The tickers identify the [economic relationships](docs/four_case_design.md). The simulator uses a common price generator with separate seeds and the sign convention above. It does not price the contracts from their settlement rules.

## From signal to fill

I subtract the change in the Yes midpoint from the signed underlying return. I compare that difference with its recent history, leaving the current observation out of the rolling mean and standard deviation. A large positive deviation points to Yes and a large negative one to No.

A buy can fill across several ask levels up to the spread limit. When several positions exit against the same snapshot, they share the available bids. Each sale reduces the depth left for the next one.

![Open positions and cumulative realised P&L on simulated order books](docs/figures/four_case_execution_diagnostics.png)

In the saved run all four cases lose money despite the built-in delay. The lower panel includes realised P&L from exit fills. The [accounting notes](docs/execution_realism.md) explain how the engine handles partial exits and positions left open at the end.

## Notebooks

1. [Quote alignment and signals](notebooks/01_synthetic_prediction_market_signal.ipynb) matches each minute to the latest available quote.
2. [Event windows](notebooks/02_synthetic_event_backtest.ipynb) allows one position at a time and charges a cost on each side.
3. [Market making](notebooks/03_market_making_backtester_skeleton.ipynb) adjusts quotes as inventory changes.
4. [Execution across four contracts](notebooks/04_multi_position_execution_backtest.ipynb) tracks each position and its fills separately.

## Run locally

From the repository root in macOS or Linux, run

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export PYTHONPATH="$PWD/src${PYTHONPATH:+:$PYTHONPATH}"
python -m pytest -q
```

In the same terminal, start Python with `python` to try this example, or use `jupyter notebook notebooks/` to open the notebooks. The notebooks set their own import paths.

```python
from data.synthetic_data import make_synthetic_market_data
from data.timestamp_alignment import align_prediction_to_underlying
from features.rolling_features import add_rolling_zscore

underlying, prediction = make_synthetic_market_data(seed=7)
aligned = align_prediction_to_underlying(underlying, prediction)
features = add_rolling_zscore(aligned, column="underlying_return", window=30)
print(features[["timestamp_utc", "prediction_stale_minutes", "underlying_return_zscore_30"]].tail())
```

The examples run offline once installed. They contain no live order routing or historical strategy performance. See [limitations](docs/limitations.md) for the assumptions behind the simulated fills.
