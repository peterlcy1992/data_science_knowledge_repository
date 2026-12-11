---
id: arxiv-functional-difference-in-differences
title: "Functional Difference-in-Differences"
source: "arXiv (econ.EM) — Heinrichs (FH Aachen) & Schumann (Maastricht University)"
url: "https://arxiv.org/abs/2612.15145"
published: "2026-12"
added: "2026-12-11"
category: experimentation-causal
tags: [difference-in-differences, event-study, functional-data, simultaneous-confidence-bands, multiplier-bootstrap, pre-trends, equivalence-testing, twfe, smart-meter, time-of-use-pricing]
novelty: 3
sourced_via: "full-text fetch"
---

# Functional Difference-in-Differences

**Source:** [arXiv (econ.EM) — Heinrichs & Schumann](https://arxiv.org/abs/2612.15145) · Published 2026-12 · Added 2026-12-11
**Category:** Experimentation & Causal Inference · **Tags:** `difference-in-differences`, `event-study`, `functional-data`, `simultaneous-confidence-bands`, `multiplier-bootstrap`, `pre-trends`, `equivalence-testing`, `twfe`, `smart-meter`, `time-of-use-pricing`

## TL;DR

When a DiD outcome is a curve — a 48-slot daily load profile, a wage distribution, hourly pollution — applied work already runs the event-study regression at every grid point and plots pointwise intervals. Florian Heinrichs and Martin Schumann show those point estimates are the right ones but the pointwise intervals are not: in their simulations the pointwise envelope covers the true post-treatment curve in only about 43–49% of replications, while their multiplier-bootstrap **simultaneous bands** hit about 95%. They also extend pre-trend *equivalence* tests to curves. On London smart-meter data around a time-of-use tariff, evening-peak reductions that look significant pointwise become insignificant with honest bands.

## 1. Business context

- **Where curves show up.** Employment effects by wage bin, hour-by-hour electricity savings, pollution over the day — and, by analogy, product metrics by hour-of-day or by quantile. "The economically relevant object is often the shape of the effect along that curve, not a single average."
- **The inference gap.** A collection of pointwise intervals "does not control coverage for the whole path", so claims about *where* along the curve an effect is nonzero aren't justified by a pointwise plot.
- **The pre-trend gap.** Testing that placebo coefficients are exactly zero is fragile: tiny, irrelevant deviations reject with probability → 1 in large samples, while large *localised* deviations can be missed if you look at a scalar summary.

## 2. Technical details

- **Identification.** Simultaneous-adoption design; each unit-period outcome is a random continuous function. Parallel trends imposed pointwise along the curve identifies the **functional ATT** (FATT) after treatment and placebo curves before. The estimator equals the usual sample DiD contrast — equivalently, the TWFE event-study coefficients run at each point x.
- **Inference.** A function-valued central limit theorem for the whole multi-period event-study process (over event times × curve domain), and **multiplier-bootstrap simultaneous confidence bands** and uniform tests that respect dependence along the curve and across periods. The bands cover the full set of treatment and placebo curves, not a single two-period contrast.
- **Functional pre-trend equivalence tests.** Instead of testing "placebo effects = 0", test that they are smaller than a researcher-chosen threshold in the **sup, mean, or RMS norm**, and report the smallest threshold at which equivalence can be established. Sup-norm variants: T1 (intersection-union) and T2 (constrained bootstrap); T3 mean-norm; T4 RMS-norm.
- **Noisy discrete curves.** With curves observed on a grid with measurement error, Nadaraya–Watson smoothing of unit-level curves leaves the asymptotic theory unchanged on the interior of the domain.
- **Staggered adoption.** Theory is for a single adoption date; with a never-treated group the construction applies to cohort-specific (Callaway–Sant'Anna / Sun–Abraham) contrasts, illustrated in the supplement on state wage-quantile curves.

## 3. Impact — potential & realized

**Simulations (exact parallel trends, 2,000 replications).**
- Simultaneous bands: coverage 0.928–0.959 for n = 100–2,000; pointwise: 0.434–0.490. Mean bootstrap critical value ≈ 3.06 vs pointwise 1.96.
- Joint pre-test size close to α. At δ = 0.25, T3 (mean) has high power even at n = 100 (0.989); T4 (RMS) by n = 200 (0.873); T1 (sup, intersection-union) is weak in moderate samples (0 at n ≤ 200, 0.22 at n = 500) but 0.90 at n = 1,000 and 1 at n = 2,000.
- At the equivalence boundary, T1 approaches α from below and T2 from above (0.216 at n = 500 under a spike), so the authors recommend T1 (or its smallest threshold Û∞) as the default sup-norm procedure and T2 as a less conservative complement that can be liberal at localised boundaries.

**Application (Low Carbon London smart meters).** Balanced monthly panel July 2012–December 2013, n = 4,207 households (853 dynamic time-of-use, 3,354 standard flat-rate); outcome = mean kWh in each of 48 half-hour slots per month; reference month December 2012.
- Pre-period: d̂∞ = 0.0332, d̂_mean = 0.0047, d̂_RMS = 0.0106 kWh/half-hour; smallest equivalence thresholds Û∞ = 0.0438, Û_mean = 0.0113, Û_RMS = 0.0134, driven largely by overnight hours.
- Post-period simultaneous critical value 3.634 (vs 1.96). Evening-peak (17:00–22:00) DiD estimates are negative — the direction the tariff targets — and significant pointwise, but "become insignificant once the honest simultaneous bands are used". Simultaneous bands cover zero in 91.8% of post month-by-slot cells (99.2% in the evening window). The largest post estimate (0.0371) is the same order as the pre-period d̂∞, so remaining significant effects "may, to a large extent, be driven by deviations from parallel trends".

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Overdue rigour for a plot everyone already makes

The estimator is unchanged — that's the point — so the contribution is inference: simultaneous bands for the whole event-study surface, and norm-based equivalence pre-tests that separate "tiny but everywhere" from "large but local" violations. The London example is a strong cautionary tale: a plausible, policy-aligned result disappears under honest bands plus a realistic view of pre-trend noise.

For product data scientists, the direct use is any quasi-experiment where the outcome is a profile — hourly demand curves after a pricing change, latency distributions after an infra rollout, engagement by hour after a notification change. If you plot per-hour DiD coefficients with ±1.96 SE bars, you're overclaiming; a sup-t band is cheap to add. Limitations: simultaneous adoption in the main theory and an equivalence threshold that the analyst must justify.

### Similar / related work

- [**Approximately Parallel Trends**](2026-12-10-arxiv-approximately-parallel-trends.md) (in this bank) — another way to treat parallel trends as approximate and size the allowed violation from the pre-period.
- [**Geodesic Synthetic Control: Augmentation and Difference-in-Differences**](2026-12-10-arxiv-geodesic-synthetic-control-augmentation-did.md) (in this bank) — DiD/synthetic control for distribution- and matrix-valued outcomes, the metric-space cousin of this paper.
- [**Parallel Trends as a Spectrum**](2026-10-28-arxiv-parallel-trends-as-a-spectrum-l-moments-did.md) (in this bank) — distributional views of the parallel-trends assumption.
- Roth (2022), *Pretest with Caution: Event-Study Estimates after Testing for Parallel Trends* — the scalar pre-test critique this extends.

### Jargon buster

- **Functional ATT** — The average treatment effect on the treated as a whole curve (e.g. one effect per half-hour of the day).
- **Simultaneous confidence band** — A band that contains the *entire* true curve with 95% probability, wider than pointwise intervals that are 95% only at each point separately.
- **Multiplier bootstrap** — Resampling by multiplying each unit's influence-function contribution by random weights, cheap for estimating the distribution of a maximum over many points.
- **Equivalence test for pre-trends** — Instead of failing to reject "no pre-trend", positively show the pre-trend is smaller than a stated tolerance.
- **TWFE event study** — Regression with unit and time fixed effects plus event-time dummies; its coefficients are the DiD contrasts by period.
