---
id: arxiv-interrupted-time-series-quantile-regression-guide
title: "Interrupted time series analysis with quantile regression: A practical guide to evaluating intervention effects across the outcome distribution"
source: "UCSF (arXiv stat.ME, Ariel Linden)"
url: "https://arxiv.org/abs/2612.04708"
published: "2026-12"
added: "2026-12-04"
category: experimentation-causal
tags: [interrupted-time-series, quantile-regression, autocorrelation, newey-west, prais-winsten, cochrane-orcutt, quasi-experiment, distributional-effects, stata]
novelty: 3
sourced_via: "full-text fetch"
---

# Interrupted time series analysis with quantile regression: A practical guide to evaluating intervention effects across the outcome distribution

**Source:** [UCSF (arXiv stat.ME, Ariel Linden)](https://arxiv.org/abs/2612.04708) · Published 2026-12 · Added 2026-12-04
**Category:** Experimentation & Causal Inference · **Tags:** `interrupted-time-series`, `quantile-regression`, `autocorrelation`, `newey-west`, `prais-winsten`, `cochrane-orcutt`, `quasi-experiment`, `distributional-effects`, `stata`

## TL;DR

A tutorial on running interrupted time series analysis (ITSA) on the median and other quantiles instead of only the mean, while handling serial dependence. It compares three ways to deal with autocorrelation in quantile ITSA: HAC (Newey–West-style) standard errors, Cochrane–Orcutt-type and Prais–Winsten-type AR-error estimation. In simulations, PW- and CO-type estimation generally gave better coverage and fewer false positives than HAC under positive autocorrelation; HAC's higher detection rate largely reflected its higher false-positive rate. None of the approaches was reliable under strong persistence.

## 1. Business context

- ITSA evaluates an intervention when randomization is not feasible: a pre-period trend, then an immediate level change and a trend change after the intervention. It is common in health services research and is the natural design for "we shipped it to everyone on date X" product changes.
- Standard ITSA models the conditional mean. Interventions can instead change one tail (e.g. reduce high values more than typical ones) or reduce variability without moving the average, and a few extreme observations can dominate a least-squares fit.
- Quantile regression can estimate level and trend changes at chosen quantiles, but serial dependence still has to be handled separately. This paper (by the author of the Stata `itsa` tooling) provides practical guidance and Stata programs `qreg_hac` and `qregark`.

## 2. Technical details

- **Model.** Q_τ(Y_t | x_t) = β0(τ) + β1(τ)T_t + β2(τ)X_t + β3(τ)(T_t − T0)X_t: baseline level, pre-trend, immediate level change, trend change at quantile τ. Post-intervention trend is β1 + β3; the difference from the continued pre-trend h periods after is β2 + hβ3. These are changes in quantiles, not effects for fixed subgroups.
- **Three dependence strategies.**
  - *Quantile regression + HAC inference*: keeps the coefficients, adjusts standard errors via a kernel and bandwidth; no AR order needed, but residual autocorrelation is not removed.
  - *Conditional CO-type*: estimates AR(k) errors jointly with the coefficients; first k observations initialise the process only.
  - *PW-type*: also AR(k), but keeps the initial observations via a transformation; needs stationary errors and uses an approximate covariance.
- **Example 1 (artificial data).** Daily CGM glucose, 180 days before and after a prediabetes lifestyle intervention; true trend change −0.08 mg/dL/day (from +0.05 to −0.03), heavy-tailed noise, AR(2) errors (0.5, −0.4). Diagnostics (PACF, Cumby–Huizinga, portmanteau tests) chose AR(2). PW mean regression vs PW-type median regression with the same AR(2) treatment, so only the outcome summary changes.
- **Example 2.** Same setting, but variability falls after the intervention; models at the 25th, 50th, 75th percentiles.
- **Simulation (ADEMP framework).** Series length 20–100, nine AR(1)–AR(3) specifications, normal and heavy-tailed innovations, three quantiles, null and non-null effects, 1,000 replications per condition; secondary designs with extreme quantiles, skewed innovations and misspecified dependence. HAC used either automatic bandwidth (quadratic-spectral kernel) or a short prespecified bandwidth (Bartlett).

## 3. Impact — potential & realized

**Measured.**
- *Example 1:* all four methods found a negative trend change, with median estimates close to −0.08. PW mean regression estimated a post-intervention decline of 0.014 mg/dL/day (p = 0.35); PW-type median regression estimated 0.036 (p = 0.004), closer to the true 0.03. The author stresses this is one artificial realization, not a ranking of methods.
- *Example 2:* PW-type post-trend −0.078 mg/dL/day at the 75th percentile vs −0.038 at the median; the 25th percentile trend was +0.019 (p = 0.25). The quantile trajectories converge (a narrowing distribution) that a mean or median alone would not show. Remaining autocorrelation was flagged at the 75th percentile (p = 0.044).
- *Simulations:* differences were mainly in reliability of inference, not bias. CO/PW-type gave better Type I error and coverage than HAC under positive dependence; all did better under oscillating dependence; none held nominal rates under strong persistence. After size-adjusting thresholds, HAC's power advantage shrank substantially but persisted in some settings.

**Practical guidance (five steps).** Prespecify quantiles and contrasts; plot and diagnose dependence; fit (PW-type a reasonable start) and check what dependence remains; interpret with trajectories and CIs in original units (significance at one quantile but not another is not a test of difference); run sensitivity analyses and report when conclusions change.

**Stated limits.** Artificial examples; AR analyses used the true AR order (except in the misspecification design); a single-group design cannot rule out concurrent events; quantile-specific effects were not formally contrasted.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — No new estimator, but a careful, reusable recipe for a common gap

Quantile ITSA and AR-error quantile regression both exist; the contribution is putting them side by side with honest simulations and a checklist. The most useful finding for product analysts is the HAC one: Newey–West-style errors look more "powerful" largely because they reject too often, a pattern previously shown for linear and beta ITSA and now for quantiles. For a launch-to-everyone metric with heavy tails (session length, order value, latency), running the median and upper quantiles alongside the mean is cheap and often more informative. The single-series causal caveat is the big one: without a control series, any concurrent change still confounds.

### Similar / related work

- [**Proportion Outcomes in Interrupted Time Series Analysis: Why Both Boundedness and Autocorrelation Matter**](2026-10-26-arxiv-proportion-outcomes-interrupted-time-series.md) (in this bank) — the same author's companion tutorial for bounded outcomes; this paper cites its beta-regression simulation evidence.
- [**Long-Term Quantile Treatment Effects with Combined Experimental and Observational Data**](2026-11-18-arxiv-long-term-quantile-treatment-effects-combined-data.md) (in this bank) — distributional effects in a randomized-plus-observational setting rather than a single series.

### Jargon buster

- **Interrupted time series analysis (ITSA)** — fit a series before and after an intervention to estimate an immediate level shift and a change in trend.
- **Quantile regression** — models a chosen percentile (e.g. the median or 75th percentile) of the outcome instead of its mean.
- **HAC / Newey–West standard errors** — standard errors corrected for heteroskedasticity and autocorrelation without modelling the error process.
- **Prais–Winsten / Cochrane–Orcutt** — regressions that explicitly model autoregressive errors by transforming the data; they differ in how the first observations are handled.
- **AR(k)** — the current error depends on the previous k errors.
- **Type I error / coverage** — how often a method finds an effect that is not there / how often its interval contains the true value.
