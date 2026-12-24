---
id: arxiv-cumulative-gap-winners-curse-effective-multiplicity
title: "Adapting to effective multiplicity in the winner's curse problem"
source: "arXiv (stat.ME) — Shi & Barber (University of Chicago)"
url: "https://arxiv.org/abs/2612.38403"
published: "2026-12"
added: "2026-12-24"
category: statistical-modeling
tags: [winners-curse, selective-inference, confidence-intervals, multiple-comparisons, bonferroni, best-arm, gaussian-model, multiplicity]
novelty: 4
sourced_via: "full-text fetch"
---

# Adapting to effective multiplicity in the winner's curse problem

**Source:** [arXiv (stat.ME) — Shi & Barber (University of Chicago)](https://arxiv.org/abs/2612.38403) · Published 2026-12 · Added 2026-12-24
**Category:** Statistical Modeling · **Tags:** `winners-curse`, `selective-inference`, `confidence-intervals`, `multiple-comparisons`, `bonferroni`, `best-arm`, `gaussian-model`, `multiplicity`

## TL;DR

Pick the best of many noisy options and its estimate is probably too high. The safe interval corrects for every option tested, even those that never had a chance of winning. The Cumulative-Gap interval instead estimates how many options could plausibly have won and corrects only for that number. Under a Gaussian model it keeps its coverage guarantee and is never wider than the simultaneous interval. In a climate example with 2,048 locations, it corrected for only 3 (warmest) and 2 (coldest), giving intervals about 48% and 52% shorter. When many options are close to the top, the gain is small.

## 1. Business context

- **The decision.** Teams test many variants, segments or policies, ship the apparent best and report its effect. That number is inflated by the luck that helped it win.
- **The cost of being safe.** A Bonferroni-style correction charges for every option, however hopeless. With thousands of candidates the interval may be too wide to act on.
- **The goal.** Charge for the "effective multiplicity": the smallest fixed group that contains the winner with high probability.

## 2. Technical details

**The method, in three steps**

1. Sort the estimates. Measure the gap between the winner and the 2nd, 3rd, 4th … place.
2. Find the smallest *m* for which the gap from the winner to place *m* + 1 passes a threshold. That *m* estimates the number of real contenders. If no gap passes, use all options.
3. Report the usual symmetric simultaneous interval around the winner, sized for *m* options instead of all *d*.

The thresholds do not depend on the number of options. At 90% confidence the first is about 3.85 and the 20th about 6.76, in standard deviations of a pairwise difference. They grow like √(log *m*), which the authors show is the best possible rate.

**Guarantees (independent Gaussian estimates with known variance)**

- Coverage of at least the stated level, for any true means.
- Never wider than the simultaneous interval, on any data set.
- As the winner becomes more certain to come from *k* options, the width approaches that of a correction for *k*.

**Extension.** Unequal variances and unknown correlations are allowed if bounds on each variance are known.

**Compared with**

| Method | Strong when | Weak when |
|---|---|---|
| Conditional inference | One clear winner | The top two are close: can be extremely wide |
| Hybrid | One clear winner, or weak signals | Several close leaders |
| Locally simultaneous | Signals are very strong | Signals are moderate |
| Zoom test | Often comparable to the new method | Two-level signals of moderate strength |

## 3. Impact — potential & realized

**Realized: simulations.** With up to 5,000 options and 1 to 5 strong ones, the new interval approached the ideal width at much weaker signals than Zoom or locally simultaneous inference. With a single strong option, Hybrid and conditional inference got short sooner.

**Realized: climate data** (90% intervals, 20-year averages, width in kelvin)

| Target | Options | Contenders found | Simultaneous | Cumulative-Gap | Zoom |
|---|---|---|---|---|---|
| Warmest location | 2,048 | 3 | 0.80 | **0.42** | 0.49 |
| Coldest location | 2,048 | 2 | 1.91 | 0.92 | **0.85** |
| Warmest day | 365 | 100 | 0.74 | 0.67 | **0.53** |
| Coldest day | 365 | 85 | 0.71 | 0.63 | **0.54** |

**Also provided.** Under independence, the same interval covers the best true mean, and the *m* top-ranked options form a confidence set for the truly best one.

**Limits stated by the authors.** The theory is Gaussian; approximately normal estimates are left open. The covariance in the climate example was estimated, so that analysis is a plug-in use. The interval is symmetric, although selection pushes estimates upward, so asymmetric versions may be shorter.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — pay for the contenders, not for everyone who entered

**What is new.** Adapting to near-winners is not new: locally simultaneous inference and the Zoom test aim at the same thing. What stands out is simplicity. The output is an ordinary interval with a smaller count plugged in, and "we corrected for 3 contenders out of 2,048" is a sentence a product manager can follow.

**Do not read it as the best method everywhere.** In the paper's own real-data table, Zoom was shorter in three of four cases. The promise is a sensible width with a guarantee that it never loses to the simultaneous interval.

**Caveats**

- *It fixes the interval, not the estimate.* The interval stays centred on the inflated winner. If you need one number for a forecast, shrink it or run a follow-up test.
- *Thresholds are demanding.* The first is about 3.85 standard deviations of a difference. In a typical test with a handful of similar variants, expect the full correction.
- *Variances are treated as known.* That is fine with large samples and risky for small segments.

**Who should care.** Anyone screening many candidates with a few standouts: subgroup scans, creative tests, policy searches. With five variants, a standard correction costs little and is easier to explain.

### Similar / related work

- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — estimates and removes the same bias by bootstrap, at every rank position
- [**When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection**](2026-12-01-arxiv-winners-curse-protects-llm-update-audits.md) (in this bank) — a setting where the winner's optimism makes false upgrades harder

### Jargon buster

- **Winner's curse** — The top result in a noisy comparison tends to be overestimated, because luck helped it win.
- **Simultaneous interval** — An interval wide enough that all options are covered at once.
- **Bonferroni correction** — Dividing the error budget equally among all comparisons.
- **Effective multiplicity** — The smallest fixed group of options that contains the winner with high probability.
- **Selective inference** — Statistical methods that stay valid after the data were used to choose what to report.
- **Coverage** — How often an interval contains the true value over repeated samples.
