---
id: arxiv-propensity-weights-win-ratio-variance
title: "Uncertain about uncertainty? The use of propensity score weights in win ratio estimation"
source: "arXiv (stat.ME)"
url: "https://arxiv.org/abs/2612.11875"
published: "2026-12"
added: "2026-12-10"
category: experimentation-causal
tags: [win-ratio, generalized-pairwise-comparisons, propensity-score-weighting, overlap-weights, covariate-adjustment, bootstrap, variance-estimation, hierarchical-endpoints, survival-analysis, simulation-study]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.ME listing"
---

# Uncertain about uncertainty? The use of propensity score weights in win ratio estimation

**Source:** [arXiv (stat.ME)](https://arxiv.org/abs/2612.11875) · Published 2026-12 · Added 2026-12-10
**Category:** Experimentation & Causal Inference · **Tags:** `win-ratio`, `generalized-pairwise-comparisons`, `propensity-score-weighting`, `overlap-weights`, `covariate-adjustment`, `bootstrap`, `variance-estimation`, `hierarchical-endpoints`, `survival-analysis`, `simulation-study`

## TL;DR

Yixuan Liu and Roland A. Matsouaka (Duke) ask whether the uncertainty from estimating a propensity score has to be carried into the variance of a propensity-score-weighted win ratio. They compare three approaches under ATE, overlap and ATT weights: the analytic formula, a bootstrap that keeps the original propensity scores fixed, and a bootstrap that re-estimates them in every resample. At N = 400, Type I error stayed close to 5% and power differed by about a point or less between the three. Re-estimation usually gave slightly *smaller* standard errors, but those were not consistently better calibrated. The authors conclude that propensity-score re-estimation is "an inferential choice whose practical importance depends on the data structure, rather than … a requirement".

## 1. Business context

- **The setting is clinical trials.** The **win ratio** compares every treated patient with every control patient on a prespecified *hierarchy* of outcomes, such as death first, then hospitalisation, then symptoms. A lower tier is consulted only when the higher tier ties. WR = P(win) / P(loss). Its appeal is that the most important outcome decides the comparison first, instead of a composite "time to first event" that treats every event alike. The paper cites growing clinical use (Redfors et al., 2020).
- **The gap.** The conventional win ratio does not adjust for covariates. Stratification works for only a few baseline factors. Covariate adjustment is the standard way to improve efficiency in randomized trials. Wang et al. (2025) proposed propensity-score-weighted win ratios with a variance formula, but that formula treats the estimated weights as fixed and known.
- **The question.** The propensity score is fitted by logistic regression on the same data used to compute the weighted win statistic. Does ignoring that fitting step mis-state the uncertainty? The authors stress, citing Lok (2024), that the two estimation errors can be correlated. So accounting for propensity-score estimation does not just add a positive variance term. Estimating a nuisance parameter can even *reduce* asymptotic variance.
- **The stakes.** The question is whether analysts who report weighted win ratios with the analytic formula, or with a cheap fixed-weight bootstrap, are under- or over-stating precision. The alternative is a costlier bootstrap that refits the propensity model in every resample.

## 2. Technical details

**Estimator.**
- Generalized pairwise comparisons (GPC) over all n_t × n_c treated–control pairs, walking down H hierarchical endpoints. For a time-to-event tier, a pair is decided only if the earlier event is observed before the other patient is censored. Otherwise the pair is a tie at that tier.
- Weighted win and loss kernels: K_ij = w_i w_j · 1{i beats j}, and L_ij likewise for losses. P̂_W and P̂_L are normalised by N_t N_c, the sums of the weights. WR̂ = P̂_W / P̂_L.
- Weights, with the propensity score e from logistic regression:
  - **ATE:** 1/e_i for treated, 1/(1−e_j) for control.
  - **Overlap (OW):** 1−e_i for treated, e_j for control.
  - **ATT:** 1 for treated, e_j/(1−e_j) for control.
- **Analytic variance** (Wang et al., 2025): a delta-method formula on log WR, Var(P̂_W)/P̂_W² + Var(P̂_L)/P̂_L² − 2Cov/(P̂_W P̂_L). It uses U-statistic-style variance and covariance terms, given in Appendix A. Under H0, P̂_W and P̂_L are replaced by their pooled mean.

**Three inference procedures compared.**
1. **Formula (FSE / "NB").** The analytic SE, with the original-sample propensity scores treated as fixed.
2. **Fixed-PS bootstrap (FB / "BF").** Resample subjects but keep the original weights.
3. **Re-estimated-PS bootstrap (BR).** Refit the propensity model and recompute the weights inside each resample. FB and BR use identical bootstrap indices within each dataset.

The paper also varies the resampling design. **Pooled** resampling draws from the whole sample, so group sizes vary. **Within-treatment-group** resampling resamples each arm separately, so the observed group sizes are preserved.

**Data-generating process** (following Wang et al., 2025).
- Three covariates X1, X2, X3, each N(0, 1).
- logit(e) = log(0.88)·X1 + log(1.11)·X2.
- Outcome linear predictor η = log(1.11)·X2 + log(1.34)·X3. So X1 drives treatment only, X2 drives both treatment and outcome, and X3 drives outcome only.
- Event times are Weibull(k_Z, λ_Z·e^η). Censoring is exponential, calibrated to 0%, 25%, 50% or 75%.
- Scenarios, with (λ, k) for the two arms:
  - **S1, null:** (11, 1; 11, 1).
  - **S2, proportional hazards:** (11, 1; 7, 1).
  - **S3, non-proportional hazards:** (11, 1; 6, 0.5).
- Single time-to-event endpoint in simulation. The propensity model is correctly specified and overlap is good.

**Experiments.**

| Experiment | Resampling | Scenarios | N | Censoring | MC reps / bootstrap reps |
|---|---|---|---|---|---|
| Primary pooled | Full sample | S1–S3 | 400 | 0/25/50/75% | 1,000 / 1,000 |
| Main within-group | Within arms | S2–S3 | 100–1,000 | 0/25/50/75% | 500 / 500 |
| Small-sample | Within arms | S1–S3 | 10, 30, 40, 50 | 0% | 500 / 500 |

Performance measures:
- Median SSMD, the sum of absolute standardized mean differences over X1–X3.
- Median WR.
- Empirical SE (ESE) of log WR, compared with the mean formula SE and the median bootstrap SEs.
- Type I error or power from two-sided normal-approximation p-values. Invalid analyses count as non-rejections.

**Key simulation results (N = 400, pooled).**
- **Balance.** Unadjusted SSMD was about 0.33. After weighting it was 0.000 (OW), about 0.005 (ATE) and about 0.027 (ATT).
- **S1, Type I error at 0% censoring.**
  - Unadjusted: 5.7%.
  - Formula / FB / BR: ATE 3.8 / 3.8 / 5.1, OW 4.2 / 3.9 / 5.0, ATT 4.3 / 4.3 / 4.7.
  - SEs against an ESE of 0.114 (ATE): formula 0.117, FB 0.117, BR 0.113.
  - At 50% censoring all procedures fell between 3.9% and 4.7%.
  - Appendix Table A1, at 25% and 75% censoring, ranges from 3.0% to 6.7%. For example, OW-formula is 6.7% at 25% censoring, and ATE-formula is 6.1% at 75%. The authors report "no systematic Type I error inflation for the bootstrap procedures".
- **S2, power.**
  - About 96% at 0% censoring for all procedures; for example, ATE formula / FB / BR = 96.2 / 96.0 / 96.4.
  - About 77% at 50% censoring.
  - About 91–93% at 25% and about 40–44% at 75% censoring.
  - The authors attribute the power loss to censoring creating more ties.
- **S3.** Weighted WR was about 1.77 at 0%, 2.17 at 25%, 2.92 at 50% and 5.08 at 75% censoring, with power at or near 100% throughout. The authors caution that this rise in WR is specific to the non-proportional-hazards DGP and is not evidence that censoring generally inflates the WR.
- **SE pattern.** Formula and FB SEs were generally similar. BR was "usually slightly smaller", but not consistently closer to the ESE.
- **Within-group resampling.** The large-sample conclusions were the same. Under S1, rejection rates fell below 5% in several settings, for both FB and BR. The paper words this as "somewhat anti-conservative", although rates below nominal would usually be called conservative.
- **Small samples (Table A2, % of datasets with valid inference).**
  - At N = 10, 36.6–97.0% across methods were valid. OW-formula was worst: 59.6% (S1), 38.8% (S2), 36.6% (S3).
  - By N = 30, the weighted FB and BR bootstraps were valid in 100% of datasets. OW-formula was still only 43.6–88.2% valid, and 52.6–98.6% at N = 40–50.
  - Most bootstraps were conservative under S1, and OW-formula showed elevated Type I error.
  - Power stayed modest through N = 50, with no method consistently ahead.
  - Re-estimating the propensity score "did not act as a remedy" and sometimes gave larger SEs.

**Real-data applications.**
- **UDCA (Mayo Clinic double-blind RCT, primary biliary cholangitis).** Data come from the R `survival` package. The paper states 180 patients, "89 of whom received UDCA and 84 received placebo"; these arm counts sum to 173.
  - Propensity model: disease stage, log bilirubin and baseline risk score.
  - Max SSMD fell from 0.209 to 0.006 (ATE), 0.000 (OW) and 0.014 (ATT).
  - Three hierarchies were tested: death only; death then transplant; and a seven-endpoint hierarchy that adds histological progression, varices, ascites, encephalopathy and worsening symptoms.
  - Weighting raised the WR. For death only, the WR went from 1.78 unadjusted to 2.07 with ATE, but the analytic SE was about 0.67 and nothing was significant.
  - Death or transplant gave WR 1.35–1.50, also not significant.
  - The full hierarchy gave WR about 1.96–1.99 with p = 0.010–0.015.
  - Within each hierarchy, FB and BR SEs were close; for example, 0.273 vs 0.268 for ATE on the full hierarchy.
- **ACTG 175 (HIV-1, n = 2,139; `speff2trial` package).** Combination therapy was compared with monotherapy.
  - Hierarchy: event-free time (a >50% CD4 decline, AIDS or death), then the CD4 change at 20 ± 5 weeks, then the CD8 change.
  - Propensity model: nine baseline covariates, with 500 replicates.
  - Weighted WR was 1.382–1.391.
  - The formula SE was 0.0502; FB gave 0.0444 and BR 0.0441 (ATE). The 95% CI for ATE was 1.252–1.525 by formula and 1.268–1.507 by BR.
  - About 39% of decisive pairs were resolved by event-free time and 61% by CD4 change. CD8 contributed negligibly.

## 3. Impact — potential & realized

**Realized (what the source measured).**
- **Simulations.** Across ATE, OW and ATT weights, pooled and within-group resampling, four censoring levels and N from 10 to 1,000, re-estimating the propensity score had a "modest" effect on inference. It changed SEs slightly, usually downward. It did not consistently improve SE calibration, Type I error or power.
- **What mattered more.** Sample size, censoring, the choice of endpoint hierarchy and numerical stability all had larger effects. In UDCA, moving from one endpoint to seven had a far larger effect on precision than how the propensity score was handled. In ACTG 175, the FB and BR SEs were nearly identical.
- **Small samples.** Below about N = 30 the main problem is whether the weighted analysis produces a valid answer at all, especially formula-based overlap weighting, not whether the propensity score is fixed or refitted.

**Practical guidance from the authors.**
- With moderate-to-large samples and a well-behaved propensity model, fixing the propensity scores gave inference "very similar" to re-estimating them, and it avoids the extra computation.
- They explicitly say the results should *not* justify ignoring propensity-score uncertainty everywhere. Limited overlap, model misspecification, flexible ML propensity estimators and very small samples may change the picture.

**Limitations (stated).**
- The simulations had good overlap and a correctly specified logistic propensity model.
- Only logistic regression was used to estimate the propensity score.
- The simulations cannot cover every endpoint hierarchy or censoring mechanism; they used a single time-to-event endpoint.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A careful, mostly null simulation study that tells you which knob does not matter

The contribution is empirical reassurance rather than new methodology. The estimator and the analytic variance are Wang et al.'s. The bootstrap variants are standard. The finding that estimating a nuisance parameter can shrink the variance is Lok's (and, in the RCT setting, Williamson et al.'s). The value is in the breadth of the grid and in naming what *does* move inference: censoring-driven ties, endpoint hierarchy and small-N instability of overlap-weighted formula SEs.

A few rough edges:
- **Single endpoint.** The simulations use only one time-to-event endpoint, so the "hierarchy matters more" claim rests on the two applications.
- **Source quirks.** The UDCA arm counts don't add up to the stated total, and below-nominal rejection is described as "anti-conservative".
- **ACTG 175.** Both bootstraps gave SEs about 12% smaller than the analytic formula (0.044 vs 0.050). The paper does not dwell on this, and it arguably matters more than the FB-vs-BR question.

**Transfer to product experimentation.** Win ratios map naturally onto ranked composite outcomes in product A/B tests. One example is "did the user churn? if tied, did they convert? if tied, sessions". Such a hierarchy encodes a product guardrail ordering without arbitrary metric weights. The practical lessons would carry over:
- Propensity- or overlap-weighting a randomized test is a covariate-adjustment tool, cousin to CUPED.
- A fixed-weight bootstrap is probably fine at typical experiment sizes.
- Effort is better spent on choosing tiers that break ties, which drove power here, than on refitting the propensity model.

At web scale, though, the n_t × n_c pairwise comparison itself becomes the engineering problem. Rank or U-statistic shortcuts would be needed. I'd expect this to be cited by biostatisticians choosing a default, not copied wholesale by experimentation platforms.

### Similar / related work

- [**Design-based causal inference for ROC curves**](2026-11-27-arxiv-design-based-causal-inference-roc-curves.md) (in this bank) — another pairwise, rank-based estimand for randomized experiments, with a covariate adjustment that keeps the estimand. Like the win ratio, it compares treated against control outcomes rather than means.
- [**When Sample-Splitting Choices Matter in TMLE and AIPW: Cross-Fitting, Targeting, and Repetition**](2026-10-15-arxiv-tmle-aipw-sample-splitting-cross-fitting.md) (in this bank) — a known-truth simulation study where *how* the propensity model is fitted (in-sample with flexible learners) does break CI coverage. It is the flip side of this paper's limitation about ML propensity estimators.
- [**Treatment bootstrapping: a new approach to quantify uncertainty of average treatment effect estimates (Li, 2023)**](https://arxiv.org/abs/2310.11683) — cited by the paper as a related resampling strategy that conditions on treatment groups, the idea behind its within-group resampling arm.
- **Williamson, Forbes & White (2014), "Variance reduction in randomised trials by inverse probability weighting using the propensity score"** (Statistics in Medicine) — cited in the paper. It is the classic argument that estimated propensity weights act as covariate adjustment in RCTs and can reduce variance.

### Jargon buster

- **Win ratio / generalized pairwise comparisons** — Pair every treated unit with every control unit. Compare them on the most important outcome first and fall to the next outcome only on a tie. WR = wins ÷ losses, so WR > 1 favours treatment.
- **Overlap weights (OW)** — Weights of 1−e for treated units and e for control units. They emphasise units whose treatment status was most uncertain, never explode, and give exact mean balance with a logistic propensity model (SSMD = 0.000 here).
- **Fixed-PS vs re-estimated-PS bootstrap** — The first resamples units but reuses the original weights. The second refits the propensity model in every resample, so the variability of that fitting step is propagated.
- **Empirical standard error (ESE)** — The actual spread of the estimate across simulated datasets. A standard-error method is "calibrated" if its average SE matches the ESE.
- **Nuisance parameter** — A quantity you must estimate but don't care about in itself, here the propensity-model coefficients. Estimating it rather than plugging in the true value can lower the variance of the target estimate.
