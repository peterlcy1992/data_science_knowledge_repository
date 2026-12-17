---
id: arxiv-power-sample-size-combining-rct-observational
title: "When Does Observational Data Help? Power and Sample Size Calculation for Combining Randomized Trials and Observational Studies"
source: "arXiv (stat.ME) — Bosen Cui, Yuhong Yang & Fan Yang (Tsinghua YMSC / BIMSA)"
url: "https://arxiv.org/abs/2612.25961"
published: "2026-12"
added: "2026-12-17"
category: experimentation-causal
tags: [power-analysis, sample-size, data-fusion, rct, observational-data, real-world-evidence, bounded-bias, maximin-test, aipw, transportability, covariate-shift, trial-design]
novelty: 3
sourced_via: "full-text fetch"
---

# When Does Observational Data Help? Power and Sample Size Calculation for Combining Randomized Trials and Observational Studies

**Source:** [arXiv (stat.ME) — Cui, Yang & Yang](https://arxiv.org/abs/2612.25961) · Published 2026-12 · Added 2026-12-17
**Category:** Experimentation & Causal Inference · **Tags:** `power-analysis`, `sample-size`, `data-fusion`, `rct`, `observational-data`, `real-world-evidence`, `bounded-bias`, `maximin-test`, `aipw`, `transportability`, `covariate-shift`, `trial-design`

## TL;DR

Many methods combine a randomized trial with observational data *after* both are collected. This paper asks the planning question first: how many observational units do you need to rescue an underpowered trial, and how many randomized units can a given observational sample save? The authors let the observational contrast differ from the trial effect by a bias that lies in a prespecified interval. They derive the test that maximizes worst-case power while controlling type I error over that interval, and invert it into closed-form sample sizes. A key result is that observational data "can therefore reduce randomized recruitment but cannot replace it". In one simulation, a naive test that assumed zero bias had 41.2% type I error at m = 2000; the proposed test stayed near 5%.

## 1. Business context

- **The planning problem.** Trials are costly, recruit slowly and have strict eligibility. The paper's example: the BEST stent-vs-bypass trial planned 1,776 patients but stopped at 880, while a New York State registry for the same condition had 34,819 eligible patients. Regulators (FDA 2018, EMA 2024) encourage using real-world evidence alongside trials.
- **Observational data are not free.** Access, cleaning and outcome ascertainment cost money, so "the required observational sample size is itself a quantity to be planned".
- **Why standard power calculations fail.** Unmeasured confounding and differences in conditional effects across populations create a bias that "persists however large the observational sample becomes". Ignoring it inflates type I error as the observational sample grows. Leaving it fully unrestricted removes any efficiency gain (citing Wu et al. 2025).
- **Two design questions the paper answers:**
  1. Given an attainable but too-small trial, how many observational participants are needed, if any number suffices at all?
  2. Given an existing observational dataset (the example is a Danish registry of 1,752 patients that informed the 203-patient SoSTART pilot trial), how many participants must still be randomized?
- **Gap in prior work.** Existing power methods cover a trial alone, an observational study alone, or external controls (control arm only, under a transportability assumption). Here the observational sample has both arms, and no transportability assumption is placed on its contrast.

## 2. Technical details

**Target and discrepancy.**
- The target is the trial-population ATE, τ_R. The observational contrast is standardized to the trial covariate distribution, giving τ_O.
- The discrepancy is b = τ_O − τ_R. It splits into a confounding part and a cross-population effect-difference part. Neither is separately identifiable, but their sum is.
- The analyst prespecifies an interval b ∈ 𝓑 = [b_lo, b_hi] with width W, before seeing trial data. This restriction enters both type I error calibration and minimum power.

**Estimators.** AIPW for τ_R in the trial. For τ_O, an estimator that averages observational outcome models over trial covariates and adds density-ratio-weighted residual corrections from the observational sample (a structure used in trial transportation, Dahabreh et al. 2020). Nuisances can be parametric or machine-learned with cross-fitting.

**Joint normal limit (Proposition 1).** The two estimators are jointly normal with covariance built from four components:

| Component | Meaning |
|---|---|
| V_R | Trial influence-function variance |
| V_O | Weighted residual variance from the observational sample |
| V_T | Variance of the observational conditional contrast over trial covariates |
| C_T | Covariance of trial and observational conditional contrasts over trial covariates |

Both estimators use trial covariates, so V_T/n and C_T/n do not shrink as the observational sample m grows. Only V_O/m does.

**Optimal test (Theorem 1).**
- Decompose the observational estimate into a part independent of the trial estimate. Its leftover variance is V_⊥ = V_T − C_T²/V_R.
- The worst-case separation the observational part adds at the design effect Δ is q_C = (|1 − κ_C|Δ − W)₊, with κ_C = C_T/V_R.
- The maximin test is the likelihood-ratio test for the "closest" null–alternative pair. Its minimum power is Φ(D − z₁₋α), where D² = nΔ²/V_R + q_C²/(V_O/m + V_⊥/n).
- Under the joint normal model, it "guarantees minimum power no lower than that of the trial-only test". If q_C = 0 (the bias interval is wide enough to mask the signal), it reduces to the trial-only test. A uniformly most powerful test exists only if W = 0 or κ_C = 1.
- The implemented test, with estimated covariances, is pointwise asymptotically valid and consistent (Proposition 2).

**Sample sizes (Theorem 2).** Closed forms for both directions:
- **Fixed trial n:** the required m is 0 if the trial suffices, a finite ceiling formula if q_C² exceeds a threshold, and **∞ if no finite observational supplement can reach the target power**.
- **Fixed observational m:** the required n is finite, never above the trial-only requirement, and tends to a positive floor as m → ∞ when V_⊥ > 0. That floor comes from "uncertainty from standardization over trial covariates".
- **Special case (Remark 1):** even with zero discrepancy and a shared conditional effect, abundant observational data still leave a fraction V_T/V_R of randomized recruitment. Effect heterogeneity limits the savings.

**Design inputs (Table 1).** To use the formulas at the planning stage, the covariance components are calibrated through a Gaussian working approximation for the log density ratio and logit propensity scores. Inputs are meant to be interpretable:

| Input | Interpretation |
|---|---|
| α, 1 − β, Δ | One-sided level, target power, planning effect |
| 𝓑 | Prespecified discrepancy interval |
| π_R, σ² | Trial allocation, residual variance |
| π_O, φ_A | Observational treated share and treatment overlap (Bhattacharyya coefficient) |
| φ_S | Similarity of trial and observational covariate distributions (Bhattacharyya coefficient) |
| π_OR | Expected treated share if the trial population followed the observational treatment mechanism |
| R²_R, R²_O | Interaction partial R² (how much effect modification explains) in each source |
| ρ_OT, ρ_τ | Correlations of the observational contrast with the treatment score, and between the two contrasts |

## 3. Impact — potential & realized

**Simulations (10 Gaussian covariates, Δ = 0.3, W = 0.1, α = 0.05, 80% target, 2,000 reps).** Entries are type I error / power (%) at the worst-case discrepancy.

| Given | Calculated | Proposed (worst case) | RCT-only |
|---|---|---|---|
| n = 100 | m = 1,526 | 5.2 / 78.3 | 6.4 / 44.8 |
| n = 200 | m = 549 | 6.0 / 80.3 | 5.3 / 66.7 |
| m = 250 | n = 247 | 4.7 / 80.1 | 4.7 / 74.2 |
| m = 2,000 | n = 80 | 5.3 / 78.1 | 8.8 / 42.1 |

- **Limits of supplementation.** With n = 200 and W = 0.25, the theoretical power ceiling as m → ∞ is 74.84%. Empirical worst-case power rose from 66.6% (m = 250) to 71.5% (m = 10,000) but never reached 80%, as predicted.
- **Ignoring the bias.** With 𝓑 = [−0.125, 0.125], a naive test assuming b = 0 had type I error of 10.8%, 15.5%, 25.1% and 41.2% at m = 250, 500, 1,000 and 2,000. The proposed test stayed at 5.4–6.5%.
- **Overlap and heterogeneity.** Better source and treatment overlap reduced the observational sample needed. Raising trial heterogeneity R²_R from 0 to 0.10 raised the required m from 746 to 1,051. Raising observational heterogeneity R²_O from 0 to 0.10 raised it from 696 to 1,253.

**Real-data-based simulation (WSC "within-study comparison" data, math training vs vocabulary).** 733 randomized participants form the trial pool. 743 participants whose assignment matched their stated preference form an "observational" pool, mimicking preference-based selection. Pilot ATE 0.700, standardized observational contrast 1.067, observed gap 0.367.
- With 𝓑 = [−0.4, 0.4], no finite observational sample reaches 80%; the test reduces to the trial-only test (n = 213).
- Narrowing 𝓑 sharply cuts the requirement. At n = 175, required m falls from 2,844 (𝓑 = [−0.1, 0.4]) to 437 (𝓑 = [0.2, 0.4]). For fixed m = 1,000, required n falls to 127 under [0.2, 0.4].
- The proposed test kept type I error around 5–7% and worst-case power above 80%. The naive test rose to 68.7–75.6% type I error at m = 2,844.

**Not shown.** The supplement (extensions to external controls, multiple sources, design sensitivity) is omitted from the arXiv version. Outcomes are continuous only; time-to-event and adaptive designs are listed as future work. The interval 𝓑 "must be prespecified from subject-matter knowledge or prior evidence".

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a clean, closed-form planning layer on top of bounded-bias data fusion

**What is new.** The maximin construction itself is classical (Huber–Strassen least-favourable pairs, Armstrong–Kolesár-style Gaussian testing over convex sets). The contribution is applying it to the planning stage of trial + observational fusion, with a two-armed observational sample and no transportability assumption. The two headline facts are useful and easy to communicate: a bias interval wider than |1 − κ_C|Δ makes observational data worthless, and effect heterogeneity puts a floor on randomized recruitment that no amount of observational data can remove.

**Why it matters beyond pharma.** The same structure applies when a product team pairs a small holdout A/B test with a large log-based observational estimate. The framework turns the vague question "can we borrow from logs?" into concrete numbers: how big a bias you must be willing to rule out, and how much randomized traffic you still need.

**Caveats.** Everything hinges on 𝓑, and the paper gives no recipe for choosing it beyond prior knowledge. Results are sensitive to it: in the WSC example the required m moves by a factor of more than 6 across plausible intervals. The calibration needs many design inputs (Bhattacharyya overlaps, π_OR, partial R², correlations) that will usually be guesses. The paper recommends sensitivity analysis over them, which is the right call.

**Who will copy it.** Trial statisticians planning hybrid designs, and experimentation teams that already use bias-bounded borrowing from observational data.

### Similar / related work

- [**Prediction-Powered Data Fusion for Treatment Effect Estimation**](2026-10-09-arxiv-prediction-powered-data-fusion-treatment-effects.md) (in this bank) — estimation-stage fusion that uses observational data only for precision; this paper plans sample sizes instead.
- [**Adaptive Data Fusion with Misaligned Outcomes Using Control Variates**](2026-12-15-arxiv-adaptive-data-fusion-misaligned-outcomes-control-variates.md) (in this bank) — adaptive borrowing that shrinks when sources disagree, rather than a fixed prespecified bias interval.
- [**Combining Past Experimental Data for Efficient Estimation: A Shrinkage Approach**](2026-11-23-arxiv-combining-past-experiments-shrinkage.md) (in this bank) — borrowing from biased past A/B tests, with MSE rather than power as the criterion.
- [**Stratified Randomization Incorporating Historical Control Data**](2026-11-17-arxiv-stratified-randomization-historical-control-data.md) (in this bank) — design-stage use of external (control-only) data.
- [**Combining Confidence Intervals Across Data Sources for Partially Identified Causal Effects**](2026-12-04-arxiv-combining-cis-partially-identified-causal-effects.md) (in this bank) — another way to combine sources whose relation to the target is only partially restricted.
- [**Power and sample size calculations for hybrid controlled trials**](https://arxiv.org/abs/2608.26475) — Zhu, Yang & Wang (2026), the external-control counterpart cited by the paper.
- [**Designing efficient hybrid and single-arm trials: External control borrowing and sample size calculation**](https://arxiv.org/abs/2511.09353) — Gao, Zhang & Yang (2025), external-control design with sample size calculation.

### Jargon buster

- **Trial-standardized observational contrast (τ_O)** — The observational treated-minus-control difference, averaged over the trial's covariate distribution instead of the observational one.
- **Discrepancy interval 𝓑** — A range, fixed before analysis, for how far τ_O may differ from the true trial effect because of confounding or population differences.
- **Maximin test** — The test that makes its worst-case power (over all allowed biases and effects of at least Δ) as large as possible while keeping type I error at α for every allowed bias.
- **Bhattacharyya coefficient** — A 0-to-1 measure of how much two distributions overlap; 1 means identical. Used here for covariate overlap between sources and between treated and untreated groups.
- **Interaction partial R²** — The extra share of outcome variation explained when the treatment effect is allowed to vary with covariates; a planning-friendly way to state effect heterogeneity.
- **AIPW** — Augmented inverse probability weighting: an estimator that combines an outcome model with weighted residuals so it stays consistent if either part is right.
