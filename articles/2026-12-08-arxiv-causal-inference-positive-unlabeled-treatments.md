---
id: arxiv-causal-inference-positive-unlabeled-treatments
title: "Causal inference with positive-unlabeled treatments"
source: "arXiv (stat.ME)"
url: "https://arxiv.org/abs/2612.06966"
published: "2026-12"
added: "2026-12-08"
category: experimentation-causal
tags: [average-treatment-effect, positive-unlabeled-learning, missing-treatment, aipw, doubly-robust, semiparametric-efficiency, scar, sar, misclassification, observational-study]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.ME listing (backlog stub)"
---

# Causal inference with positive-unlabeled treatments

**Source:** [arXiv (stat.ME)](https://arxiv.org/abs/2612.06966) · Published 2026-12 · Added 2026-12-08
**Category:** Experimentation & Causal Inference · **Tags:** `average-treatment-effect`, `positive-unlabeled-learning`, `missing-treatment`, `aipw`, `doubly-robust`, `semiparametric-efficiency`, `scar`, `sar`, `misclassification`, `observational-study`

## TL;DR

Sometimes only some treated units are *recorded* as treated (confirmed users, clickers, self-reported smokers), and everyone else is an unknown mix of untreated and unrecorded-treated units. Treating that unlabeled group as controls biases the ATE. Lee & Choi borrow the positive–unlabeled (PU) learning setup, give identification conditions and propose doubly robust, semiparametrically efficient AIPW-type estimators with valid inference when the PU model and the causal estimate use the same data. Applied to smoking during pregnancy, the estimates stay close to the naive one (≈0.12) except under strong under-reporting assumptions.

## 1. Business context

- **Common in practice.** EHRs, claims, marketing databases and surveys often capture only some treatment instances: unrecorded prescriptions, poor linkage, stigmatised behaviours, exposure to ads. The observed "treated" group is a subset, and *no* unit is definitively a control.
- **Why standard fixes don't fit.** Missing-data methods usually assume missingness in both arms. Here missingness depends on the treatment's own value (missing not at random), and local-effect approaches condition on hard-to-interpret latent subgroups.
- **Prior PU-causal work** (Kato et al. 2025; Tsoumas et al. 2025) needs stronger labelling assumptions, ignores nuisance-estimation variability, or needs a separate dataset to train the PU model.

## 2. Technical details

- **Setup.** S = 1 marks a labelled treated unit (then A = 1); if S = 0, A is unobserved. The observed labelling propensity π_S(X) = π_A(X)·e(X), where e(X) = P(S = 1 | A = 1, X) is the labelling mechanism. Identifying π_A therefore depends entirely on assumptions about e(X).
- **Labelling assumptions.** SCAR: e constant, π_A = π_S / c. SAR: e depends on X, which is not identifying by itself, so SAR algorithms add parametric models (e.g. SAR-EM of Bekker & Davis 2018). Under the PU constraints both are MNAR.
- **Identification.** Consistency, SUTVA, treatment ignorability, strict positivity, plus the PU-structure assumption. The target is the ATE in the one-sample design, and the ATE on the unlabeled population in the two-sample (case-control) design (supplement).
- **Estimator.** An AIPW-type estimator combining the observed-data nuisances π_S(X) and μ_1(X) with a PU-learned π_A(X). It is doubly robust: consistent if π_S or μ_1 is correct, given a consistent π_A. It is efficient and asymptotically normal, including when parametric PU learning and effect estimation share one dataset.
- **Simulation.** True ATE 1.0, sample splitting, 1,000 replications, treatment prevalence about 33% or about 50%, departure from SCAR controlled by γ.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Simulation.** With at most one of π_S or μ_1 misspecified, bias is near zero. With both misspecified, bias is substantial. The naive AIPW (treating S as treatment) is persistently negatively biased with poor coverage.
- **PU-learner choice.** SAR-EM gave moderate bias at 33% prevalence (0.22–0.32), with coverage 97.3–99.5%, and small bias at 50% (coverage 93.8–95.2%). SCAR-based π_A grew badly biased as SCAR failed (1.87 and 2.98 at γ = 0.8).
- **Application** (Future of Families & Child Wellbeing Study, n = 4,726; low birth weight <2,500 g). Naive AIPW 0.120 (0.079, 0.160). SCAR with c = 0.7/0.8/0.9: 0.144 / 0.131 / 0.124. c = 0.6 is unstable: 0.479 (−0.428, 1.387). SAR-EM 0.123 (0.081, 0.165); its π_A correlated 0.967 with π_S, so it barely moved the estimate.

**Potential.** A principled path for "treated if recorded" exposures in product data: ad exposure from incomplete logs, feature use from partial telemetry, offline purchases. It comes with a sensitivity analysis over the labelling rate c. The authors flag an open tension: PU classification likes separable treated and control groups, which undermines positivity.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean estimator for a common data problem; its value is mostly as a sensitivity analysis

Practitioners often treat "no record" as "untreated" without thinking. This paper names the structure and gives a doubly robust estimator with honest inference. The catch is visible in the application. Everything hinges on π_A, which observed data cannot pin down. The data-driven SAR-EM collapsed to roughly π_S, and the SCAR results are driven by an assumed labelling rate c. In practice, the most useful output is the SCAR-c sensitivity sweep: "if 10–40% of treated are unrecorded, the effect is between X and Y". The note that PU learning wants separable groups, and so weakens positivity, is a good warning for anyone tempted to plug a strong classifier in as π_A.

### Similar / related work

- [**Addressing Missing Exposures in Causal Inference: A Practical Guide**](2026-12-02-arxiv-missing-exposures-causal-inference-practical-guide.md) (in this bank) — the general missing-exposure toolkit; the PU structure is the special case where only positives are ever labelled.
- [**Efficient Inference for Distributional Treatment Effects with Partially Observed Outcomes**](2026-12-01-arxiv-distributional-treatment-effects-partially-observed-outcomes.md) (in this bank) — efficiency theory for the mirror-image problem, with missing outcomes instead of missing treatments.
- **Kennedy (2020), efficient nonparametric causal inference with missing exposure information** — an efficient ATE estimator when treatment is missing at random, which needs treatment observed in both arms.

### Jargon buster

- **Positive–unlabeled (PU) data** — Some positives are labelled. Everything else is an unlabeled mix of positives and negatives, with no confirmed negatives.
- **SCAR / SAR** — Selected completely at random: the labelling chance is the same for all treated units. Selected at random: it depends on covariates.
- **AIPW / doubly robust** — Augmented inverse-probability weighting: combines an outcome model and a propensity model, and stays consistent if either one is right.
- **Positivity** — Every unit must have a non-zero chance of each treatment level given its covariates. Overlap is needed to compare groups.
- **MNAR** — Missing not at random: whether a value is missing depends on the value itself.
