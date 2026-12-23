---
id: arxiv-conformal-prediction-time-series-large-scale-study
title: "Conformal Prediction for Time-Series Forecasting: A Large-Scale Empirical Study"
source: "arXiv (stat.AP) — Manokhin, Nurmatov, Sreenivas & Liang"
url: "https://arxiv.org/abs/2612.37053"
published: "2026-12"
added: "2026-12-23"
category: forecasting-timeseries
tags: [conformal-prediction, prediction-intervals, benchmark, weighted-interval-score, coverage, probabilistic-forecasting, failure-handling, open-source-software, split-conformal, seasonality]
novelty: 4
sourced_via: "full-text fetch"
---

# Conformal Prediction for Time-Series Forecasting: A Large-Scale Empirical Study

**Source:** [arXiv (stat.AP) — Manokhin, Nurmatov, Sreenivas & Liang](https://arxiv.org/abs/2612.37053) · Published 2026-12 · Added 2026-12-23
**Category:** Forecasting & Time Series · **Tags:** `conformal-prediction`, `prediction-intervals`, `benchmark`, `weighted-interval-score`, `coverage`, `probabilistic-forecasting`, `failure-handling`, `open-source-software`, `split-conformal`, `seasonality`

## TL;DR

Most forecasting libraries now ship conformal prediction intervals, but each method was tested by its own authors on a few datasets. This study runs 33 published methods (66 configurations with baselines) on 50,143 series from 158 public datasets under one protocol. Only 18 configurations clearly beat plain split conformal prediction, an idea from 2002, and 39 were worse. At the 90% level, 65 of 66 covered less than promised (median 84%). How software treats failed intervals can decide the ranking: drop them instead of scoring them, and one method moves from 64th to first. The top method needs no trained model. It was created by the study's first author, which readers should weigh.

## 1. Business context

- **The need.** Inventory, staffing and energy decisions depend on a forecast's range, not only its midpoint. Conformal prediction builds that range from a forecaster's own past errors and is now a standard option in open-source forecasting libraries.
- **The gap.** Practitioners must pick a method, and the literature does not tell them which. The authors read 14 method papers: each used one to four real datasets (median three), and 11 of the 14 reported only 90% intervals.
- **Hidden failures.** Some methods return no interval, or an infinite one, on short series. If software quietly skips those cells, the method looks better than it is on the series where uncertainty is largest.
- **The bet.** One protocol, one shared point forecaster where possible, and every failure counted.

## 2. Technical details

**Data.** 158 public datasets from eleven sources (including the Monash archive, GIFT-Eval and fev-bench), with frequencies from four seconds to yearly.

**Protocol**
- One step ahead from a rolling origin. The last tenth of each series is the test span, within limits.
- Methods that wrap a point forecaster share the same ridge regression, so their differences come from the conformal layer.
- Eleven interval levels, from 10% to 98%. Methods update after every ten test points.

**The metric.** The weighted interval score (WIS) rewards narrow intervals and penalizes misses, across all levels. **rcWIS** divides a method's WIS by that of split conformal prediction on the same forecasts. Below 1 means the extra machinery helps.

**Failures are scored.** A missing, infinite, inverted or declined interval gives the method the worst allowed ratio (100) on that dataset unit. This is strict by design, and the paper reports softer alternatives.

**The reference has a trade-off.** The authors' split conformal version interpolates the quantile so it always returns a finite interval. The price is coverage slightly below nominal, by 4.3 points at 95% with 20 calibration errors and under one point with 100 or more.

**The winning method.** Conformal Seasonal Pools (CSP) mixes past values from the same point in the season with past errors of a seasonal-naive forecast. Nothing is trained. The automatic versions also choose the season from the training history.

**Checks.** An independent scorer recomputed millions of series–method scores, and ports were compared with authors' code where it exists.

## 3. Impact — potential & realized

**Realized: selected results** (rcWIS, lower is better)

| Rank | Method | rcWIS | 90% coverage |
|---|---|---|---|
| 1 | CSP, automatic season (autocorrelation) | 0.757 | 0.878 |
| 3 | AgACI on EnbPI forecaster | 0.793 | 0.871 |
| 5 | EnbPI, ridge | 0.804 | 0.855 |
| 22 | Split conformal (reference) | 1.000 | 0.835 |
| 41 | CSP, declared season | 1.696 | 0.882 |
| 47 | CQR | 2.248 | 0.792 |
| 48 | Split conformal, exact rule | 2.463 | 0.850 |

- **Against the reference:** 18 configurations have a bootstrap interval entirely below 1, 8 straddle it and 39 are worse. The intervals are one per method, without a multiple-comparison adjustment.
- **Coverage improves with history.** On units with a median of 1,000 or more training points, the best methods reach about 90%.
- **Season choice was the largest single gain.** Letting CSP choose its season from the data moved it from 1.70 to 0.76.
- **The centre matters.** CSP's median forecast is itself more accurate than the ridge forecast, by about as much as its full distribution is better.
- **Implementation matters.** Split conformal scored 1.000, 2.463, 2.463 and 5.768 in four implementations given the same forecasts and errors. Nixtla's package declines a level when calibration data are too few, which happened on 31% of series. Where it does answer, its score matches the reference.
- **Failure handling flips the table.** Dropping failures instead of scoring them moves the adaptive method of the R package conformalForecast from 64th to first. The two rankings correlate at only 0.43.

**Robustness.** The same method stays first under eight of the nine alternative aggregation rules; the exception is dropping failures.

**Limits stated.** One step ahead only; one simple point forecaster; delayed updates that may disadvantage online methods; authors' default settings, untuned.

**Potential.** The paper proposes a reporting standard: compare with split conformal on the same forecasts, show coverage beside an interval score, and publish counts of refused, infinite and missing intervals.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — the benchmark this field was missing, with a scoring rule that matters as much as any method

**What is new.** The scale, and the decision to treat a refused interval as a failure. The finding that a ranking correlates only 0.43 with itself once failures are dropped is the one I expect to be cited.

**Weigh the conflict of interest.** The first author wrote the paper that introduced CSP, maintains its package, and is moving the study's methods into his own library. The paper cites that earlier work openly, but the draft I read does not flag it as a competing interest beside the headline. Independent scoring and stable rankings help. An outside replication would help more.

**What the score combines.** CSP does not use the shared ridge forecaster, so its win is partly a better point forecast. To choose a calibration layer for a model you already have, compare methods *within* the same forecaster. There, on the ensemble forecaster, four adaptive or ensemble methods sit within 0.03 of each other.

**The strict rule drives the bottom of the table.** One infinite interval in a unit costs the maximum penalty. An exact-rule method that honestly answers "not enough data" is ranked 48th for it. If your series are long, that penalty is irrelevant to you.

**Practical advice**
1. Count how many of your intervals are missing or infinite before reading a coverage number.
2. Put split conformal and a seasonal-naive pool in every bake-off.
3. On short histories, assume a "90%" interval covers nearer 84%, and check it on your own data.

### Similar / related work

- [**Conformal Prediction for Multi-Step Forecasting: Conditional Coverage and Sharp Score Calibration Rates**](2026-11-10-arxiv-track-conformal-prediction-multi-step-forecasting.md) (in this bank) — covers the multi-step case that this study leaves out
- [**Volatility-Corrected Prediction Intervals: Locally Adaptive Uncertainty Quantification for Probabilistic Time-Series Forecasting**](2026-10-23-arxiv-volatility-corrected-prediction-intervals-tsfm.md) (in this bank) — adapts interval width to local volatility for time-series foundation models
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — asks how small a difference a forecasting benchmark can detect
- [**Adaptive Conformal Inference Under Distribution Shift**](https://arxiv.org/abs/2106.00170) — the 2021 method behind many of the online controllers tested here

### Jargon buster

- **Conformal prediction** — A way to put an interval around any prediction by looking at how large past errors were.
- **Split conformal** — The simplest version: fit on one part of the data, measure errors on another, use their quantile as the margin.
- **Coverage** — The share of actual outcomes that fall inside the interval. A 90% interval should cover 90%.
- **Weighted interval score** — A score that rewards narrow intervals and penalizes misses, averaged over several levels.
- **Exchangeability** — The assumption that the order of the data does not matter, which time series usually break.
- **Seasonal-naive forecast** — Predicting the value from the same point in the last season.
- **Rolling origin** — Testing by moving the forecast start forward through time.
