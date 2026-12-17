# Fills and open positions

[Notebook 04](../notebooks/04_multi_position_execution_backtest.ipynb) has one row per minute for each outcome. A positive signal can buy Yes and a negative one can buy No. Entries need valid history, enough time left, a fresh two-sided book and an ask within the price limit.

## Buying across levels

I compare each ask with the best bid on that row. The largest acceptable difference is `adjusted_max_spread`. It rises with the absolute rolling deviation up to a fixed cap. The engine buys from the cheapest ask up to this limit, stopping when it fills the requested size or runs out of eligible depth. A zero fill leaves the position list unchanged.

## Exits

I measure the stop loss from the entry bid so that paying the initial spread cannot trigger it on its own. In the example the stop activates after ten minutes. The take profit uses the average entry fill price and is active immediately.

An exit requires a fresh bid for the outcome held. It can use that bid even when the ask is missing. All positions exiting against one snapshot share its three bid levels. A partial exit leaves the remaining quantity open with its original cost per unit and exit thresholds.

The engine attempts a final sale on the last row for each outcome. Depth resets between rows. If successive rows repeat the same snapshot, the model may overstate available liquidity.

## Reading the results

The [backtester](../src/backtesting/multi_position_backtester.py) returns three tables.

- **Exit fills.** Each sale contributes to realised P&L. Exit volume counts shares sold. Win rate and average P&L combine all the fills for each completed position.
- **Row diagnostics.** A row records entry eligibility, any actual entry and the number of open positions after processing that row.
- **Open positions.** The remaining cost basis stays on the ledger. I use the last fresh bid on the final row for an indicative mark. Total P&L stays missing if any position lacks a valid mark. Even a valid bid may have too little size to liquidate the full position.

Execution prices include the spread and any movement through the displayed levels. The example excludes exchange fees and latency costs.
