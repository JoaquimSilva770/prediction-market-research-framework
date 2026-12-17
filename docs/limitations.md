# Limits of the simulation

The four cases share a synthetic return process. The sign of the Fed proxy and the random seeds differ, but the code imposes the same update schedule and delayed response. The examples cannot tell us which market adjusts fastest.

The discrepancy subtracts a change in probability from an underlying return. A rolling z-score rescales that difference. It does not estimate how sensitive each contract should be to the underlying.

The order book resets on each input row. Orders share depth within a row, but a repeated snapshot can make the same liquidity appear available again. The model omits queue priority, latency and the effect of an order on subsequent prices. A final bid can also be too small to liquidate the full position.

All thresholds, sizes and holding periods are illustrative. No live or historical strategy returns are reported.
