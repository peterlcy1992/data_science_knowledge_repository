---
id: arxiv-benjamini-hochberg-correlated-noise
title: "Why the Benjamini–Hochberg procedure tolerates correlated noise, and when it does not"
source: "Sun (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.35461"
published: "2026-11"
added: "2026-11-30"
category: statistical-modeling
tags: [false-discovery-rate, benjamini-hochberg, multiple-testing, correlated-tests, factor-models, hermite-polynomials, empirical-bayes, genomics]
novelty: 4
sourced_via: "full-text fetch"
---

# Why the Benjamini–Hochberg procedure tolerates correlated noise, and when it does not

**Source:** [Sun (arXiv stat.ME)](https://arxiv.org/abs/2611.35461) · Published 2026-11 · Added 2026-11-30
**Category:** Statistical Modeling · **Tags:** `false-discovery-rate`, `benjamini-hochberg`, `multiple-testing`, `correlated-tests`, `factor-models`, `hermite-polynomials`, `empirical-bayes`, `genomics`

## TL;DR

Under arbitrary gene–gene correlation with two-sided tests, Benjamini–Hochberg's *average* false discovery proportion (FDP) usually sits at or below the nominal level, while the FDP on any single data set can be far off. Lei Sun explains both. An exact identity gives FDP = απ₀ × (realized null-tail inflation at the data-chosen threshold), so dependence can move the FDR only through how the threshold couples with the realized noise distribution. For weak correlation in the dense regime, the mean FDP moves at order ρ̄₂ (mean squared correlation), but the FDP itself fluctuates at order ρ̄₂^{1/2}. The paper also traces Dobriban's recent counterexample to rare factor values that push nulls outward while pulling signals in. Plugging cashr's fitted noise distribution into the identity estimates the realized FDP, with correlation 0.96 to the truth on 1,000 realistic data sets.

## 1. Business context

BH is the default FDR control for large-scale testing: genomics, but also metric scans and many-variant experiments. Its guarantee (FDR ≤ π₀α) is proved under independence or positive regression dependence (PRDS). Under arbitrary dependence, the general guarantee falls to απ₀Σk⁻¹, and that bound is sharp.

For two-sided Gaussian tests with arbitrary correlation, whether FDR ≤ α holds was open for decades, supported by simulation and partial results. The question has recently been settled in the negative:
- **Dobriban** built a one-factor design with FDR > 0.0104 at α = 0.01 for all large p.
- **Lei** showed that, as α → 0, the worst case is at least of order α√log(1/α), so no bound of the form Cα holds.

These results bound the worst case. This paper asks a different question: for the correlation found in real data, why is BH's average FDP so stable when its per-data-set FDP is not? For practitioners the per-data-set FDP is what matters. One experiment's discovery list can be badly contaminated even when the procedure is "calibrated on average."

## 2. Technical details

- **Exact identity (Lemma 1).** BH rejects exactly {p_j ≤ τ} with τ = αR/p. For any joint distribution, FDP = απ₀ Ĝ₀(τ)/τ, where Ĝ₀ is the empirical CDF of the null p-values. Each null p-value is uniform, so EĜ₀(t) = t at every *fixed* t. Therefore FDR − απ₀ comes entirely from the dependence between τ and the curve L̂(t) = Ĝ₀(t)/t. Under independence, L̂ is a backward martingale and E L̂(τ) = 1.
- **Covariance formula (Theorem 1).** Condition on a factor F that makes the p-values independent. Such an F always exists for Gaussian noise with Σ ≻ 0. The FDR excess then becomes a sum of covariances between the conditional null-tail inflation at αk/p and the probability of k rejections. The FDR is inflated exactly when factor values that fatten the null tail also make that rejection count likely.
- **Realized null distribution in Hermite form (Proposition 1).**
  - Ĝ₀(t) = t + Σ_{even l≥2} (W_l / l!) ψ_l(c_t, 0), where W_l is the average of the Hermite polynomial He_l over the null noise.
  - Two-sided p-values see only the *even* modes. A common shift of the null z-scores does not change Ĝ₀ to first order.
  - The leading mode is Efron's dispersion variate W₂, with Var W₂ ≈ 2ρ̄₂. Higher modes are damped by 1/l!.
  - The profile ℓ₂(t) = c_t λ(c_t) is decreasing and convex, growing only like 2log(1/t) as t → 0.
- **Large-p limit (Theorem 2).** In a K-factor model, conditional on F = f, the empirical CDFs converge uniformly, τ → τ(f), and FDP → απ₀G₀(τ(f), f)/τ(f). The limit stays random through the factor. Remark 1: τ(f) can be astronomically small (τ(3) ≈ 10⁻¹⁷ in the Dobriban example), so a version truncated at t ≥ α/p is also used. Neither version covers the sparse regime R = o(p).
- **Small-correlation expansion (Theorem 3).** The scope is stated explicitly: weak correlation, dense regime (BH rejects a positive fraction), loading scale s → 0. The results are "not statements of FDR control for arbitrary correlation."
  - **Mean:** FDR∞/(απ₀) = 1 + (s⁴/2){co-movement + shift} + O(s⁶).
  - **Spread:** sd(FDP∞) = απ₀ ℓ₂(τ*) √(ρ̄₂/2).
  - **Why the mean barely moves:** the first-order effect on the mean cancels exactly.
  - **Co-movement term:** negative when the rejections are dominated by nulls. A factor value that fattens the null tail also raises rejections and pushes the threshold outward, so false and total discoveries rise together.
  - **Shift term:** non-negative, and positive only when dependence moves the non-null statistics coherently (a ≠ 0). Convexity of ℓ₂ then makes inward threshold moves cost more than outward moves save.
  - **Magnitudes:** at RMS correlation 0.1, the FDP standard deviation is about 40–70% of απ₀, against a mean shift of 0.7–2%.
- **Sign theorem (Corollary 1).** In exchangeable designs (non-null loadings distributed like null loadings and independent of effect size), the correction is negative whenever Ψ₂(τ*) > 0. This held in every exchangeable design tried except one where strong signals dominate the rejections (design C). There the FDR exceeds π₀α by 0.20ρ̄₂ in relative terms, yet stays about ten times below α. The author's conclusion: "In exchangeable designs, then, correlation cannot make BH anti-conservative relative to α at the leading order."
- **One-sided tests (Remark 2).** The shift mode enters the null curve, the correction becomes order s², and with nonnegative loadings it is nonpositive by PRDS. This case is not pursued.

## 3. Impact — potential & realized

**Measured — checks of the expansion.**
- **Table 1** (five one-factor designs, α = 0.1 except design E): the exact limit and the fourth-order term agree to within 3% at the smallest s. In design D (all signals aligned), the shift term reverses the sign of design A's correction at small s, but higher-order terms take over by s = 0.3; the exact limit is negative from s = 0.4. Dobriban's design E: at s = 1 the exact relative excess is +0.21, eight times the fourth-order term, so the effect is not small-correlation.
- **Table 2** (p = 10,000, π₀ = 0.9, θ = ±3, five-factor model, 4,000 replicates per setting): predicted vs simulated mean FDP/(απ₀) and SD/(απ₀).

| ρ̄₂ (RMS corr.) | Mean, predicted | Mean, simulated | SD, predicted | SD, simulated |
|---|---|---|---|---|
| 0.005 (0.07) | 0.996 | 0.993 ± 0.007 | 0.43 | 0.42 |
| 0.010 (0.10) | 0.993 | 0.998 ± 0.009 | 0.59 | 0.58 |
| 0.020 (0.14) | 0.986 | 0.993 ± 0.013 | 0.83 | 0.81 |

**Measured — anatomy of Dobriban's counterexample (Section 6).**
- Setup: one factor, α = 0.01. Null loading 0.3; signal blocks with means 2.4 and 4.4 and loadings −0.3 and −0.72.
- The computed limit is FDR∞ = 0.01162, consistent with Dobriban's certified bound of 0.0104. Monte Carlo at p = 20,000 gives 0.01019 (SE 0.00006), close to Dobriban's reported 0.01036.
- The 93.6% of factor values below 1.5 contribute 0.0078, against a nominal 0.0090, so BH is conservative there.
- All of the excess comes from the 6.4% of values ≥ 1.5. There the nulls shift outward while both signal blocks are pulled toward zero. The threshold collapses and almost every rejection is a null (conditional FDR > 0.9 for z ≥ 3.5 in the limit).

**Measured — estimating a data set's realized FDP with cashr (Section 7).**
- Plug-in estimator: FDP̂ = α π̂₀ T(τ; ω̂)/τ, using cashr's Gaussian-derivative noise fit.
- Data: 1,000 realistic data sets whose noise comes from random 5-vs-5 GTEx liver comparisons over 10,000 genes, so they carry real gene–gene correlation. π₀ = 0.9, signals N(0, 2²) assigned to random genes. ρ̄₂ ≈ 0.077 (RMS correlation 0.28).
- BH at α = 0.1 had mean FDP 0.080 (below απ₀ = 0.09) and SD 0.128. The theory predicted a −15% shift and an SD of 2.1απ₀; observed were −11% and 1.4απ₀.
- **Estimator accuracy:** nominal απ̂₀ has RMSE 0.128. The cashr plug-in has correlation **0.962** with the true FDP and RMSE **0.052**, cutting the error by more than half. A "known noise" oracle has correlation 0.999. The estimate errs high (top quintile: estimated 0.335 vs actual 0.271), consistent with cashr's conservative default.
- **Leukemia data** (7,128 genes): BH makes 1,579 discoveries at α = 0.1. cashr estimates π̂₀ = 0.81 and a 6.6× inflated null tail, giving FDP̂ = 0.54. cashr itself makes 387 discoveries.

**Stated limitations.**
- The results explain typical behaviour but "do not establish FDR control."
- The sparse regime and extreme factor values need extreme-value arguments.
- Open questions: whether FDR ≤ α holds for exchangeable designs at every correlation strength; a bias-corrected plug-in; intervals for the realized FDP.
- Whether signal–factor alignment (effect signs aligned with co-expression modules) occurs in real data is "an empirical question." Most simulations that place signals on random genes are exchangeable by construction.

**Potential.** The paper gives a per-data-set diagnostic, "how contaminated is *this* BH list?", for correlated tests, rather than only a long-run average guarantee.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A clean mechanistic answer to a decades-old puzzle, plus a usable per-data-set FDP estimate

The ingredients have a history: Efron's dispersion variate, Schwartzman–Lin's Hermite variance calculations, factor-conditioning à la Fan et al., and Ferreira–Zwinderman's leave-one-out identity. The new part is how they are put together:
- The exact identity FDP = απ₀ L̂(τ) isolates the threshold–noise coupling as the *only* channel for dependence.
- The co-movement/shift decomposition explains both the empirical robustness and Dobriban's counterexample in one picture.

The "mean moves at ρ̄₂, FDP moves at ρ̄₂^{1/2}" message is the kind of result people quote. Its practical corollary is uncomfortable: "BH controls FDR here" says little about the list you got today.

For DS practice outside genomics, this is my extrapolation. Metric scans and segment sweeps in experimentation produce strongly correlated test statistics: shared users, overlapping metrics, common shocks. The theory suggests BH is likely fine *on average* in such settings. But a single readout's discovery list can have a false-discovery share several times nominal, and the risk is worse if a shared shock moves real effects and nulls in opposite directions, the "shift" mechanism. The cashr plug-in is a cheap diagnostic to report next to a BH list. Caveats:
- It is fitted to z-score ensembles from thousands of tests and validated only on gene-expression noise.
- It errs high.
- It needs many tests, so it does not suit a 20-metric scorecard.

### Similar / related work

- [**Multiple comparisons: More comparisons, more problems**](2026-10-01-statsig-multiple-comparisons-more-problems.md) (in this bank) — a practitioner guide to Bonferroni vs BH in experimentation; this paper explains what BH's guarantee does and does not mean once the tests are correlated.
- [**Conformal Policy Selection: When to Deploy AI Decisions for Targeted Intervention**](2026-10-19-arxiv-conformal-policy-selection-fdr-deployment.md) (in this bank) — uses FDR control over unit-level selections, where per-run FDP variability is equally relevant.
- [**The Benjamini–Hochberg procedure can fail to control the FDR for correlated two-sided Gaussian tests**](https://arxiv.org/abs/2607.12208) — Dobriban (PNAS 2026), the one-factor counterexample this paper dissects.
- [**How much can Gaussian dependence inflate the Benjamini–Hochberg procedure's FDR?**](https://arxiv.org/abs/2607.14812) — Lei (2026), the α√log(1/α) worst-case rate.
- [**Solving the empirical Bayes normal means problem with correlated noise**](https://arxiv.org/abs/1812.07488) — Sun & Stephens (2018), the cashr method whose noise fit drives the FDP estimate.
- [**A dimension-free bound on the FDR of the Benjamini–Hochberg procedure under slowly decaying Gaussian correlations**](https://arxiv.org/abs/2611.32898) — Shang & Guo (2026), worst-case bounds under correlations that decay with index distance.

### Jargon buster

- **FDR vs FDP** — the false discovery proportion is the share of false positives in *one* run's rejection list; the FDR is its average over repeated runs. BH controls the average.
- **BH threshold τ** — the data-chosen p-value cutoff; everything at or below τ = αR/p is rejected.
- **Realized null distribution** — the empirical distribution of the actual null z-scores in one data set. Under correlation it is a random distortion of N(0,1), not N(0,1) itself.
- **Hermite modes / dispersion variate W₂** — coordinates of that distortion. W₂ measures whether the nulls are over- or under-dispersed this time, and it is what two-sided tests mostly feel.
- **Factor model** — test statistics share a few latent factors plus independent noise; conditioning on the factors makes the tests independent.
- **Dense vs sparse regime** — whether BH rejects a positive fraction of hypotheses (dense, covered here) or a vanishing fraction (sparse, not covered).
- **Exchangeable design** — the dependence structure does not distinguish signals from nulls, e.g. signals placed on random genes.
- **cashr** — an empirical Bayes method that fits the correlated-noise distribution as a Gaussian-derivative mixture alongside the signal distribution.
