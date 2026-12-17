# Testing a delayed response

I start with a contract and an underlying whose price might carry information about the outcome. The expected direction matters. For the Fed example a fall in the Treasury futures price is consistent with higher expected rates, so I reverse the return sign before comparing it with the Yes price.

I keep three questions separate.

1. **Was the price observable?** The [alignment example](data_alignment.md) retains the time of the last quote.
2. **How unusual was the move?** The [four-case notebook](../notebooks/04_multi_position_execution_backtest.ipynb) compares the discrepancy with prior observations. A large discrepancy can also occur when a stale quote finally updates.
3. **Could the order fill?** The [execution model](execution_realism.md) checks price and size at each book level. Several exits at one timestamp compete for the same liquidity.

The generated examples test these mechanics. A historical study would also need independent data, a predeclared evaluation window and sensitivity checks on timing and costs.
