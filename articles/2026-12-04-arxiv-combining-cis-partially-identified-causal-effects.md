---
id: arxiv-combining-cis-partially-identified-causal-effects
title: "Combining Confidence Intervals Across Data Sources for Partially Identified Causal Effects"
source: "University College London (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.04164"
published: "2026-12"
added: "2026-12-04"
category: experimentation-causal
tags: [partial-identification, sensitivity-analysis, data-fusion, intersection-bounds, marginal-sensitivity-model, confidence-intervals, sample-splitting]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "catalog.json backlog (arXiv listing)"
---

# Combining Confidence Intervals Across Data Sources for Partially Identified Causal Effects

**Source:** [University College London (arXiv stat.ME)](https://arxiv.org/abs/2612.04164) · Published 2026-12 · Added 2026-12-04
**Category:** Experimentation & Causal Inference · **Tags:** `partial-identification`, `sensitivity-analysis`, `data-fusion`, `intersection-bounds`, `marginal-sensitivity-model`, `confidence-intervals`, `sample-splitting`

## TL;DR

When two independent studies each give only an identification **band** for the same causal effect (because each relaxes an untestable assumption via a sensitivity model), the effect lies in their **intersection**. Balaji and Lehmann build confidence intervals for that intersection from each study's own intervals. The simplest — intersect after a Šidák correction — coincides with Chernozhukov–Lee–Rosen (CLR) intersection bounds. **Convex combinations** of the two studies' bounds can give narrower intervals when the bounds are close; valid inference with estimated weights comes from sample splitting or from applying CLR over all convex combinations, and CLR-based intervals were narrower in simulations.

## 1. Business context

- Point identification needs untestable assumptions: no unmeasured confounding (observational data) or exchangeability between study and target population (transporting a trial). Sensitivity models that bound the size of the violation (e.g. Tan's marginal sensitivity model) yield a band rather than a point.
- Data-fusion work mostly targets point-identified effects (an RCT plus a big observational study for efficiency). When each source only gives a band, combining them is less studied. Example settings: a trial that may violate exchangeability plus an observational study that may violate no-unmeasured-confounding, or two observational studies with different confounding levels.
- Practically: an analyst with an experiment of questionable transportability and an observational analysis of questionable confounding can get a tighter, still-valid answer from both.

## 2. Technical details

- **Setup.** Independent studies k = 1, 2 with bands B_k = [L_k, U_k], each correctly specified so the effect lies in both; target band B_0 = [max(L1, L2), min(U1, U2)]. Each study supplies Wald-type limits from asymptotically normal endpoint estimators. Coverage means covering the whole target band.
- **Calibrated intersection.** Intersect the two studies' intervals at level α̃ = 2{1 − (1 − α/2)^{1/2}} (Šidák); for two independent studies this equals CLR without adaptive inequality selection.
- **Convex combinations.** At each end, λL1 + (1−λ)L2 is still a valid lower bound (and likewise for upper). The oracle weight that minimises the confidence limit pools the studies when their bounds are close relative to their precision and picks the tighter bound otherwise — a looser but more precisely estimated bound can give a tighter limit.
- **Valid inference with estimated weights.** (i) Sample splitting: choose weights on 30% of each study, form the interval on 70%; valid without the weight converging. (ii) Convex (CLR): apply CLR with a critical value for the supremum over all convex weights (grid of 1,001 weights). A cross-fitted variant is also tested but is not covered by the theory.
- **Simulations.** Toy: target band [1, 3], n1 = 2,000, n2 = 500, gaps 0–2, SE ratio r = 1–5, 5,000 replications. Causal: two confounded observational studies under the MSM with Dorn et al.'s doubly robust bound estimators, Λ1 ∈ {2,…,5}, Λ2 ∈ [1, 6], binary and continuous outcomes, 1,000 replications.

## 3. Impact — potential & realized

**Measured (simulation).**
- All methods covered by the theory achieve nominal coverage up to Monte Carlo error; convex (cross-fit) under-covers at ties when r is small (and for the continuous outcome at Λ1 ≥ 4).
- CLR-based intervals are close to nominal at ties and conservative as gaps grow; sample-splitting intervals approach nominal at large gaps.
- Convex combinations are narrower near ties, where pooling reduces standard error; at large gaps convex (CLR) is slightly wider than intersection (CLR) because it pays a larger critical value.
- CLR-based intervals were generally narrower than sample-splitting ones; cross-fitting recovers much of the splitting loss but under-covers near ties.

**Potential.** A design- and model-agnostic recipe: any two studies that report asymptotically normal endpoint estimates can be combined. Open directions named by the authors: more than two studies, validity of cross-fitting, and conditional selective inference for data-driven weights.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A tidy, practical bridge between sensitivity analysis and data fusion

The pieces (CLR intersection bounds, Šidák, sample splitting) are standard; the contribution is specialising them to the two-study fusion problem and showing when convex pooling helps. For industry DS, the realistic use is triangulation: an experiment run in one market or segment plus an observational estimate in the target, each with an honest sensitivity band. The method requires both sensitivity models to be correctly specified, which simply moves the assumption into choosing Λ for each source; and with only toy and parametric-nuisance simulations, the gains in messy real data are not yet shown.

### Similar / related work

- [**Measuring Gift Card Program Incrementality via Causal Data Fusion**](2026-10-07-arxiv-airbnb-gift-card-incrementality-data-fusion.md) (in this bank) — applied data fusion at Airbnb, point-identified rather than band-based.
- [**Prediction-Powered Data Fusion for Treatment Effect Estimation**](2026-10-09-arxiv-prediction-powered-data-fusion-treatment-effects.md) (in this bank) — fusing an RCT with observational data for efficiency.
- [**Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction**](2026-11-30-arxiv-partial-identification-imperfect-compliance-cross-world-correlation.md) (in this bank) — another route to informative bounds when point identification fails.

### Jargon buster

- **Partial identification** — the data plus assumptions pin the effect to a range (band), not a single number.
- **Sensitivity model / marginal sensitivity model (MSM)** — caps how strongly unmeasured confounding can distort treatment odds, by a factor Λ.
- **Intersection bounds** — when several bounds hold at once, the sharpest is their minimum (upper) or maximum (lower); estimating that min/max needs care because it is biased.
- **Šidák correction** — adjusts each test's level so that independent tests jointly hold the overall error rate.
- **Data fusion** — combining several datasets (e.g. trial and observational) to learn one causal quantity.
