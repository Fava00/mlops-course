# Exercise 3
1. Calibration table

| Window size | Seed | Reference glucose PSI | Drifted glucose PSI |
| - | - | - | - |
| 100 | 1 | 0.1493 | 0.4700 |
| 100 | 2 | 0.3666 | 0.2957 |
| 100 | 3 | 0.1735 | 0.3628 |
| 300 | 1 | 0.1141 | 0.3887 |
| 300 | 2 | 0.1891 | 0.2858 |
| 300 | 3 | 0.1475 | 0.2951 |
| 800 | 1 | 0.1194 | 0.3611 |
| 800 | 2 | 0.2329 | 0.3234 |
| 800 | 3 | 0.1511 | 0.3363 |

2. The chosen threshold and min_samples

I settled on a glucose PSI threshold of 0.24 with min_samples set to 300. The two cohorts are distinguishable only above that sample size: with just 100 samples, the reference PSI climbs as high as 0.3666 (seed 2), which overlaps with the drifted cohort's values and makes the two indistinguishable. At 300 and 800 samples, the gap becomes clean — the worst reference PSI is 0.2329 (800 samples, seed 2), still below the threshold, while even the lowest drifted PSI is 0.2858 (300 samples, seed 2), above it. So 0.24 draws a correct boundary between the two cohorts across these experiments.

3. What is the difference between INSUFFICIENT and NO_DRIFT?

The two verdicts answer different questions. INSUFFICIENT means the sample count falls below min_samples, so there isn't enough data for a trustworthy drift decision in either direction. NO_DRIFT means the sample count was adequate and, after evaluating the data, no gated feature crossed its threshold — i.e., a genuine "no drift" finding rather than an undecidable one.

# Exercise 4

1. Which metric did you choose, and why does the other one misjudge a cohort?
My choice was ROC-AUC with a min_drop of 0.04. On the known-good cohort, ROC-AUC actually rises from 0.8761 to 0.8789, but on the drifted cohort it falls to 0.8050. F1, by contrast, gives the opposite of the truth in both cases: it signals degradation on the known-good cohort (0.5905) and improvement on the drifted cohort (0.6970), relative to the training reference of 0.6667. The reason is that F1 depends on class prevalence and on where the classification threshold sits — both of which shift independently of real model quality.

The calibration experiments back up the chosen threshold: across those runs, the worst ROC-AUC drop seen on the known-good cohort was 0.0197, while even the mildest drop on the drifted cohort was 0.0484 — a clean separation around 0.04.

2. Cases and actions

| Case | numbers | What i would do |
| - | - | - |
| Drift and degradation | PSI = 0.2506; ROC-AUC: 0.8761 → 0.8265, drop = 0.0496 | Page on-call, roll back to the previous model version, and assess whether retraining is needed. |
| Drift, no degradation	| PSI = 0.2506; ROC-AUC drop = 0.0496 against the earlier min_drop of 0.05 | File a ticket, look into the distribution shift, and keep monitoring. No automatic retraining. |
| Degradation, no drift | PSI = 0.2358 in drift-vs-contract; ROC-AUC: 0.8761 → 0.8050 in drift-impact | Examine possible concept drift, label changes, or model defects; roll back if warranted. |

Two caveats: the second case only triggers under the earlier (looser) degradation threshold, and the third case combines figures from two separate experiments on the drifted cohort rather than one unified report. Under the final policy, neither pattern appeared in any of the additional 20 calibration runs.