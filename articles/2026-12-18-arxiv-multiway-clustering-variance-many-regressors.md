---
id: arxiv-multiway-clustering-variance-many-regressors
title: "Variance Estimation with Multi-way Clustering and Many Regressors"
source: "arXiv (econ.EM) — Baiyun Jing & Anna Mikusheva (Harvard University; MIT and Aarhus Center for Econometrics)"
url: "https://arxiv.org/abs/2612.28905"
published: "2026-12"
added: "2026-12-18"
category: statistical-modeling
tags: [cluster-robust-standard-errors, two-way-clustering, two-way-fixed-effects, minque, many-controls, unbalanced-panels, leverage, conjugate-gradient, variance-estimation, matched-data, econometrics]
novelty: 4
sourced_via: "full-text fetch"
---

# Variance Estimation with Multi-way Clustering and Many Regressors

**Source:** [arXiv (econ.EM) — Jing & Mikusheva](https://arxiv.org/abs/2612.28905) · Published 2026-12 · Added 2026-12-18
**Category:** Statistical Modeling · **Tags:** `cluster-robust-standard-errors`, `two-way-clustering`, `two-way-fixed-effects`, `minque`, `many-controls`, `unbalanced-panels`, `leverage`, `conjugate-gradient`, `variance-estimation`, `matched-data`, `econometrics`

## TL;DR

Regressions with many fixed effects plus one-way or two-way clustering are common. In unbalanced panels, though, the usual clustered standard errors are built from residuals that are smaller than the true errors and correlated differently, so they can understate uncertainty. The authors bring back Rao's 1970s **MINQUE** (minimum norm quadratic unbiased estimator). They show it always exists for an OLS coefficient's variance, can be computed with conjugate gradients without ever forming a huge matrix, and is consistent under stated "local connectivity" conditions on the panel. In simulations calibrated to a radiology AI experiment, MINQUE tests rejected at 4.6–5.3% at a nominal 5%. Standard two-way estimators rejected at up to 18.7%. In a published school RCT, MINQUE standard errors were larger, and one headline effect was no longer significant at 5%.

## 1. Business context

- **The everyday setup.** Analysts estimate a treatment effect from data where the same unit shows up in many groups: workers × firms, students × teachers, radiologists × cases, users × sellers. Fixed effects absorb much of the dependence, and researchers then cluster along one or two dimensions "just in case". In a review of *Quarterly Journal of Economics* papers from 2016–2026, the authors found 80 papers with 297 specifications using two-way clustering. In 51 of them the two-way fixed effects exactly match the two clustering dimensions.
- **What goes wrong.** With many controls, "residuals differ from the errors not only in scale but also in their dependence structure". OLS partly overfits the noise, so squared residuals understate error variances. In unbalanced, heteroskedastic panels the leverage differs a lot from one observation to the next, so a single degrees-of-freedom correction cannot fix it (citing Imbens & Kolesár 2016).
- **The gap.** Quoting MacKinnon (2026): "no method yields reliable inferences in every case." Several estimators handle one-way clustering with many controls. The authors say none is known to be consistent under two-way clustering in unbalanced panels with many controls. The two-way estimators of Cameron, Gelbach & Miller (CGM, 2011) and Davezies et al. (DDG, 2025) assume a fixed number of controls.
- **Why exchangeability doesn't rescue it (Proposition 1).** If errors are exchangeable across units and periods, two-way fixed effects remove the cluster components exactly, so "no clustering adjustment is needed". This is an exact finite-sample result. It means existing consistency results that rely on exchangeability apply only in the one case where clustering doesn't matter. The authors call exchangeability "quite strong", because it implies homoskedasticity and homogeneous dependence.

## 2. Technical details

**Setup.** Model Y = βX + δ′W + e, where W may be high-dimensional (for example, thousands of fixed effects). A set 𝒯 lists the observation pairs whose errors may be correlated: the diagonal for independent errors, same-unit pairs for one-way clustering, and same-unit or same-period pairs for two-way. OLS gives β̂ = Σ ω_ℓ Y_ℓ, and its variance is V = Σ_{(ℓ,ℓ̃)∈𝒯} ω_ℓ ω_ℓ̃ E[e_ℓ e_ℓ̃]. Residuals are computed with the null imposed, ê = M(Y − β₀X). Lemma OA.1 lets you substitute β̂ for β₀.

**Estimator.** V̂ = ê′Ωê. Ω minimises the Frobenius norm subject to (A) MΩM = Ω and (B) Ω_ℓℓ̃ = ω_ℓω_ℓ̃ on 𝒯. Together, (A) and (B) make V̂ exactly unbiased. Because (B) pins down the entries on 𝒯, minimising the norm shrinks the off-𝒯 entries, and those are exactly the source of noise.
- **Closed form.** V̂ = Σ_{(ℓ,ℓ̃)∈𝒯} q*_ℓℓ̃ ê_ℓ ê_ℓ̃, where G q* = S vec(ωω′) and G = S(M⊗M)S′. G is the |𝒯|×|𝒯| operator describing how residualizing changes the weights on error covariances. MINQUE inverts it.
- **Existence.** The target always lies in the range of G, so MINQUE exists and is unique even when G is singular. G is singular whenever fixed effects sit at the cluster level. This matters because Kolesár et al. (2026) did not pursue MINQUE: they described it as infeasible to compute and noted that invertibility conditions were unknown.
- **Independent errors.** Here G = M∘M, and MINQUE coincides with Cattaneo, Jansson & Newey (2018), which builds on Rao (1970) and Bera et al. (2002).

**Computation (Section 2.3).** Conjugate gradients need only products Gq = S vec(MQM). Each product is a residualization of Q's columns and then its rows (2n residualizations per iteration), so the |𝒯|×|𝒯| matrix is never stored. In a dense panel of about 3,000 reads, 𝒯 has roughly 170,000 pairs, and G would have about 3×10¹⁰ entries.
- CG converged in at most 220 iterations in all simulations and in the application, in under a minute on one Apple M2 Pro core.
- The slowest n = 3,000 panel took 33 s. Scaling to n = 30,000 took 36 minutes.
- The same eigenvalue bound η that drives consistency also controls the CG convergence rate.

**Consistency (Theorem 1).** (V̂ − V̂₀)/V → 0 in L² under three conditions: (1) treatment weights spread out, so no dependent group dominates β̂; (2) the smallest eigenvalue of G, *restricted to the partialled-out subspace*, is at least η > 0; and (3) moment bounds. The restriction in (2) matters because the full G is often singular with fixed effects, while the restricted eigenvalue can still be bounded away from zero.

**Primitive panel conditions for two-way FE (unit i, period t).**

| Error structure | Sufficient "local connectivity" condition | Eigenvalue bound |
|---|---|---|
| Independent (Thm 2) | Every observation lies in an observed balanced 3×3 subpanel | λ_min(G) ≥ 1/972 |
| One-way by unit (Thm 3) | Each unit seen ≥2 periods; every pair of its periods also shared by ≥2 other units | Assumption 2 holds (proof gives 1/3) |
| Two-way (Thm 5, Assn 9) | Every unit and period has ≥4 obs; overlaps \|T_i∩T_j\| ≥ 4 and \|N_s∩N_z\| ≥ 4 | x′Gx ≥ (1/9)‖x‖² |

The independent-errors condition weakens Verdier (2020), who required a 3×5, 4×4 or 5×3 subpanel to guarantee min M_ℓℓ > 1/2.

**CLT under two-way dependence without exchangeability (Theorem 4).** The authors use a Hoeffding decomposition e_it = a_it + b_it + q_it + ε_it. They assume the interaction q can be approximated by low-rank products (Assumption 6) and that the residualized regressor has growing effective rank (Assumption 8), which rules out a strong factor structure in the regressor. Under these, β̂ is asymptotically normal, which avoids the non-Gaussian limits of Menzel (2021). The authors describe this result as "somewhat tangential".

## 3. Impact — potential & realized

**Calibrated simulations (realized, simulation only).** The DGP is fitted by MLE to 9,540 reads from Agarwal et al. (2023), a randomized experiment on AI assistance for radiologists (159 radiologists, 324 cases). The error includes AI × radiologist and AI × case shocks. Panels are re-simulated with about 3,000 reads, from sparse (3×2) to dense (20×10). There are 1,000 panels per design and 1,000 outcome draws per panel, with a nominal 5% test.

| Spec (FE; clustering) | Estimator | 3×2 rej. % (V̂/V) | 20×10 rej. % (V̂/V) |
|---|---|---|---|
| 1: radiologist + case FE; by case | MINQUE | 4.9 (1.00) | 5.3 (0.96) |
| | Cluster-robust (Arellano) | 15.0 (0.54) | 5.6 (0.94) |
| | Cluster jackknife, t_{C−1} | 0.0 (3.99) | 4.8 (1.04) |
| 2: radiologist + case FE; two-way | MINQUE | 4.9 (1.00) | 4.7 (1.00) |
| | CGM / DDG | 18.7 (0.45) | 5.6 (0.93) |
| | CV3 (MacKinnon et al. 2024) | 5.4 (1.01) | 5.3 (1.01) |
| | CV3, max-se | 0.0 (3.99) | 4.6 (1.06) |
| 3: case + hospital×month FE; two-way | MINQUE | 4.9 (1.00) | 4.7 (1.00) |
| | CGM | 11.9 (0.63) | 5.6 (0.93) |
| | CV3 | 1.2 (1.65) | 4.8 (1.05) |

- MINQUE was close to nominal in all 12 panel × specification cells (4.6–5.3%). The 5.3% in Spec 1's dense panel is attributed to within-radiologist dependence that one-way clustering ignores, not to estimator bias.
- Plug-in estimators (Arellano, CGM, DDG) understate variance, and the problem is worst in sparse panels. Jackknives tend to be conservative. The Hansen (2026) critical value fixes the jackknife's conservativeness but overshoots slightly (5.1–6.5%). CV3 was close to nominal in Spec 2 but conservative in Spec 3's sparse panels (≤2.5%).
- The local connectivity conditions are clearly violated for many observations in these sparse panels, but MINQUE still performed well. The authors read this as evidence that the conditions are conservative (sufficient, not necessary).
- In a separate worker–firm simulation (Figure 1), CGM and DDG increasingly understated the variance as fixed effects were added. CJN understated it under non-exchangeable clustering. Exact figure values are not given in the text.

**Empirical re-analysis (realized).** The authors revisit Sorrenti et al. (2025), the PATHS socio-emotional skills RCT in Zurich: 56 schools in 14 strata, treatment assigned at school level, 71 controls, clustered by school, with |𝒯| = 14,803–22,175 pairs.

| Outcome | β̂ | Original SE (CR1) | MINQUE SE | p (orig. t) | p (MINQUE) | p (randomization inf.) |
|---|---|---|---|---|---|---|
| Academic track at 13 | 0.044 | 0.020 | 0.024 | 0.028 | 0.062 | 0.054 |
| Academic HS completion | 0.071 | 0.021 | 0.028 | 0.001 | 0.010 | 0.016 |
| University by 24 | 0.065 | 0.022 | 0.029 | 0.003 | 0.025 | 0.027 |

The original standard errors were about 75–85% of the MINQUE ones. The first effect loses 5% significance, and the other two keep 5% but lose 1% significance. MINQUE p-values are "much closer" to the paper's own randomization-inference p-values.

**Potential.** One estimator covers arbitrary controls and any user-specified dependence set 𝒯 (one-way, two-way, or overlapping groups). It is unbiased by construction, and in the paper's experiments no estimate was ever non-positive. It is a candidate default for matched-data and panel regressions where analysts now choose between under-covering plug-ins and conservative jackknives.

**Limits.** The theory requires strict exogeneity, a scalar (or fixed-dimensional) regressor of interest, and a correctly specified 𝒯. The primitive conditions are derived only for two-way FE designs. The evidence is one calibrated simulation family plus one re-analysis; there is no software release or production deployment described in the text.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns a 50-year-old idea into a practical, provably consistent default for the messiest clustering case

**What is new.** MINQUE itself is old, and under independence it is already known (Cattaneo et al. 2018). The contributions are: showing it *always exists* even when the system is singular, which removes the objection raised by Kolesár et al.; a matrix-free CG algorithm that makes it feasible; and the first consistency result for two-way FE with two-way clustering in unbalanced panels, stated as checkable panel-graph conditions. Proposition 1 is a neat, uncomfortable observation: the exchangeability assumption behind standard two-way theory is exactly the case where clustering is unnecessary after two-way FE.

**What a working data scientist should do with it.**
- If you run a regression with high-dimensional fixed effects on sparse matched data (marketplaces, rater × item labels, user × content experiments) and report CGM/`reghdfe`-style two-way clustered SEs, assume they may be too small. The sparse-panel rows above show variance ratios of 0.45–0.63.
- A practical sanity check is to compare against a jackknife (CV3) and, if treatment was randomized, against randomization inference. MINQUE should land between an under-covering plug-in and a conservative jackknife.
- At tens of thousands of rows, the reported cost is minutes to tens of minutes per coefficient on one core. That is fine for a paper, but heavy for large-scale experimentation platforms without engineering work.

**Adoption barriers.** No package is named in the text. Runtime grows quickly with n (33 s → 36 min for 10× the data). You also need one CG solve per coefficient and per null value if you impose the null. Uptake will come first from applied econometricians; experimentation teams will wait for an implementation in fixest/pyfixest-type tooling.

### Similar / related work

- [**Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think**](2026-12-14-arxiv-two-routes-validity-nonstandard-standard-errors.md) (in this bank) — a complementary view: clustered and two-way SEs can be valid through regressor dependence. This paper instead fixes the many-controls bias on the error side.
- [**Positive Weights Do Not Certify TWFE Inference: A Design Diagnostic under Treatment-Effect Heterogeneity**](2026-11-16-arxiv-positive-weights-do-not-certify-twfe-inference.md) (in this bank) — another warning that conventional TWFE standard errors can have the wrong size.
- [**Fold Design for Cross-Fitting on Networks and Panels**](2026-12-02-arxiv-fold-design-cross-fitting-networks-panels.md) (in this bank) — variance in panel and network data depends on the dependence graph, as with local connectivity here.
- [**Unlocking 66% Faster Experiments with Covariate Adjustment: Power Analysis for Clustered Data, Ratio Metrics, and OLS Regression**](2026-10-12-instacart-covariate-adjustment-power-analysis-clustered-data.md) (in this bank) — industry use of clustered OLS SEs with covariates, where many-controls bias could bite.
- [**Cluster-robust inference for quadratic forms**](https://arxiv.org/abs/2602.13537) — Kolesár, Min, Wang & Zhang (2026); characterised MINQUE under one-way clustering but recommended a leave-one-cluster-out alternative.
- [**Analytic inference with two-way clustering**](https://arxiv.org/abs/2506.20749) — Davezies, D'Haultfœuille & Guyonvarch (2025); the DDG estimator, which assumes a fixed number of controls.
- [**Jackknife inference with two-way clustering**](https://arxiv.org/abs/2406.08880) — MacKinnon, Nielsen & Webb (2024); the CV3 estimators used as baselines.
- [**When can we trust cluster-robust inference?**](https://arxiv.org/abs/2604.02000) — MacKinnon (2026); the survey the paper quotes on the absence of a universally reliable method.
- [**Cluster-robust standard errors for linear regression models with many controls**](https://arxiv.org/abs/1806.07314) — D'Adamo (2018); the closest prior approach under one-way clustering.
- **Cattaneo, Jansson & Newey (2018), "Inference in linear regression models with many covariates and heteroscedasticity"** (JASA) — the independent-errors special case that MINQUE reproduces.

### Jargon buster

- **MINQUE** — Rao's minimum norm quadratic unbiased estimator: among all quadratic forms in residuals that are unbiased for the variance, pick the one with the smallest (Frobenius) norm. This is the one least driven by error products that should average to zero.
- **Two-way clustering** — Allowing errors to be correlated whenever two observations share either dimension (same worker *or* same firm), while treating observations that share neither as uncorrelated.
- **Residual maker (M)** — The projection that removes the controls (for example, all fixed effects) from a vector. Residuals are Me, which mixes and shrinks the true errors.
- **Leverage** — How much an observation's own value pulls its fitted value. In sparse matched panels it varies widely, which is why a single degrees-of-freedom correction fails.
- **Local connectivity** — The authors' panel conditions requiring each observation to sit in a small, well-overlapping sub-grid (for example, a balanced 3×3 block), which keeps the MINQUE weights bounded.
- **Exchangeability** — The error array's distribution is unchanged when units or periods are relabelled. With two-way FE, this makes clustering adjustments unnecessary (Proposition 1).
- **Conjugate gradient** — An iterative solver for symmetric positive (semi)definite systems that only needs matrix–vector products, so the giant system matrix never has to be stored.
