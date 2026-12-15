---
id: arxiv-randomization-inference-general-prediction-models
title: "Randomization inference with general prediction models"
source: "arXiv (stat.ME) — Rui Wang & Kwun Chuen Gary Chan (University of Washington)"
url: "https://arxiv.org/abs/2612.20424"
published: "2026-12"
added: "2026-12-15"
category: experimentation-causal
tags: [fisher-randomization-test, permutation-test, weak-null, aipw, covariate-adjustment, studentization, machine-learning-predictions, llm-predictions, design-based-inference]
novelty: 4
sourced_via: "full-text fetch"
---

# Randomization inference with general prediction models

**Source:** [arXiv (stat.ME) — Wang & Chan](https://arxiv.org/abs/2612.20424) · Published 2026-12 · Added 2026-12-15
**Category:** Experimentation & Causal Inference · **Tags:** `fisher-randomization-test`, `permutation-test`, `weak-null`, `aipw`, `covariate-adjustment`, `studentization`, `machine-learning-predictions`, `llm-predictions`, `design-based-inference`

## TL;DR

You can boost the power of Fisher randomization tests (FRTs) with ML or LLM outcome predictions, held fixed across permutations so the model need not be refitted. The catch is that a studentization that is conservative with a normal reference can give an *invalid* permutation reference under the weak null (zero average effect), "even when predictions accurately capture treatment-effect heterogeneity". The authors propose two fixes that need no refitting of the ML model:
- **Minimum studentization:** take the smaller of two conservative SEs within each permutation.
- **Linear recalibration:** refit arm-specific OLS on the frozen predictions per assignment.

In simulations with external random forests, the standard GB-studentized permutation test rejected 6.6–7.8% at nominal 5%; the fixes brought it to 3.2–4.4%.

## 1. Business context

- **The two nulls.** FRTs give exact inference under the sharp null (no effect for anyone). Experimenters usually care about the weak null (ATE = 0), where FRTs need careful studentization to stay valid.
- **The tension.** Covariate adjustment raises power, and modern adjustment uses flexible or pretrained predictors, including LLMs. Refitting such models thousands of times across permutations is infeasible, so in practice predictions are frozen. Whether that remains valid had not been characterised.

## 2. Technical details

- **Setting.** Completely randomised design, finite population, SUTVA. The test statistic is a studentised AIPW estimator, with predictions m̂₁, m̂₀ either learned from the trial or external.
- **Three variance estimators.** GB, CR and EIF-based. All three give conservative *normal-reference* tests, but only one is guaranteed to give a valid *permutation* reference under the weak null. The frozen-prediction permutation distribution can be narrower than the sampling distribution.
- **Remedy 1 — minimum studentization.** Recompute min(SE_GB, SE_CR) in every permutation.
- **Remedy 2 — linear recalibration.** For every assignment, regress outcomes on an intercept plus the frozen prediction coordinates within each arm, then recompute both the AIPW estimate and its SE.
- **Guarantees.**
  - Both remedies are asymptotically valid under the weak null.
  - Both are finite-sample exact under the sharp null if the frozen predictions or calibration features don't depend on the treatment assignment.
  - Local power functions show when variance reduction and heterogeneity capture translate into power.
  - The authors recommend minimum studentization and calibrated GB in practice.

## 3. Impact — potential & realized

**Simulations.** Predictions come from an external observational dataset with a different covariate distribution; N ∈ {100, 300, 500}; 500 repetitions × 4,000 permutations.
- **Type I error (nominal 5%).**
  - External RF, GB permutation: 6.6%, 7.4%, 7.8%.
  - Minimum studentization: 4.0%, 3.2%, 4.0%.
  - Calibrated GB: 3.8%, 3.2%, 4.4%.
  - CR and EIF were very conservative (0.2–1.0%).
- **Power** (N = 500, τ = 0.1).
  - Unadjusted: 20.2%.
  - With RF predictions: minimum studentization 47.4% and calibrated GB 47.6%, vs CR 27.8%.

**Synthetic trial with LLM predictions.**
- **Setup:** WGAN-generated population based on ACTG175; 50/50 randomisation; 1,000 repetitions. Zero-shot potential-outcome predictions came from an LLM the paper names "GPT-6 Astra".
- **Rejection rates:** unadjusted 74.7%; CR 94.3%, GB 94.4%, minimum 94.3%, calibrated GB 94.7%; Lin-type regression FRT 83.7%.
- **Why the LLM-based tests won:** the frozen LLM predictions cut the oracle sampling variance by 47%. Lin's regression is refitted in each permutation (17 coefficients per arm from 50 units), which inflates its permutation cutoff (2.45 vs 1.98).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a precise warning plus cheap fixes for "ML-adjusted permutation tests"

**The trap.** Experimentation platforms increasingly pair permutation or randomisation tests with ML-based regression adjustment (CUPED-style, or "pretrained model as covariate"). Freezing predictions while permuting labels can quietly inflate false positives. The inflation is modest (about 7–8% at 5%), but systematic.

**The fixes.** Both remedies are cheap: a per-permutation min of two SEs, or a tiny OLS per permutation. They are also practical for small-sample tests (B2B, geo, enterprise customers), where randomisation inference is most attractive.

**Bonus finding.** Refitting a rich linear adjustment inside every permutation costs power in small samples. Frozen predictions with the right studentization beat it.

### Similar / related work

- [**On the Validity of Fisher Randomization Tests under the Weak Null**](2026-11-20-arxiv-fisher-randomization-test-weak-null-binary.md) (in this bank) — the same weak-null validity question for binary outcomes.
- [**Randomization Tests in Switchback Experiments**](2026-10-05-arxiv-randomization-tests-switchback.md) (in this bank) — randomisation inference in marketplace designs.
- [**Prediction-powered inference**](https://arxiv.org/abs/2301.09633) — Angelopoulos et al., using ML predictions to sharpen inference.

### Jargon buster

- **Sharp vs weak null** — "No effect for any unit" vs "zero average effect". Only the sharp null makes all missing potential outcomes known.
- **Studentization** — Dividing the estimate by an estimated standard error so the test statistic's distribution is stable.
- **AIPW** — Augmented inverse-probability weighting: a difference in means corrected by outcome-model predictions.
- **Frozen predictions** — Model predictions computed once and reused for every permuted assignment, with no refitting.
