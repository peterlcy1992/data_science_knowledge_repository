---
id: arxiv-testing-high-dimensional-forecasts-autoregressive-benchmarks
title: "Testing High-Dimensional Forecasts against Autoregressive Benchmarks"
source: "arXiv (econ.EM) — Hasan Fallahgoul"
url: "https://arxiv.org/abs/2612.38230"
published: "2026-12"
added: "2026-12-30"
category: forecasting-timeseries
tags: [forecast-comparison, forecast-encompassing, clark-west-test, volatility-forecasting, har-model, stein-identity, garch, ridge-regression, out-of-sample-testing]
novelty: 3
sourced_via: "full-text fetch"
---

# Testing High-Dimensional Forecasts against Autoregressive Benchmarks

**Source:** [arXiv (econ.EM) — Hasan Fallahgoul](https://arxiv.org/abs/2612.38230) · Published 2026-12 · Added 2026-12-30
**Category:** Forecasting & Time Series · **Tags:** `forecast-comparison`, `forecast-encompassing`, `clark-west-test`, `volatility-forecasting`, `har-model`, `stein-identity`, `garch`, `ridge-regression`, `out-of-sample-testing`

## TL;DR

Does adding many predictors to a simple forecast help? The usual check compares errors on new data, but the bigger model pays for every number it estimates and can lose even when its predictors are useful. Existing fixes for that cost break when the simple model uses the target's own past. This paper derives an exact correction. In 26 years of S&P 500 ETF volatility, every bigger model forecast worse than the benchmark. Even so, the new test finds that option-implied volatility holds information the benchmark misses. It also finds no such evidence for a set of predictors that a standard test favoured.

## 1. Business context

- **The question.** Forecasters often ask whether extra data improves on a simple rule based on recent history. In volatility, that rule is the HAR model: averages over the last day, week and month.
- **Two questions get mixed up.** "Does the bigger model forecast better?" and "do the new predictors contain information?" can have different answers.
- **The gap.** A common correction (Clark and West) and a newer one credit the bigger model for its estimation noise. They can be off when the benchmark is built on past values of the target.

## 2. Technical details

**Why the usual credit fails.** The bigger model's forecast is a weighted sum of past outcomes. If the benchmark uses lagged values, those weights depend on the same random shocks they multiply. The credit is then wrong. In one simulated case with 100 slow-moving predictors, it lost about three quarters of its value.

**The fix.** The author uses a calculus identity (Stein's identity) to compute the exact correction. It allows for heavy-tailed shocks and for volatility that reacts to past shocks.

**What the new test asks.** It checks "forecast encompassing": is the benchmark's error related to what the bigger model adds? A rejection means the new predictors carry unused information. It does not mean the bigger model forecasts better.

**A second statistic.** Correcting the comparison of squared errors in the same way is also possible. It carries extra noise, which can wipe out its ability to detect anything.

**The application.** Daily data from January 1996 to October 2026 (7,711 days), refitted on a rolling 250-day window, giving about 6,600 forecasts. The bigger models add predictors by ridge regression.

## 3. Impact — potential & realized

**Realized in simulation (nominal false-alarm rate 5%)**

- The new test rejected in 2.5% to 7.0% of samples with no signal.
- The older fixed credit rejected in 19% in one design.
- With a real but modest signal in that design, the new test found it in 67% of samples. The squared-error version found it in none.

**Realized on S&P 500 ETF volatility**

| Added predictors | Forecast error vs benchmark | Clark–West test | New test |
|---|---|---|---|
| More of the target's own history | 1% to 16% worse | No signal | No signal |
| Five other measures of the same day's volatility | 1% to 157% worse | Signal (t = 2.6 to 3.2) | No signal (t = 0.1 to 0.9) |
| Option-implied volatility (VIX) | 6% to 26% worse | Signal | Signal (t = 6.0 to 7.0) |

**Limits**

- The test is joint. A rejection could also mean the benchmark itself is slightly wrong.
- The theory needs the ridge penalty fixed in advance. Tuning it inside the window is not covered.
- The power simulations use 30 or 40 repetitions per case.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — separates "useful data" from "better forecast"

**Why it scores a 3.** The correction is a real technical step for a specific and common setting. Most teams will use the idea before they use the formula.

**The idea to keep.** "It did not beat the baseline" is a verdict on the whole package: the data, the model and the training window. A failed bake-off may mean you estimated too much from too little, and the new data could still be worth buying.

**Where I would be careful**

- *A positive test does not pay.* The implied-volatility model still forecast worse. You would need a leaner model to turn the information into accuracy.
- *The application is one asset and one benchmark.*
- *The formula is not a quick add-on.* It needs a volatility model and closed-form derivatives.

**What to do on Monday.** When a richer model loses to a simple one, regress the simple model's errors on what the richer model would add. A clear link says "shrink harder", not "drop the data". Treat it as a hint, because this quick version lacks the paper's correction.

### Similar / related work

- [**Correcting Split-Sample Skill Scores for a Noisy Baseline**](2026-12-08-arxiv-correcting-split-sample-skill-scores-noisy-baseline.md) (in this bank) — another hidden cost in comparing with a baseline
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — which forecast gaps a comparison can resolve

### Jargon buster

- **Autoregressive benchmark** — A simple forecast built from the target's own recent values.
- **Realised variance** — A day's price variability, measured from trades within the day.
- **Forecast encompassing** — One forecast encompasses another if the other adds no useful information to it.
- **Ridge regression** — Regression that shrinks its coefficients to limit overfitting.
- **t-statistic** — An estimate divided by its standard error. Beyond about 2 is usually called significant.
