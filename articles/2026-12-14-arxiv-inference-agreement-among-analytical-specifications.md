---
id: arxiv-inference-agreement-among-analytical-specifications
title: "Inference on Agreement Among Analytical Specifications"
source: "arXiv (stat.ME) — Debashis Chatterjee (Visva-Bharati)"
url: "https://arxiv.org/abs/2611.40373"
published: "2026-11"
added: "2026-12-14"
category: statistical-modeling
tags: [multiverse-analysis, specification-curve, robustness, simultaneous-inference, confidence-bands, many-analysts, metric-definitions, nsw-experiment]
novelty: 3
sourced_via: "full-text fetch"
---

# Inference on Agreement Among Analytical Specifications

**Source:** [arXiv (stat.ME) — Chatterjee](https://arxiv.org/abs/2611.40373) · Published 2026-11 · Added 2026-12-14
**Category:** Statistical Modeling · **Tags:** `multiverse-analysis`, `specification-curve`, `robustness`, `simultaneous-inference`, `confidence-bands`, `many-analysts`, `metric-definitions`, `nsw-experiment`

## TL;DR

When several reasonable analyses of the same data give different estimates, how much do the underlying effects actually disagree? Debashis Chatterjee measures agreement as the shortest interval containing a given weight of the population effects and builds simultaneous confidence bounds for its width, exploiting the strong correlation between analyses of the same data. On the National Supported Work experiment with six earnings definitions (capped at $5k…uncapped), the point estimate suggests five of six agree within $1,000, but the simultaneous band certifies at least three, not five.

## 1. Business context

- The question arises in many-analyst studies and whenever a single analyst varies outcome definitions, adjustment sets or modelling choices — e.g. a team debating which revenue-capping or winsorization rule to use for an experiment metric.
- Two features need statistical treatment: analyses of the same observations are highly correlated (so their *differences* can be precise even when each estimate is noisy), and the *structure* of disagreement matters — five effects near zero plus one outlier is not the same as six evenly spread effects with the same range. Multiverse plots and specification curves display the variation; this paper asks for a confidence statement about population-level agreement.

## 2. Technical details

- **Target.** With m pre-specified analyses, targets θ and fixed weights w, R_q(θ) = the smallest diameter of any subset of total weight ≥ q; equivalently A_t(θ) = the largest weight that fits in an interval of width t. The profile over q shows how much disagreement must be tolerated to include more analyses. Example: (0,0,0,0,0,1) and (0,0.2,…,1) share the same range, but at weight 5/6 their interval lengths are 0 and 0.8.
- **Bounds.** From a simultaneous confidence region for all pairwise contrasts, the lower endpoint reduces to shortest paths and a weighted maximum-flow problem; the sharp upper endpoint requires linear programs over possible orderings, and a simpler upper bound can be arbitrarily loose. No reference analysis or unique optimal subset is required. Calibration by paired Gaussian maxT (also paired Bonferroni, bootstrap, Hoeffding for bounded scores).
- **Decisions.** U_q ≤ t certifies a coherent core of weight q exists; L_q > t rules it out; in between is unresolved — jointly valid even when q and t are chosen after looking at the profile.

## 3. Impact — potential & realized

**Simulations (24 scenarios, 1,000 replications each):** maxT profile coverage 0.950–1.000. Under common noise, mean band widths were 0.144 (paired maxT) vs 0.350 (working independence) vs 0.425 (marginal box). The "selected pointwise interval" (pick the empirically tightest block, then report its CI) covered only 0.667 (Gaussian) / 0.657 (bounded scores).

**NSW application (Dehejia–Wahba subsample, 185 treated / 260 control; 1978 earnings capped at 5, 10, 15, 20, 30 thousand or uncapped):** the estimated effect rises with the cap; correlations between specification estimates are 0.695–0.988. For caps 15 vs 20 the paired SE of the difference is 0.099 vs 0.723 if covariance is ignored. At tolerance $1,000 the estimate suggests five of six agree; the band certifies at least three. At full weight the band is [0.047, 2.784] (bootstrap [0.024, 2.813]); paired Bonferroni includes zero, "so evidence against exact agreement is calibration-sensitive". The abstract summarises: the band "supports agreement on at least half of the outcome definitions within 1,000 dollars, although the estimated full range is 1,395 dollars".

**Caveat from the author:** agreement is not correctness — all analyses may share a bias.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A rigorous number for "are our metric variants telling the same story?"

Multiverse analysis is usually descriptive; this gives a calibrated statement and, importantly, shows that paired inference across specifications is far tighter than treating them independently. For experimentation teams the natural use is metric-definition robustness (capping, winsorizing, attribution windows): report how many definitions provably agree within a business-relevant tolerance. The machinery (max-flow, LPs) is heavier than most teams will implement, but there's open code. The warning about "selected pointwise intervals" — reporting the CI of the specification block that looked most coherent — applies directly to how robustness checks are often reported.

### Similar / related work

- [**Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think**](2026-12-14-arxiv-two-routes-validity-nonstandard-standard-errors.md) (in this bank) — another paper about choosing among defensible analysis specifications (here, the standard error).
- [**Multivariate Betting: Leveraging the Covariance for Sequential Mean Testing**](2026-12-11-arxiv-multivariate-betting-sequential-mean-testing.md) (in this bank) — also gains power by using the covariance across related estimates.
- [**Increasing Transparency Through a Multiverse Analysis**](https://doi.org/10.1177/1745691616658637) — Steegen et al. (2016), the multiverse idea.

### Jargon buster

- **Multiverse / specification curve** — Running all reasonable variants of an analysis and showing how the estimate varies.
- **Simultaneous confidence band** — Bounds that hold jointly over many quantities at once, so you can pick which to look at afterwards.
- **maxT calibration** — Uses the distribution of the largest standardized contrast to set a joint critical value.
- **Coherent core** — A subset of analyses whose population effects all lie within the chosen tolerance.
