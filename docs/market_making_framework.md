# Inventory and quotes

In [notebook 03](../notebooks/03_market_making_backtester_skeleton.ipynb), I shift the quote midpoint by the position I already hold.

```text
quote midpoint = fair value - inventory * skew
bid = quote midpoint - spread / 2
ask = quote midpoint + spread / 2
```

With the notebook's spread of 0.04 and skew of 0.006, holding three units shifts both quotes down by 0.018. At a fair value of 0.50, I bid 0.462 and offer 0.502. Both prices are clipped to the interval from 0 to 1.

The notebook draws fills at random subject to the inventory limit. The fill probability does not respond to queue position or adverse selection. I track spread capture separately and mark inventory at fair value. The final series deducts transaction costs and a quadratic inventory penalty from cash plus marked inventory.
