# Backtest checks

- Match quotes using the time each observation became available. Keep the original timestamp so stale quotes can be identified.
- Keep the signal, the order size and the filled quantity separate. A signal can pass the entry checks and still receive no fill.
- Charge costs on the quantity traded. Keep any unfilled balance on the position ledger.
- Check that the exit book matches the outcome held. A bid for No cannot close a Yes position.
- Reconcile realised P&L, residual cost and the final mark before comparing runs. If a fresh bid is missing, report the exposure and leave total P&L undefined.
- Fix the signal window and execution assumptions before evaluating another period. Selecting them on the evaluation period would overstate performance.
