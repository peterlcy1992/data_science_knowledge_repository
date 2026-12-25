---
id: arxiv-which-gates-matter-alert-filtering-low-count-metrics
title: "Which gates matter? An empirical study of post-detection alert filtering for low-count business metrics"
source: "arXiv (cs.LG) — Akram & Aasim (Bahria University)"
url: "https://arxiv.org/abs/2612.40700"
published: "2026-12"
added: "2026-12-25"
category: forecasting-timeseries
tags: [anomaly-detection, alerting, metric-monitoring, cusum, poisson, low-count-data, alert-fatigue, m5, evaluation]
novelty: 3
sourced_via: "full-text fetch"
---

# Which gates matter? An empirical study of post-detection alert filtering for low-count business metrics

**Source:** [arXiv (cs.LG) — Akram & Aasim (Bahria University)](https://arxiv.org/abs/2612.40700) · Published 2026-12 · Added 2026-12-25
**Category:** Forecasting & Time Series · **Tags:** `anomaly-detection`, `alerting`, `metric-monitoring`, `cusum`, `poisson`, `low-count-data`, `alert-fatigue`, `m5`, `evaluation`

## TL;DR

Teams quiet noisy metric alerts with simple rules: ignore small series, alert only on drops, wait a few days after an alert. This study tests four such rules fairly, by re-tuning the alert threshold for each setup so that all have the same alert ceiling. Only the waiting period ("cooldown") clearly helped, mainly on high-volume metrics. For metrics averaging a few events a day, the choice of detector mattered far more. A method that accumulates evidence over days caught 42.7% of downward faults in the right direction, against at most 4.6% for five detectors that judge each day alone.

## 1. Business context

- **The problem.** Orders per product, sign-ups per region and sales per store are often small daily counts. Alerts on them are noisy, so teams bolt on filters, usually one per bad week.
- **The hidden cost.** A filter that removes noise can also hide real incidents.
- **The fair question.** Quieter filters let you lower the threshold and still stay within the same number of notifications. So the test is: at an equal alert budget, does the filter catch more?

## 2. Technical details

**Data.** Daily Walmart sales from the public M5 set: 200 low-count item–store series (0.5 to 5 units a day) and 50 high-volume department series. One year sets the threshold. The next year receives planted faults: spikes, drops, outages, double-counting and 28-day shifts.

**Four filters ("gates")**

| Gate | Rule |
|---|---|
| Minimum volume | Stay silent when the expected count is below 1 |
| Drop-only | Ignore upward signals |
| Opposite direction | Ignore a signal that reverses an alert from the last 6 days |
| Cooldown | Stay silent for 3 days after an alert |

**Six detectors.** Five score each day alone (rolling z-score, SARIMA, Poisson band, negative-binomial band, c-chart). The sixth, a Poisson CUSUM, adds up evidence across days.

**Fair comparison.** For all 12 gate setups and each detector, the threshold is reset to allow at most 3 alerts per 100 monitored days.

**Two ways to score.** The main rule credits any alert during a fault or up to two days after. A stricter rule, added later, also requires the right direction.

## 3. Impact — potential & realized

**Realized: which filters help**

- **Cooldown** raised recall by 7.9 to 9.6 points for three detectors on high-volume series. On low-count series its one gain above 5 points fell below that bar under a finer threshold grid, and again under direction-aware scoring.
- **Drop-only** cut recall when both rises and falls matter. When only falls matter, it *raised* direction-aware recall for all six detectors.
- **Minimum volume** cut recall for every detector on low-count series at the main budget. At a tighter budget it helped two of them by about 2 points.

**Realized: catching low-count drops**

| Detector | Right-direction recall, no filters | With drop-only |
|---|---|---|
| Poisson CUSUM | **42.7%** | **56.7%** |
| Poisson band | 4.6% | 20.6% |
| Negative-binomial band | 4.0% | 21.1% |
| SARIMA | 3.2% | 16.5% |
| c-chart | 0.2% | 20.3% |
| Rolling z-score | 0.1% | 15.0% |

- **Why single-day detectors fail.** A count cannot go below zero. When you expect one sale, seeing none is not surprising enough to cross the threshold. For the c-chart, a zero would trigger an alert on only 0.1% of days.
- **CUSUM is not magic.** It caught 72.0% of 28-day declines but only 6.3% of one-day drops and 6.9% of one-day outages.

**Realized: thresholds do not travel.** Thresholds set on M5 for 3 alerts per 100 days produced 2.1 to 30.2 per 100 segment-days on Google Analytics sample data, with no filters.

**Limits stated by the authors.** One retail data set, planted rather than real faults, and fixed settings for each filter. Several checks were added after seeing results. The written plan and the results first appeared in the same public commit, so the plan cannot be independently dated.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — ordinary parts, but the right experiment on rules most teams add by habit

**What is new.** Cooldowns and CUSUM charts are decades old. The useful step is re-tuning the threshold for every setup before comparing. Without that, any filter looks harmful to recall by construction.

**The scoring trap is worth stealing.** Under the main rule, the drop-only filter still "detected" 61.5–76.5% of *upward* shifts, though it had removed every upward alert. Many of those credits came after the shift had ended. If your alert evaluation ignores direction and timing, it may be rewarding coincidences.

**Caveats**

- *The fault mix decides the averages.* CUSUM's lead leans on 28-day declines. If your main worry is a one-day tracking outage, it will not save you.
- *CUSUM was designed for a doubling or halving*, and the planted low-count drops cut the expected count to a quarter. Subtler declines would be harder.
- *Alerts were pooled across series*, so a few noisy series may use up much of the budget.

**What to do on Monday.** Split your monitors by average daily count. For those under about five a day, stop alerting on single days: run a downward CUSUM, and catch outages with a separate rule, such as no events for *k* days when *k* zeros in a row would be rare. For busy metrics, try a three-day cooldown and spend the saved alerts on a lower threshold.

### Similar / related work

- [**Why ARL control (alone) can be meaningless in sequential change detection, and a fix**](2026-12-16-arxiv-arl-control-meaningless-sequential-change-detection.md) (in this bank) — why an average false-alarm rate can hide a bad detector
- [**How BMW Group Detects Cost Anomalies Across 14,000 Cloud Accounts**](2026-09-22-aws-bmw-prophet-cost-anomaly-detection.md) (in this bank) — a production pipeline built on forecasts plus layered thresholds
- [**The Quest to Understand Metric Movements**](2026-08-31-pinterest-metric-movements-root-cause-analysis.md) (in this bank) — what to do after an alert fires

### Jargon buster

- **Recall** — The share of real faults that trigger an alert.
- **CUSUM** — A running total of evidence that a level has shifted; it alerts when the total gets large, then resets.
- **Poisson band** — An alert rule based on how unlikely a count is if events arrive at the expected rate.
- **c-chart** — A classic control chart for counts: the gap from expected, divided by the square root of expected.
- **Cooldown** — A quiet period after an alert.
- **Percentage point (pp)** — The plain difference between two percentages: 40% to 45% is 5 points.
