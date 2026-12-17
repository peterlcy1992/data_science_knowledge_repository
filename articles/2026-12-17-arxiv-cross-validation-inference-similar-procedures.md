---
id: arxiv-cross-validation-inference-similar-procedures
title: "Cross-validation Inference for Comparing Procedures with Similar Predictive Performance"
source: "arXiv (math.ST) — Xiaoyang Xu, Deqi Zheng & Yuhong Yang (Tsinghua University)"
url: "https://arxiv.org/abs/2612.26897"
published: "2026-12"
added: "2026-12-17"
category: statistical-modeling
tags: [cross-validation, model-comparison, confidence-intervals, risk-difference, lasso, ridge, nested-models, non-gaussian-limits, u-statistics, asymptotics, model-selection]
novelty: 4
sourced_via: "full-text fetch"
---

# Cross-validation Inference for Comparing Procedures with Similar Predictive Performance

**Source:** [arXiv (math.ST) — Xu, Zheng & Yang](https://arxiv.org/abs/2612.26897) · Published 2026-12 · Added 2026-12-17
**Category:** Statistical Modeling · **Tags:** `cross-validation`, `model-comparison`, `confidence-intervals`, `risk-difference`, `lasso`, `ridge`, `nested-models`, `non-gaussian-limits`, `u-statistics`, `asymptotics`, `model-selection`

## TL;DR

When two models make almost the same predictions, their shared noise cancels in the K-fold CV loss difference. The usual Gaussian CV intervals then sit on the wrong scale and can undercover, even when each model is stable on its own. The authors derive the correct error scale and limiting law for such "close competitor" comparisons, covering smooth fits (OLS, ridge) and nonsmooth ones (Lasso). They then build intervals by simulating that law. In simulations, a standard within-fold Wald interval covered 83% at a nested-OLS null (N = 5,000), while the new interval covered 94%. For nearby Lasso penalties, the new intervals were over 200 to over 10⁵ times shorter than the conservative Bonferroni fix.

## 1. Business context

- **The everyday question.** Does adding predictors, applying shrinkage or nudging a penalty actually improve prediction? The paper notes this is the norm in clinical risk models and financial forecasting, where gains over a simple baseline are often small, citing work where ML showed "no significant advantage over logistic regression" and predictors failed to beat the historical mean.
- **What CV gives today.** CV ranks procedures, but practitioners also want a standard error or interval for the difference in prediction risk, to tell "a genuine gain from estimation fluctuation".
- **Where existing theory breaks.** Stability-based CLTs (Bayle et al. 2020; Austern & Zhou 2025; Lei 2025) give Gaussian intervals for loss differences. But when two procedures predict similarly, "their shared noise cancels on common validation data, allowing interactions between training and validation fluctuations to dominate the comparison error". Bayle et al. (2026) showed undercoverage for Lasso with nearby penalties and fell back on combining two single-model intervals, which is valid but "can be far wider than necessary".
- **The open problem the paper targets.** For standard K-fold CV of close competitors, "the error scale and limiting distribution after cancellation, together with direct interval calibration based on them, remain uncharacterized."

## 2. Technical details

**Target.** The random retraining target Δ_N: the average over folds of the true risk difference of the two models *as fitted on each fold's training data*. This follows Bayle et al. (2020), not the training-averaged target of Bates et al. (2024). K is fixed and N grows.

**First-order benchmark (Proposition 1).** CV error = (empirical mean of the reference loss difference) + O_p(1/N). If the reference loss difference has a standard deviation much larger than N^(−1/2), the usual Gaussian limit holds. If shared noise cancels so that it is O(N^(−1/2)), the leading error is at scale 1/N or smaller and the Gaussian benchmark "leaves the leading distribution of the CV error undetermined".

**General limit (Theorem 1).** The centered loss contrast in each fold is approximated by a "local loss profile" v(z)ᵀ b_η(Ξ_j), where Ξ_j is a finite-dimensional "local training coordinate" (for example a normalized training score). The CV error, rescaled by √N / a_N, converges to

𝒯_K = K^(−1/2) Σ_j U_jᵀ b_η(h + γ_K Σ_{ℓ≠j} H_ℓ),

with (U_j, H_j) Gaussian and independent across folds. Because H_ℓ from one fold enters every other fold's training term, the fold terms are dependent. A constant b_η gives a Gaussian limit, an affine one gives linear-plus-quadratic Gaussian forms, and a nonlinear one covers Lasso paths.

**Smooth case (Corollary 1).** N(Δ̂ − Δ) → (linear Gaussian term) + 𝒬_K, a quadratic interaction between validation-fold gradient noise in fold j and parameter noise from fold ℓ ≠ j. When the quadratic part has positive variance, the limit is non-Gaussian.

**Four worked regimes.**

| Comparison | Error scale | Limit |
|---|---|---|
| Nested OLS, added predictors truly null | 1/N | Purely quadratic, non-Gaussian; under homoskedasticity (2σ²/(K−1))·χ²_{p₁(K−1)} − 2σ²·χ²_{p₁} |
| Ridge with nearby penalties (gap Δλ, √N·Δλ → 0) | Δλ/√N | Gaussian on a finer scale set by the penalty gap |
| Full ridge (λ = a/√N) vs reduced OLS | 1/N | Linear + quadratic terms that are uncorrelated but dependent; must be simulated with a shared draw |
| Lasso, nearby penalties (gap δ_N) | δ_N/(m_N√N) | Depends on random active set and signs via the Lasso path derivative; non-Gaussian when some true coefficients are zero |

For Lasso the local problem follows Knight & Fu (2000). Its derivative with respect to the penalty is constant inside each KKT cell and jumps at cell boundaries. A no-mass-on-boundary condition is needed. When the penalties are separated on the √m_N scale, a finite difference of two limiting minimizers replaces the derivative and the boundary condition disappears.

**Intervals (Theorem 2).** Plug in estimates of the covariance Ω, the profile parameters η and drift h. Draw K Gaussian pairs jointly, reusing each H in the other folds' training terms so cross-fold dependence is reproduced. Take empirical quantiles of the simulated 𝒯 and invert. The interval has pointwise asymptotic coverage 1 − α under regularity conditions. Variants used in the experiments:
- **Plug-in quadratic** (nested OLS) and **Plug-in mixed** (ridge vs OLS, same Z₁ draw in both terms).
- **Gap-based Wald** for nearby ridge penalties.
- **Plug-in path** for Lasso: estimate support and signs by thresholding the full-sample OLS fit at √(log N), then simulate the path law.
- Baselines: **Within-fold Wald** (Bayle et al. 2020 variance estimator with normal quantiles), **Path-variance Wald**, and **Bonferroni** (two single-model 97.5% intervals, following Bayle et al. 2026).

## 3. Impact — potential & realized

**Designs.** OLS/ridge: K = 5, Gaussian predictors, N(0,1) errors, 3,000 replications. Nested OLS has 3 active and 2 null predictors. Lasso and soft-thresholded OLS: K = 10, ten predictors, error SD 10, coefficients following Bayle et al. (2026), penalties √m_N and √m_N + 1, with independent and Toeplitz (0.5) designs; 2,000 reps (1,500 at N = 10⁵). True Δ_N computed analytically.

**Coverage of nominal 95% intervals.**

| Setting | N | Proposed | Within-fold Wald |
|---|---|---|---|
| Nested OLS null | 100 | 0.917 (Plug-in quadratic) | 0.832 |
| Nested OLS null | 5,000 | 0.942 | 0.827 |
| Full ridge vs reduced OLS (ρ = 0.6) | 100 | 0.965 (Plug-in mixed) | — |
| Full ridge vs reduced OLS (ρ = 0.6) | 5,000 | 0.949 | 0.914 |
| Ridge, gap N^(−3/4) | 5,000 | 0.946 (Gap-based Wald) | 0.946 |
| Lasso, independent | 100 / 1,000 | 0.871 / 0.950 (Plug-in path) | 0.853 at N = 1,000 |
| Lasso, Toeplitz | 100 / 1,000 / 10⁵ | 0.874 / 0.936 / 0.960 | 0.860 at N = 1,000 |

- **Ridge with nearby penalties** is the benign case: standard Wald works because both standard errors estimate the same finer scale.
- **Small samples remain hard.** At N = 100 the Lasso intervals undercover, and an oracle path interval (true parameters) also covered only 0.862 in the Toeplitz design, so support/sign estimation "alone cannot explain" the deficit.
- **Scale vs shape.** For Lasso, most of the coverage gain comes from using the right standard error: Path-variance Wald and Plug-in path differ by less than two paired Monte Carlo SEs in total coverage. Where shape matters is tail balance. For ridge vs OLS at N = 5,000, a variance-matched Gaussian interval had tail misses of 0.0080 / 0.0367, versus 0.0290 / 0.0217 for the mixed-law quantiles, at similar total coverage.
- **Width vs Bonferroni.** Bonferroni covered in every Lasso replication but was much wider: mean length 139.1 vs 0.3843 (independent) and 138.5 vs 0.5076 (Toeplitz) at N = 100; about 4.01 vs 1.145×10⁻⁵ and 1.512×10⁻⁵ at N = 10⁵. That is over 200× to over 10⁵× shorter.
- **Code** is in the `anc/` folder of the arXiv source.

**Limits stated by the authors.** Coverage is pointwise, not uniform; an unknown local drift may not be consistently estimable, and small nonzero Lasso coefficients can defeat support recovery. Theory assumes fixed p and K and prespecified (not data-tuned) penalties. Experiments are linear models under squared loss, though the general theorems cover smooth losses such as logistic deviance or Brier score.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — gives the correct scale and law for "close competitor" CV comparisons, closing a gap that recent work explicitly left open

**What is new.** Prior work either assumed the Gaussian first-order regime, flagged its failure (Bayle et al. 2026; Lei 2025; Li 2023), or changed the evaluation design to avoid degeneracy. This paper keeps standard K-fold CV and characterizes what happens after cancellation, including cross-fold dependence and the nonsmooth Lasso path. The regime table (quadratic, finer Gaussian, mixed, path-dependent) is the most useful single output.

**Practical takeaways.**
- If you compare nested models or nearby tunings with a normal-theory CV interval, expect undercoverage, sometimes badly (0.83 at N = 5,000 for nested OLS).
- The conservative "two single-model intervals" fix is safe but can be absurdly wide; exploiting the cancellation is where the precision lives.
- Getting the scale right matters more than getting the shape right for total coverage. Shape matters for one-sided claims ("model A is better"), because tail errors can be very unbalanced.

**Adoption barriers.** Each regime needs its own plug-in recipe, and you must know which regime you are in. The authors themselves warn that intervals "should be used cautiously in small samples or when the regime is uncertain". Data-tuned penalties (the common case in practice) are out of scope. A generic, regime-adaptive tool for ML comparisons is still missing, so uptake will start with statisticians comparing linear and penalized models.

### Similar / related work

- [**Correcting Split-Sample Skill Scores for a Noisy Baseline**](2026-12-08-arxiv-correcting-split-sample-skill-scores-noisy-baseline.md) (in this bank) — another case where shared noise between a model and its comparator biases split-sample evaluation.
- [**When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection**](2026-12-01-arxiv-winners-curse-protects-llm-update-audits.md) (in this bank) — paired comparisons of close candidates on a shared evaluation panel.
- [**When Early Offline Evaluation Rejects Better Conversion Models**](2026-12-09-arxiv-early-offline-evaluation-rejects-better-conversion-models.md) (in this bank) — how offline comparison of similar models can mislead.
- [**The relative instability of model comparison with cross-validation**](https://arxiv.org/abs/2508.04409) — Bayle, Janson & Mackey (ICML 2026); showed undercoverage for nearby Lasso penalties and proposed the Bonferroni-style fix this paper improves on.
- [**Cross-validation confidence intervals for test error**](https://arxiv.org/abs/2007.12671) — Bayle et al. (2020); the stability-based Gaussian CV theory used as the first-order benchmark.
- [**A modern theory of cross-validation through the lens of stability**](https://arxiv.org/abs/2505.23592) — Lei (2025); Gaussian CV theory for pairwise comparisons, which warns about vanishing difference variance.
- [**Cross-fitting under nonregularity: normality and inference via locality**](https://arxiv.org/abs/2610.02944) — Fava (2026); adjusts Gaussian intervals for two-fold CV under a locality condition.
- [**Inference under first-order degeneracy**](https://arxiv.org/abs/2602.07377) — Bei & Navjeevan (2026); cited for why uniform validity is hard.

### Jargon buster

- **Close competitors** — Two procedures whose predictions are nearly the same, so their loss difference on each observation is tiny and mostly noise.
- **Random retraining target** — The true risk difference of the two models as actually fitted on each fold's training data, averaged over folds; it changes with the data.
- **First-order degeneracy** — The usual leading (Gaussian) term of the error vanishes, so a smaller, often non-Gaussian, second-order term takes over.
- **Within-fold Wald interval** — The standard CV interval: estimate the variance of per-observation loss differences within each fold and use normal quantiles.
- **KKT cell** — A region of data values in which the Lasso keeps the same active variables and signs; inside it the solution moves linearly.
- **Bonferroni comparison** — Build a 97.5% interval for each model's risk and subtract the endpoints; valid but ignores that the two risks share noise.
