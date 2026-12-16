---
id: arxiv-overlap-calibration-weights-treatment-comparison
title: "Overlap calibration weights for optimal treatment comparison"
source: "arXiv (stat.ME) — Jixian Wang (Bristol Myers Squibb)"
url: "https://arxiv.org/abs/2612.22419"
published: "2026-12"
added: "2026-12-16"
category: experimentation-causal
tags: [calibration-weighting, overlap-weights, entropy-balancing, propensity-score, maic, indirect-comparison, covariate-balance, variance-estimation, observational-studies]
novelty: 2
sourced_via: "full-text fetch"
discovered_via: "daily refresh backlog (catalog.json)"
---

# Overlap calibration weights for optimal treatment comparison

**Source:** [arXiv (stat.ME) — Jixian Wang (Bristol Myers Squibb)](https://arxiv.org/abs/2612.22419) · Published 2026-12 · Added 2026-12-16
**Category:** Experimentation & Causal Inference · **Tags:** `calibration-weighting`, `overlap-weights`, `entropy-balancing`, `propensity-score`, `maic`, `indirect-comparison`, `covariate-balance`, `variance-estimation`, `observational-studies`

## TL;DR

Calibration weighting, such as entropy balancing or matching-adjusted indirect comparison (MAIC), usually reweights one group to match a fixed target. When the groups differ a lot, this produces extreme weights. Wang instead reweights **both** groups to balance each other with minimum weight dispersion, a calibration analogue of Li et al.'s (2018) propensity-score overlap weights. With the entropy distance, the implied estimand weights the population by √(e(1−e)) rather than e(1−e), which the author argues is closer to the ATE. In a small simulation the author calls preliminary, the overlap versions had lower SE than one-sided calibration, and the gap widened under poor overlap: 0.196 vs 0.573 for entropy weights. Li's PS overlap weights stayed competitive throughout.

## 1. Business context

- **Where this is used.** Adjusting for covariate differences when treatment is not randomized:
  - observational studies;
  - single-arm trials compared with external controls;
  - indirect comparisons between separate trials. In health technology assessment, MAIC has become a standard tool for comparative-effectiveness submissions when no head-to-head trial exists.
- **The pain.**
  - **IPW:** subjects with propensities near 0 or 1 get huge weights and dominate the estimate.
  - **PS overlap weights:** bounded by 1, so far more stable, but the estimand becomes the effect in an implicitly defined "overlap" population.
  - **Calibration and balancing weights** (entropy balancing, stable balancing weights): these skip the propensity model and balance covariates directly. Calibrating one arm to a fixed target can still give extreme weights.
- **The bet.** Drop the requirement to represent a pre-specified population. Choose weights for both arms that balance covariates with the least dispersion, accepting a weighted target population that can be described empirically. For example, the author writes that the weighted covariate means "may indicate a population with mean age 71 years and male proportion 62%".
- **DS relevance.**
  - This is the situation of comparing an opted-in cohort with a holdout, or a launch market with a benchmark market, when the covariate distributions barely overlap.
  - The author also notes that the squared-distance version "do[es] not need individual data from the other population", which matters for federated analyses where data cannot be shared.

## 2. Technical details

**Problem.** Minimise Σ D(wᵢ) subject to:
- equal weighted covariate means across the two arms;
- each arm's weights summing to 1.

Fixing one arm's weights, or matching both arms to the pooled mean as in Chan et al. (2016), can only give a higher total distance. That is why the solution is called the "maximum overlap" balancing.

**Entropy distance.**
- **Weights:** wᵢ ∝ exp(βᵀXᵢ) in the treated arm and exp(−βᵀXᵢ) in the control arm, normalised as a softmax within each arm.
- **Fitting:** β solves an unconstrained dual that is the sum of two log-sum-exp terms, one per arm. This generalises the one-sided entropy-balancing dual.
- **Estimator:** Δ̂ = Σ wᵢ(2Zᵢ−1)Yᵢ.

**Estimand (entropy weights).** When the propensity score's log-odds are linear in X, the weights converge so that qᵢ = √((1−eᵢ)/eᵢ). The estimand is then the CATE averaged over the population with weight √(e(1−e)). PS overlap weights use e(1−e), which is more variable. So, per the paper, the target population "is more similar to the original one than that in Li et al. (2018)".

**Squared distance.**
- **Closed form:** wᵢ = 1/n₁ − βᵀ(Xᵢ − X̄₁) for treated units and 1/n₀ + βᵀ(Xᵢ − X̄₀) for controls, with β = (S₁ + S₀)⁻¹(X̄₁ − X̄₀).
- **Negative weights:** the weights can be negative. A box-constrained version (wᵢ ≥ 0 with balance tolerance δ, à la Zubizarreta 2015) is proposed as a quadratic program but not evaluated.
- **Efficiency:** applying Wang & Zubizarreta (2017), if 1/e(X) and 1/(1−e(X)) are well approximated by linear functions of X, these weights become correctly specified IPW. Δ̂ then targets the ordinary ATE and attains the semiparametric efficiency bound.

**Variance estimators.**
- **V̂_gmm:** a model-independent sandwich estimator that stacks the balancing and weighted-mean estimating equations. It works for both distances.
- **V̂_aipw:** a model-based estimator for the squared-distance weights, built from two arm-specific weighted least-squares fits. It reduces exactly to Wang & Zubizarreta's one-sided estimator when one arm is fixed. It is not guaranteed valid when the linear-reciprocal-propensity condition fails.

## 3. Impact — potential & realized

**Simulation** (described by the author as "small, preliminary"; true effect Δ = 1; 1,000 replications; linear outcome with no effect modification). The table shows the empirical SE of each estimator.

| Scenario | Overlap-PS (Li) | Ordinary entropy | Overlap entropy | Ordinary LS | Overlap LS |
|---|---|---|---|---|---|
| Moderate overlap (b = 0.5) | 0.126 | 0.143 | 0.126 | 0.134 | 0.126 |
| Poor overlap (b = 1.2) | 0.178 | 0.573 | 0.196 | 0.207 | 0.165 |
| Unequal arms (100 vs 300) | 0.122 | 0.155 | 0.124 | 0.141 | 0.121 |
| Higher dimension (p = 8) | 0.147 | 0.262 | 0.150 | 0.173 | 0.144 |
| Misspecified PS (nonlinear log-odds) | 0.130 | 0.134 | 0.130 | 0.132 | 0.129 |

- **Bias.** All adjusted estimators were essentially unbiased in every scenario, including under the misspecified propensity model. The naive difference was biased by −0.596 to −1.440, and by +0.365 in the misspecified design.
- **Negative weights.** Under poor overlap, the overlap squared-distance weights produced negative weights for 51 of 300 units on average.
- **Variance estimators.**
  - **V̂_gmm** tracked the empirical SE, with ratios of 0.96–1.10, under moderate overlap, unequal arms and higher dimension. It was mildly conservative under poor overlap (1.16 and 1.24).
  - **V̂_aipw** was badly miscalibrated under poor overlap (ratio 5.36) and drifted to 1.26 at p = 8.
  - **Misspecified PS:** both estimators were mildly anti-conservative (about 94% coverage).

**Right heart catheterization data** (5,735 patients, 2,184 of them treated; outcome 30-day mortality). Covariates were chosen as the K = 5, 8 or 12 most univariately significant for the outcome.
- **Point estimates.**
  - The unadjusted difference was 7.36 pp.
  - Overlap entropy weights gave 5.14 / 5.08 / 4.99 pp and Li's overlap PS weights gave 5.15 / 5.12 / 5.08 pp at K = 5 / 8 / 12.
  - Ordinary IPW was 4.63–4.70 pp, a gap the author attributes to its different target estimand.
- **Standard errors.**
  - The ordinary entropy weights' bootstrap SE was 6–18% larger than the overlap version's: 1.25 vs 1.18 at K = 5, and 1.48 vs 1.26 at K = 12.
  - V̂_gmm and the bootstrap SEs agreed closely (e.g. 1.20 vs 1.18).
  - 0.3–1.6% of patients received negative overlap squared-distance weights.
- **Limitations stated by the author.**
  - The outcome model was always correctly specified, and only one form of PS misspecification was tried.
  - Dimension went no higher than p = 8, and all simulated outcomes were continuous.
  - The box-constrained weights were not evaluated.
  - The real-data example had good overlap.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 2/5 — a clean two-sided entropy-balancing derivation, but the simulations don't show an edge over plain PS overlap weights

**What's useful.**
- The √(e(1−e)) estimand result is a neat characterisation and gives a principled middle ground between ATE weighting and e(1−e) overlap weighting.
- The softmax-per-arm dual makes the weights easy to compute.
- The sandwich variance estimator held up across every scenario tried.

**What limits the contribution.**
- The paper's own evidence shows Li's PS overlap weights matching the new weights everywhere, including under PS misspecification. So the practical case rests on three settings:
  - when you want to stay inside the calibration and MAIC workflow;
  - when you want an estimand closer to the ATE;
  - when data cannot be pooled.
- The simulations are small, the outcome model is always correct and outcomes are always continuous.

**On the federated claim.** By my reading of the closed-form squared-distance weights, the other party still has to share summary statistics: covariate means, within-arm covariance, and covariate–outcome cross-products. Practitioners should check those disclosure requirements, not take "no individual data" as no data at all.

**Practical takeaway for analysts.** When a one-sided reweighting of a treated cohort to a holdout shows a few huge weights, try the two-sided version or PS overlap weights. Report the weighted covariate profile so readers know which population the estimate describes.

### Similar / related work

- [**Estimating optimal cluster-wide treatment rules**](2026-12-16-arxiv-optimal-cluster-wide-treatment-rules.md) (in this bank) — its residual-product learner is tied to the overlap-weighted ATE, the same down-weighting of low-overlap regions in a policy-learning setting.
- [**When Do Balancing Weights Help CATE Estimation?**](2026-12-09-arxiv-when-do-balancing-weights-help-cate.md) (in this bank) — when balancing weights add value beyond outcome adjustment.
- [**Balancing Partition Forest for Causal Weighting**](2026-11-23-arxiv-balancing-partition-forest-causal-weighting.md) (in this bank) — a nonparametric route to stabilised balancing weights.
- [**When Sample-Splitting Choices Matter in TMLE and AIPW: Cross-Fitting, Targeting, and Repetition**](2026-10-15-arxiv-tmle-aipw-sample-splitting-cross-fitting.md) (in this bank) — how weighting-based estimators behave near positivity violations.
- **Li, Morgan & Zaslavsky (2018), "Balancing covariates via propensity score weighting"** (JASA) — the PS overlap weights this paper mirrors.

### Jargon buster

- **Calibration weighting** — Choose weights as close as possible to uniform, subject to the weighted covariate means hitting a target. This comes from survey sampling, and entropy balancing is a version of it.
- **Overlap weights** — Propensity-score weights (1−e for treated units, e for controls) that emphasise units that could plausibly have been in either group. They are bounded by 1 and target the effect in that "overlap" population.
- **MAIC (matching-adjusted indirect comparison)** — Reweighting one trial's patient-level data so that its covariate means match another trial's published aggregates, then comparing outcomes.
- **Sandwich variance estimator** — A standard error built from the estimating equations themselves, so it doesn't depend on a correctly specified model.
- **Semiparametric efficiency bound** — The smallest asymptotic variance any regular estimator of the target can achieve without assuming a parametric model.
