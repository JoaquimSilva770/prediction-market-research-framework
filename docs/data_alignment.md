# Matching quotes to decision times

Suppose the underlying moves at 09:02:00. The last prediction quote arrived at 09:00:12 and the next arrives at 09:02:08. At 09:02:00 I can use only the first quote, which is already 108 seconds old.

In [the alignment function](../src/data/timestamp_alignment.py), a backward as-of join keeps the original quote time in `prediction_timestamp_utc`. The age in `prediction_stale_minutes` is 1.8 in this example. If the age exceeds the chosen limit, the joined quote fields become missing.

An unchanged price can come from a fresh observation. I measure age from the observation time, independently of the last price change.

When working with bars, the decision time must reflect when the close became available. A bar labelled with its start time can contain later observations. In particular, `resample_last_observation` uses pandas' default interval labels, so a one-minute bar labelled 09:02 can contain the 09:02:08 quote.
