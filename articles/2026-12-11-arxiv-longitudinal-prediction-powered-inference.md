---
id: arxiv-longitudinal-prediction-powered-inference
title: "Longitudinal Prediction-Powered Inference"
source: "arXiv (stat.ME) — Li, Chen & Wu (University of Michigan Biostatistics)"
url: "https://arxiv.org/abs/2612.15781"
published: "2026-12"
added: "2026-12-11"
category: statistical-modeling
tags: [prediction-powered-inference, longitudinal-data, missing-data, sequential-mar, inverse-probability-weighting, aipw, z-estimation, gee, doubly-robust, ml-predictions]
novelty: 3
sourced_via: "full-text fetch"
---

# Longitudinal Prediction-Powered Inference

**Source:** [arXiv (stat.ME) — Li, Chen & Wu](https://arxiv.org/abs/2612.15781) · Published 2026-12 · Added 2026-12-11
**Category:** Statistical Modeling · **Tags:** `prediction-powered-inference`, `longitudinal-data`, `missing-data`, `sequential-mar`, `inverse-probability-weighting`, `aipw`, `z-estimation`, `gee`, `doubly-robust`, `ml-predictions`

## TL;DR

Kexin Li, Xingran Chen and Zhenke Wu extend prediction-powered inference (PPI) to repeated-measures data where outcomes go missing intermittently and missingness depends on each subject's history. Their VA-PPI estimator keeps subjects as the independent units but weights and augments the estimating equation over *sets of visits*, so incomplete trajectories still contribute, and ML predictions of unknown quality enter only through contrasts that converge to zero. It is asymptotically normal and, with optimal augmentation, never less efficient than the prediction-free base estimator. In an Intern Health Study application, single-visit VA-PPI gave confidence intervals about 33–52% shorter than weighted complete-case analysis and 14–24% shorter than MICE.

## 1. Business context

- **The problem.** Longitudinal outcomes (surveys, lab measures, engagement scores) are often costly or burdensome, so subjects skip visits and return later. Meanwhile ML models trained on *external* data — earlier cohorts, other sites, public foundation models — can predict the outcome at every visit from cheap inputs such as wearable or passive data.
- **The trap.** Treating those predictions as observed outcomes carries their errors into the estimates, and that bias "does not diminish as the sample size of the local data increases". Ignoring them wastes precision.
- **Why existing PPI falls short.** Existing prediction-based methods sit at two poles. Treating *visits* as independent units uses every observed outcome but ignores within-subject dependence and history-dependent missingness. Treating *subjects* as units (pattern-stratified PPI) handles both, but only complete trajectories enter the base estimator, which becomes unstable or undefined when they are few; and the number of augmentation terms grows with the number of missingness patterns (up to 2^T − 1 for T visits).
- **The bet.** Turn the two poles into a spectrum.

## 2. Technical details

**Setup.** The target is whatever parameter the analyst's estimating equation (marginal mean regression, GEE, quantile regression, pseudo-likelihood) would estimate with full data. Identification assumes **sequential missingness at random** (observation at visit t depends only on observed history), positivity and correctly specified observation models.

**Three ingredients (VA-PPI, "visit-set additive PPI").**
1. **Decomposition.** Many estimating functions are sums of terms involving a few visits — single visits for working-independence GEE, pairs of visits for within-subject covariances. The authors call this *visit-set additivity*.
2. **Weighting.** Each term is evaluated on subjects observed at its visits and weighted by the inverse of a **product of per-visit observation probabilities along the realised history**. That product is not the probability of observing the visit set, but weighting by its inverse still recovers full-data expectations, giving the weighted observed visit-set (WOV) base estimator. For single visits and marginal mean models it is the discrete-time counterpart of Lin et al.'s inverse-intensity weighting.
3. **Augmentation.** Each term is recomputed with some observed outcomes masked and replaced by predictions, built the same way as for truly missing outcomes. Weighted versions on subjects with observed and with missing outcomes estimate the same quantity, so their contrast converges to zero "for predictions of any quality". Adding these contrasts with estimated coefficient matrices gives VA-PPI.

**Spectrum.** Single-visit decomposition (when feasible) uses every observed outcome; whole-trajectory decomposition recovers existing subject-level methods (PS-PPI). The number of contrasts depends on visit-set size, not on the total number of visits. Two variants appear: VA-PPI-F (with an extra masking rule that attains full-data efficiency under perfect predictions) and VA-PPI-M.

**Theory.** Asymptotic normality; with optimal augmentation the estimator is never less efficient than the base estimator; an AIPW representation; and a doubly robust extension that partially relaxes the correct observation-model requirement.

**Simulation I** (n = 5,000, T = 5 visits, 1,000 replications). Outcomes follow a linear mixed model; observation is sequentially MAR, giving 54.9% of outcomes observed (76.8% at visit 1 falling to 36.8% at visit 5) and only 5.5% of subjects with complete trajectories. Predictions are the true outcome plus noise (σ_pred from 0 to 5) or plus covariate-dependent bias.
- VA-PPI has negligible bias and nominal 95% coverage at every prediction-noise level.
- VA-PPI-F cuts CI width by up to 36–45% vs the WOV base estimator; VA-PPI-M by up to 25–35%. The gap narrows as predictions get worse.
- A correctly specified multiple-imputation model (not using predictions) can beat VA-PPI when predictions are poor, but MICE with predictive mean matching is biased.

**Simulation II** (n = 50,000, chronic-kidney-disease-like eGFR decline) compares finer and coarser decompositions. Both attained full-data efficiency with perfect predictions; the finest decomposition was more efficient as prediction quality deteriorated.

## 3. Impact — potential & realized

**Realized (application).** Intern Health Study 2024 cohort: PHQ-9 depression scores at baseline and four quarterly visits for 910 first-year US physicians; 2,749 of 4,550 scheduled measurements observed; 290 responded to all five. Gradient-boosting predictions trained on the 2021–2023 cohorts (from mood/sleep summaries recorded independently of survey completion) had R² = 0.43 on observed 2024 outcomes.
- All seven estimators found positive post-internship-start shifts in PHQ-9 for all four sex-by-specialty subgroups; VA-PPI put them at about 2.55–3.30 points. Within each specialty, all methods estimated a larger shift for female than male interns.
- Methods agreed on point estimates and differed in precision. Single-visit VA-PPI CIs were about 33–52% shorter than weighted complete-case, 14–24% shorter than MICE with PMM, 3–7% shorter than single-visit WOV.

**Potential.** The authors note the framework also gives valid analysis for **planned-missingness / two-method measurement designs**, where a costly outcome is measured at randomly selected visits and a cheap proxy at every visit — the selection probability can depend on history and predictions, as in active statistical inference. Open questions they list: data-driven choice of decomposition and masking rules, modelling observation probabilities over long histories, and irregular visit schedules.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A careful, practical bridge between PPI and classical longitudinal missing-data weighting

The ingredients (IPW with sequential MAR, AIPW augmentation, PPI's "centered contrast" view) are known; the contribution is the visit-set decomposition that lets incomplete trajectories contribute without exploding the number of augmentation terms. That is exactly the failure mode practitioners hit with PS-PPI on real panels where hardly anyone completes every wave.

For product and growth data scientists, the analogue is user-level panel metrics (e.g. a weekly satisfaction survey) with an ML "predicted satisfaction" score available every week. VA-PPI gives a principled way to use that score for tighter intervals without trusting it, provided you can model who responds. The catch is that validity leans on correctly specified response models and sequential MAR; the doubly robust extension helps but not fully. The planned-missingness angle — deliberately survey a random subset each wave and let predictions fill in — is the most actionable idea here.

### Similar / related work

- [**Prediction-Powered Inference**](https://arxiv.org/abs/2301.09633) — Angelopoulos et al. (2023), the original PPI framework this extends.
- [**Covariance-Calibrated Prediction-Powered Inference**](2026-10-16-arxiv-covariance-calibrated-prediction-powered-inference.md) (in this bank) — another efficiency refinement of PPI.
- [**Efficient Inference for Distributional Treatment Effects with Partially Observed Outcomes**](2026-12-01-arxiv-distributional-treatment-effects-partially-observed-outcomes.md) (in this bank) — using predictions when outcomes are partly missing, in a causal setting.
- [**Active Statistical Inference**](https://arxiv.org/abs/2403.03208) — Zrnic & Candès; choosing which units to label using model predictions, which the authors connect to planned-missingness designs.

### Jargon buster

- **Prediction-powered inference (PPI)** — Using ML predictions on unlabeled data to sharpen an estimate, while a labeled subset corrects their bias so the result stays valid however good the model is.
- **Sequential missingness at random** — Whether an outcome is observed at a visit may depend on everything observed so far, but not on the unobserved value itself.
- **Z-estimation** — Estimating parameters by solving an estimating equation (set a sum of score-like terms to zero); GEE and regression are examples.
- **Visit-set additivity** — The estimating function is a sum of pieces that each involve only a few visits, so each piece can be weighted on whoever was observed at those visits.
- **AIPW / doubly robust** — Inverse-probability weighting plus an outcome-model correction; consistent if either the response model or the outcome model is right.
