---
id: arxiv-geodesic-synthetic-control-augmentation-did
title: "Geodesic Synthetic Control: Augmentation and Difference-in-Differences"
source: "arXiv (stat.ME)"
url: "https://arxiv.org/abs/2612.10472"
published: "2026-12"
added: "2026-12-10"
category: experimentation-causal
tags: [synthetic-control, synthetic-did, augmented-synthetic-control, difference-in-differences, random-objects, distributional-outcomes, wasserstein, frechet-mean, geodesic-transport, comparative-case-studies]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.ME listing"
---

# Geodesic Synthetic Control: Augmentation and Difference-in-Differences

**Source:** [arXiv (stat.ME)](https://arxiv.org/abs/2612.10472) · Published 2026-12 · Added 2026-12-10
**Category:** Experimentation & Causal Inference · **Tags:** `synthetic-control`, `synthetic-did`, `augmented-synthetic-control`, `difference-in-differences`, `random-objects`, `distributional-outcomes`, `wasserstein`, `frechet-mean`, `geodesic-transport`, `comparative-case-studies`

## TL;DR

Kurisu (Tokyo), Zhou (Minnesota), Otsu (LSE) and Müller (UC Davis) extend two well-known fixes for poor synthetic-control pre-treatment fit to outcomes that cannot be added or subtracted, such as distributions and covariance matrices. One fix is augmented synthetic control (Ben-Michael et al. 2021). The other is synthetic DiD (Arkhangelsky et al. 2021). The paper's versions are **AGSC** (augmented geodesic synthetic control) and **GSDID** (geodesic synthetic DiD). Both replace the additive "+ correction" step with a *geodesic transport* that keeps outcomes valid. In simulations with 3×3 covariance matrices, AGSC and GSDID are the only methods whose error stays below 0.37 in all four settings. In an application to Russian age-at-death distributions after the Soviet collapse, GSDID estimates a gap of −5.52 years in mean age at death for males and −3.21 for females (1992–1999).

## 1. Business context

- **The problem.** Synthetic control builds a weighted mix of untreated "donor" units that tracks a single treated unit before an intervention, then uses that mix as the counterfactual afterwards. Most methods assume scalar or vector outcomes. Many real outcomes are *random objects*: a whole income or wage distribution per region, a covariance matrix of asset returns, a trade network, compositional shares (e.g. sectoral employment), or a yield curve. For these, ordinary addition, subtraction and scaling are generally not available. A naive difference of two densities is not a density.
- **Prior state.** The authors' earlier geodesic synthetic control (GSC, Kurisu et al. 2025) replaces weighted averages with weighted **Fréchet means** so that synthetic controls work in such spaces. But GSC inherits synthetic control's known weakness, **imperfect pre-treatment fit** (Ferman & Pinto 2021; Abadie & L'Hour 2021). When the treated unit sits outside what any convex mix of donors can reach, the counterfactual is biased.
- **Why existing fixes don't transfer.** Augmented SC adds a regression-based bias correction. Synthetic DiD adds the weighted controls' pre-to-post change to the treated unit's weighted pre-period level. Both are *additive* corrections, which do not exist in a general metric space.
- **The bet.** If you can define, for any two outcomes α→β, a map that applies "the same change" at a third outcome ω (a geodesic transport Γ_{α,β}(ω)), you can carry both corrections over while respecting the outcome constraints. Examples of such constraints are positive-definiteness and integrating to one.
- **Practitioner relevance.** This applies to geo or market-level case studies where the outcome is a distribution, not a mean. Examples are a policy's effect on the *whole* wage distribution, on basket-size or latency distributions, or on portfolio covariance (volatility plus co-movement).

## 2. Technical details

**Setting.** Panel {Y_{j,t}} in a uniquely geodesic metric space (ℳ, d). Unit 1 is treated after T₀ and units 2…J+1 are never treated. Unit weights w lie on the simplex.

**Geodesic transport (Assumption 1).** For any α, β there is a map Γ_{α,β}: ℳ→ℳ with Γ_{α,β}(α) = β that gives a unique output for every starting point. It is specified *in addition to* the metric. Worked spaces:
- **Euclidean / L² functions:** Γ_{f,g}(h) = h + g − f, so everything reduces to the classical estimators.
- **Univariate distributions, 2-Wasserstein:** geodesics and Fréchet means average quantile functions. Transport is F⁻¹_{Γ(ω)} = F⁻¹_β ∘ F_α ∘ F⁻¹_ω, defined on distributions with a common compact support and continuous, strictly increasing CDFs.
- **SPD matrices, Log-Euclidean metric:** Γ_{A,B}(C) = exp{log C + log B − log A}, which preserves positive-definiteness. Frobenius, power, affine-invariant and Log-Cholesky metrics are noted as alternatives.
- Also covered: networks via graph Laplacians (Frobenius metric), compositions via the square-root map to the sphere, and multivariate densities under Fisher–Rao.

**AGSC (eq. 2).** Fit GSC weights ŵ by minimising mean squared pre-period distance (eq. 1). Fit an outcome regression m̂_t on control units. Options named are global **Fréchet regression** (Petersen & Müller 2019) for Euclidean predictors and **geodesic optimal transport regression** (Zhu & Müller 2026) for object predictors. Then transport the GSC prediction along the displacement from "regression prediction for the weighted controls" to "regression prediction for the treated unit". With Euclidean outcomes this reduces exactly to Ben-Michael et al.'s augmented SC. **Proposition 1:** if the regression discrepancy is the same geodesic displacement (under the transport-induced equivalence) as GSC's bias, AGSC recovers the untreated outcome exactly.

**GSDID (eq. 3–4).** Adds time weights λ on pre-periods. They are chosen so each control's λ-weighted pre-period Fréchet mean matches its post-period Fréchet mean. The counterfactual transports the treated unit's λ-weighted pre-period outcome by the weighted controls' pre-to-post displacement. In Euclidean space it has the same form as Arkhangelsky et al.'s synthetic DiD. With T₀ = 1, T = 2 and uniform unit weights it reduces to the geodesic DiD of Zhou et al. (2026).

**Identification (Theorem 1).** Under a latent model Y_{j,t}(N) = g(U_j, V_t), GSDID identifies the post-period Fréchet mean of the untreated outcome under *either* of two routes:
- (A3) a synthetic-control-type exact-replication condition, with no parallel-trends restriction (analogous to Gunsilius 2023); or
- (A4) **geodesic parallel trends**: the weighted controls' pre-to-post displacement, transported to the treated unit's weighted pre-period outcome, gives its untreated post-period outcome. Exact unit balance is not required.

**Asymptotics.**
- **Theorem 2 (AGSC):** J fixed, T₀ → ∞. Prediction error ≤ population augmentation bias + C·(perturbation magnitude) + O_p(regression estimation rate) + o_p(1) from weight estimation. **Corollary 1:** AGSC can be consistent even when the population GSC fit is imperfect, as long as the remaining augmentation bias and perturbations vanish.
- **Theorem 3 (GSDID):** a robustness bound when both J and T₀ may grow. It separates the population GSDID discrepancy, the distance of estimated unit and time weights from the latent identifying sets, and perturbation error. The authors deliberately do not require uniform consistency over growing simplices. **Corollary 2:** consistency under either identification route if the weight errors and perturbations vanish.
- Required regularity conditions include Lipschitz-type stability of the transport map (Assumption 6) and Hölder-type stability of the aggregates in the weights (Assumption 8).

**Inference and extensions.** A placebo permutation test (Remark 3) reassigns treatment to each unit and ranks the post-period distance between observed and counterfactual. The authors say it is a valid permutation p-value only under a sharp null and an exchangeable assignment mechanism. Otherwise it is descriptive. Remark 4 covers per-period effects (period-specific time weights) and multiple treated units (Fréchet mean across treated units).

**Simulation design.** 3×3 SPD outcomes under the Log-Euclidean metric, Y = exp{0.3I + a_j H₁ + b_j f_t H₂ + 0.5 f_t H₃ + 0.1E}. The level a_j is observed as a covariate. The trend loading b_j is not. J ∈ {20, 50} donors, T₀ ∈ {20, 100}, 500 replications, and one post period. Four settings: exact unit balance, persistent level imbalance (treated a₁ = 1.5 outside the donor range [−1, 1]), heterogeneous trends, and an omitted trend loading in the regression. The error floor from the realised perturbation is 0.1√6 ≈ 0.245.

## 3. Impact — potential & realized

**Realized (simulations, Table 1; RMSE in log-Euclidean metric):**
- **Level imbalance:** GSC ≈ 0.60. AGSC and GSDID 0.31–0.36. Geodesic DiD (GDID, uniform weights) is near the floor (≈ 0.25) because differencing removes a common-trend level gap.
- **Heterogeneous trends:** GSC ≈ 0.71–0.72 and GDID ≈ 1.15. Uniform-time GSDID ≈ 0.49–0.52. AGSC 0.32–0.36 and GSDID 0.32–0.36. The time weights matter here.
- **Omitted trend loading:** regression alone ≈ 0.62, versus AGSC/GSC 0.263 and GSDID 0.274 at J = 20, T₀ = 100. Unit weights recover what the misspecified outcome model misses.
- **Exact balance:** estimating time weights costs a little, e.g. GSDID 0.280 vs GSC 0.263 at J = 20, T₀ = 20.
- Overall: "no method is best in every setting", but AGSC and GSDID are the only ones under 0.37 everywhere. Every other method reaches about 0.5 or more in a setting where its missing component matters.

**Realized (application, Russian mortality):**
- Data: Human Mortality Database period life tables. Densities on ages 0–100 under 2-Wasserstein geometry. Russia is treated. Controls are 16 European countries. Pre-period 1970–1990, post-period 1992–1999 (1991 omitted). Fitted separately by sex.
- Weights concentrate on Portugal plus Ireland (females) and Portugal plus Finland (males). Time weights fall mainly on 1990.
- Estimated effect size (Wasserstein distance): **3.82 years (females), 5.77 years (males)**. Mean-age gaps −3.21 / −5.52, median gaps −2.58 / −6.04.
- Age-varying shifts: at counterfactual ages 60 and 80, −5.94 and −2.46 years (females) and −6.91 and −4.25 (males). This indicates a change in *shape*, not just location.
- Year-by-year: the largest gaps are in 1994 (−4.54 F, −8.04 M), followed by partial recovery and renewed widening by 1999 (−3.70 / −6.30).
- Held-out pre-period validation (Table 2) uses three blocks × two sexes. GSDID beats GSC in all six comparisons (GSC errors 4.26–8.20 years) and GDID in five. The exception is males 1985–1987, during the anti-alcohol campaign (2.04 vs 1.30). GDID(last), which uses only the last pre-period, is similar to GSDID and better in 3 of 6.
- Robustness: leave-one-donor-out gives gaps of 3.82–4.00 (F) and 5.62–5.88 (M). In the placebo comparison, Russia has the largest gap of the 17 countries for both sexes.
- The authors' caveat: the gaps cannot separate the economic transition from the reversal of the anti-alcohol campaign, which was Russia-specific.

**Potential.** The paper offers a principled way to run synthetic-control-style case studies on whole distributions or matrices, with bias correction, without collapsing to a scalar summary. The authors flag open work: data-driven correction strength (choosing a point on the GSC→AGSC geodesic by held-out fit), prediction regions for the *realised* counterfactual, simultaneous quantile bands, and sensitivity analysis across metrics and transport maps. The choice of geometry is part of the identifying assumption.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean, well-validated geometric port of ASCM and SDID; incremental within the authors' own GSC/GDID programme

The construction is elegant: one primitive (geodesic transport) turns both augmentation and synthetic DiD into object-valued methods, and both reduce exactly to the Euclidean originals. The two-route identification result for GSDID is a nice touch. It is still a fairly direct composition of the group's prior GSC (2025) and geodesic DiD (2026) papers with two well-known Euclidean fixes. Inference is the weak spot. There is only a placebo rank test, which the authors honestly call descriptive without an exchangeable assignment, and no intervals for the counterfactual distribution.

For product and marketing DS, the practical hook is distributional geo case studies, e.g. "how did the whole delivery-time or basket-size distribution in this market shift?". That use case is real but niche. Under 2-Wasserstein in 1-D, all of this amounts to averaging quantile functions, so teams could prototype it quickly with quantile-function SDID. The held-out mortality table is the most transferable lesson. The simple "last pre-period plus uniform donors" baseline is nearly as good as GSDID, so always benchmark against it. I'd expect uptake mainly among economists and demographers already using Wasserstein DiD or distributional SC.

### Similar / related work

- [**Honest Inference for Synthetic Controls with Imperfect Fit: Time-Split Validity and the Choice of Anchor**](2026-10-26-arxiv-honest-inference-synthetic-controls-imperfect-fit.md) (in this bank) — tackles the same imperfect-fit problem for a scalar treated unit outside the donor hull. It takes the inference route (split-sample intervals), whereas this paper takes the bias-correction route for object outcomes.
- [**Shared-Donor Inference for Fixed-Set Heterogeneity in Synthetic Difference-in-Differences**](2026-10-14-arxiv-shared-donor-inference-synthetic-did.md) (in this bank) — joint inference for several Euclidean SDID effects sharing a donor pool. It complements GSDID's multiple-treated-unit extension, which lacks formal inference.
- [**Long-Term Quantile Treatment Effects with Combined Experimental and Observational Data**](2026-11-18-arxiv-long-term-quantile-treatment-effects-combined-data.md) (in this bank) — another move from average to whole-distribution effects, in a combined experimental plus observational design rather than a single-unit panel case study.
- **Arkhangelsky et al. (2021), "Synthetic Difference-in-Differences"** and **Ben-Michael, Feller & Rothstein (2021), "The Augmented Synthetic Control Method"** — the Euclidean estimators that AGSC and GSDID reduce to. **Gunsilius (2023)**, distributional synthetic controls, supplies the perfect-replication identification argument used for route (A3).

### Jargon buster

- **Random object** — An outcome that is a whole structured thing (a distribution, a covariance matrix, a network) rather than a number, living in a space where you can measure distances but cannot simply add or subtract.
- **Fréchet mean** — The "average" defined as the point minimising the (weighted) sum of squared distances to the observations. For numbers it is the ordinary mean. For 1-D distributions under Wasserstein it averages quantile functions.
- **Geodesic transport** — A rule for applying "the change from α to β" at a new starting point ω while staying in the valid outcome space. It is the object-valued analogue of ω + (β − α).
- **Geodesic parallel trends** — The DiD assumption restated for objects: the weighted controls' pre-to-post change, applied to the treated unit's pre-period outcome, gives what the treated unit would have looked like untreated.
- **2-Wasserstein distance** — For 1-D distributions, the L² distance between quantile functions. Here it is measured in years of age at death.
