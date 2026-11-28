# Exercise 1

1. This is not something I would approve. Adding age as a label inflates metric cardinality: with roughly 100 distinct age values and 2 possible outcomes, the metric would expand from 2 to as many as 200 time series per replica — an increase of 198 series. Worse, because age is a floating-point value, the real cardinality could be far higher. A better approach would be to keep this data in a privacy-controlled analytics system, or to bucket ages into a small set of predefined ranges before exposing them as metrics.

# Exercise 2

2. This approach doesn't hold up. Taking the average of per-replica p95 values does not yield the true overall p95 — the result is especially misleading when traffic is unevenly distributed across replicas.

The correct query is:

histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

By summing the histogram buckets across all replicas before computing the quantile, this query produces the genuine global 95th percentile and correctly accounts for both differing request volumes and differing latency distributions per replica.

# Exercise 4

I could not sign off on a 99.9% availability target given the current setup. Moving from the present SLO to 99.9% shrinks the monthly error budget from 432 minutes to 43.2 minutes per 30 days, and the fast burn-rate alert threshold tightens from 14.4% to 1.44%. With only a single replica, the service remains a single point of failure and cannot reliably sustain that budget. My position would be to first harden the infrastructure — deploy multiple replicas, adopt rolling deployments, and enable automatic failure recovery — and only commit to the stricter SLO once we've verified the service can consistently meet it.