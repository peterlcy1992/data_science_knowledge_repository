---
id: arxiv-adaptive-data-fusion-misaligned-outcomes-control-variates
title: "Adaptive Data Fusion with Misaligned Outcomes Using Control Variates"
source: "arXiv (stat.ME) — Nannan Wang, Kevin Josey et al. (Colorado School of Public Health)"
url: "https://arxiv.org/abs/2612.17615"
published: "2026-12"
added: "2026-12-15"
category: experimentation-causal
tags: [data-fusion, control-variates, secondary-outcomes, transportability, aipw, variance-reduction, randomized-trials, cross-validation]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv new-submissions listing (catalog backlog stub)"
---

# Adaptive Data Fusion with Misaligned Outcomes Using Control Variates

**Source:** [arXiv (stat.ME) — Wang, Josey et al.](https://arxiv.org/abs/2612.17615) · Published 2026-12 · Added 2026-12-15
**Category:** Experimentation & Causal Inference · **Tags:** `data-fusion`, `control-variates`, `secondary-outcomes`, `transportability`, `aipw`, `variance-reduction`, `randomized-trials`, `cross-validation`

## TL;DR

Suppose the primary outcome is measured only in the target study, while an auxiliary study shares covariates and *secondary* outcomes. The authors augment the target-only AIPW estimate with a control variate: the difference between the secondary-outcome effect estimated in the target study and the same effect transported from the auxiliary study. A cross-validated penalty shrinks the borrowing when the two disagree. In two palliative-care RCTs, the method cut estimated variance by 25% when the transported secondary effects agreed, and borrowed almost nothing (1% variance reduction) when they didn't.

## 1. Business context

**The problem: outcome misalignment.** Studies often answer the same question with different primary metrics. In the paper's example, two palliative-care trials measure quality of life with FACT-G and KCCQ respectively, but both record depression (PHQ-8) and anxiety (GAD-7). Standard data fusion needs the primary outcome in every study. Transporting effects needs conditional exchangeability, and violations bias the estimate.

**The product-analytics analogue (our framing, not the paper's).** Two experiments or markets track different north-star metrics but share guardrail or secondary metrics.

## 2. Technical details

- **Estimator.** τ̂ = τ̂_target-only − λ·(ψ̂_Z,target − ψ̂_Z,transported), where τ̂_target-only is the AIPW estimate.
  - The variance-minimising coefficient gives the "fixed" control-variate estimator.
  - The adaptive version penalises the coefficient by the observed secondary-outcome discrepancy, with a rate-scaled penalty chosen by 5-fold cross-validation.
- **Asymptotics.**
  - Consistent and asymptotically normal at each fixed discrepancy.
  - When the discrepancy is zero and the control variate is informative, it achieves the variance reduction.
  - When the discrepancy is nonzero, it reverts to the target-only estimator.
  - A multivariate extension handles several secondary outcomes.
- **Key assumption (Assumption 4).** Conditional exchangeability of the *secondary* potential outcomes across studies given covariates.

## 3. Impact — potential & realized

**Simulations.** n = 100–2,000; violation δ ∈ {0, 0.1, 0.75, 1.25, 2}; partial R² between primary and secondary outcomes about 86% in the baseline; 1,000 replications.
- **No violation:** the adaptive estimator matches the fixed control variate, has lower MSE than target-only, and keeps nominal coverage.
- **Small violation:** slightly more bias, but lower MSE.
- **Moderate violation:** noticeable bias and undercoverage at n ≤ 500, which the authors acknowledge.
- **Large violation:** borrowing shuts off.

**ADAPT / CASA trials.**

| Target ← auxiliary | Target-only | Adaptive | Fixed | Variance reduction (adaptive) |
|---|---|---|---|---|
| ADAPT-HF ← CASA (FACT-G) | 6.59 (0.90–12.28) | 7.60 (2.66–12.54) | 7.63 | 25% (fixed also 25%) |
| CASA ← ADAPT-HF (KCCQ) | 5.86 (−0.05–11.78) | 3.11 (−2.76–8.98) | 2.46 | 1% (fixed 18%) |
| ADAPT-ALL target | — | — | — | 3% (fixed 4%) |
| CASA ← ADAPT-ALL | — | — | — | 19% (both) |

Notes on the rows:
- **ADAPT-ALL as target:** a small gain, because the target sample was more than twice the size of the auxiliary.
- **CASA ← ADAPT-HF:** the authors read the 1% reduction as consistent with "detecting a possible violation".

Code: [github.com/kjosey/adaptive-fusion](https://github.com/kjosey/adaptive-fusion).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a careful, guarded "borrow when consistent" estimator

**Where it fits.** This is CUPED's cousin across studies: shared secondary metrics serve as control variates, with a built-in brake when the cross-study comparison looks inconsistent. Its natural use in tech is pooling evidence across experiments or regions whose primary metrics differ.

**Caveat.** The moderate-violation undercoverage is the real caveat. The safety valve is data-driven and can miss violations that are hard to detect, which the authors themselves flag.

### Similar / related work

- [**Prediction-Powered Data Fusion for Treatment Effect Estimation**](2026-10-09-arxiv-prediction-powered-data-fusion-treatment-effects.md) (in this bank) — fusing auxiliary sources for treatment effects.
- [**Measuring Gift Card Program Incrementality via Causal Data Fusion**](2026-10-07-arxiv-airbnb-gift-card-incrementality-data-fusion.md) (in this bank) — an applied data-fusion case at Airbnb.
- [**How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments**](2026-12-08-pinterest-ml-surrogate-prevalence-ab-experiments.md) (in this bank) — secondary or surrogate signals for precision.

### Jargon buster

- **Control variate** — A quantity whose true value is known, or here should be zero. Subtracting a scaled version of it reduces variance.
- **Transportability** — Carrying an effect estimated in one population over to another, after adjusting for covariates.
- **Outcome misalignment** — Studies share some outcomes but not the primary one.
- **AIPW** — Augmented inverse-probability weighting, a doubly robust effect estimator.
