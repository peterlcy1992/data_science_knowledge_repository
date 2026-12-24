---
id: arxiv-reliability-horizon-forecast-recalibration
title: "The Reliability Horizon: A Temporal Stress Test for Forecast Recalibration"
source: "arXiv (stat.AP) — Adarsh Agrawal (Stony Brook University)"
url: "https://arxiv.org/abs/2612.37000"
published: "2026-12"
added: "2026-12-24"
category: forecasting-timeseries
tags: [calibration, recalibration, prediction-markets, llm-forecasting, temporal-validation, equivalence-testing, holm-correction, log-score, deployment-decisions]
novelty: 3
sourced_via: "full-text fetch"
---

# The Reliability Horizon: A Temporal Stress Test for Forecast Recalibration

**Source:** [arXiv (stat.AP) — Adarsh Agrawal (Stony Brook University)](https://arxiv.org/abs/2612.37000) · Published 2026-12 · Added 2026-12-24
**Category:** Forecasting & Time Series · **Tags:** `calibration`, `recalibration`, `prediction-markets`, `llm-forecasting`, `temporal-validation`, `equivalence-testing`, `holm-correction`, `log-score`, `deployment-decisions`

## TL;DR

Adjusting forecast probabilities so that "70%" really happens 70% of the time often looks good on past data and then fails. This paper proposes a rule: deploy the adjustment only if the gain survives a check for multiple testing, does no material harm to forecast quality, and shows up again on later events. The correction for the prediction market Kalshi passed. Small apparent gains for groups of language-model forecasters did not, and on later events one correction made forecasts significantly worse by log score. The tests could not rule out small real gains.

## 1. Business context

- **The decision.** After building a forecaster, should you ship a recalibration step on top? The usual evidence is a better calibration score on past data.
- **Three claims that get merged.** *Trend:* does calibration change with lead time? *Equivalence:* is any change negligible? *Benefit:* does a correction help future forecasts? Each needs its own evidence.
- **A hidden trap.** Markets open six months ahead are a selected subset of those open one day ahead. Comparing the two mixes lead time with the type of market.

## 2. Technical details

**The rule**

| Stage | Requirement | If it fails |
|---|---|---|
| 1. Screen | Reliability gain on held-out folds, Holm-corrected across model groups | Skip |
| 2. Utility | Log score and decision loss not worse than set tolerances | Reject |
| 3. Time | Gain and utility confirmed on later events; for model forecasts, also on predictions frozen in advance | Skip or reject |

**Data**

- **Markets:** 1,481 resolved Polymarket markets, of which 633 are observed at all five lead times (1 day to 6 months); 389 on Metaculus; 183 on Kalshi.
- **Models:** nine language models in three groups, tested on 318 past markets, 111 later events and 312 resolved forecasts frozen before the outcome.

**Methods.** Isotonic, Platt and beta recalibration, five-fold cross-fitting, and a bootstrap that resamples whole markets.

## 3. Impact — potential & realized

**Realized: does calibration decay with lead time?** Average calibration error, same markets at every lead time:

| Venue | 1 day | 6 months | Trend |
|---|---|---|---|
| Polymarket | 0.014 | 0.030 | None detected (p = 0.41) |
| Metaculus | 0.021 | 0.031 | None detected (p = 0.35) |
| Kalshi | 0.034 | 0.148 | Clear (p < 0.001) |

"None detected" is not "no change": on Polymarket, equivalence held at a tolerance of 0.04 but not at the stricter 0.02.

**Realized: decisions**

- **Kalshi: recalibrate.** Reliability gain +0.039 on past markets and +0.031 (interval +0.009 to +0.055) on 67 later ones, with utility checks passed.
- **Language models: do not.** Two of three groups had intervals just above zero on past data, but none passed the multiple-testing correction (all adjusted p = 0.149).
- **What shipping would have cost.** For the smaller, cheaper models, log score on later events fell by 0.093 (interval −0.151 to −0.036).

**Power.** The full procedure caught a large planted defect in 91.7% of simulated runs and a small one, the size seen in the language models, in only 23.4%.

**Limits stated by the author.** Long-lived, liquid markets dominate. Few six-month forecasts have resolved (8 of 21). Tolerances are choices specific to the application. Models may know past outcomes from training, which only the frozen forecasts fully rule out.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — standard checks assembled into a clear go/no-go rule

**What is new.** Little in the statistics: cross-fitting, Holm, non-inferiority and a later holdout are all standard. The value is in ordering them into a rule with three possible answers, and showing that the rule says "yes" at least once.

**"Skip" is the interesting outcome.** With 23% power for small effects, the rule usually blocks small real gains too. That is defensible, since a needless correction adds risk, but it is a policy choice. The paper is open about it.

**Caveats**

- *The case for "yes" is thin.* It rests on one venue and 67 later events.
- *One oddity in the screening table.* The flagship group's interval sits further from zero than the efficient group's, yet its p-value is larger (0.061 against 0.050). The paper does not explain this. The decision stands either way, since neither meets the first Holm threshold of 0.017.
- *Calibration error depends on binning.* The author checks several estimators on Polymarket and the pattern holds.

**What to do on Monday.** Treat a recalibration map like a feature launch. Write the tolerance down first, fit on the past, freeze it, and score it on the next month. If you cannot wait, keep the raw forecasts.

### Similar / related work

- [**Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis**](2026-12-09-arxiv-model-edge-or-miscalibration-polymarket-tennis.md) (in this bank) — also uses forecasts logged before the outcome, and also finds calibrated market prices
- [**Time-Varying Recalibration of Forecast Distributions**](2026-11-18-arxiv-time-varying-recalibration-forecast-distributions.md) (in this bank) — lets the correction change over time instead of asking once whether to deploy it
- [**How Much Fresh Data Should CTR Recalibration Use? A Temporal Evaluation of Post-hoc Calibration**](2026-11-03-arxiv-ctr-recalibration-temporal-evaluation-fresh-data.md) (in this bank) — the same time-aware question for ad click prediction

### Jargon buster

- **Calibration** — Events given a 70% chance should happen about 70% of the time.
- **Recalibration** — A final adjustment that maps raw probabilities to better-calibrated ones.
- **Expected calibration error** — The average gap between stated probability and observed frequency, computed in bins.
- **Log score** — A measure that heavily penalizes confident wrong forecasts.
- **Holm correction** — A way to control false positives across several tests.
- **Non-inferiority** — Evidence that something is not worse than a chosen tolerance.
- **Cross-fitting** — Fitting on some folds and scoring on others, so data are never scored by a model that saw them.
