---
id: arxiv-two-routes-validity-nonstandard-standard-errors
title: "Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think"
source: "arXiv (econ.EM) — Ding (UC Berkeley), Lei (Stanford GSB), Zhang (Yale) & Zhou (NYU)"
url: "https://arxiv.org/abs/2612.17969"
published: "2026-12"
added: "2026-12-14"
category: statistical-modeling
tags: [cluster-robust-standard-errors, hac, two-way-clustering, spatial-standard-errors, design-based-inference, dual-validity, regression, when-to-cluster]
novelty: 4
sourced_via: "full-text fetch"
---

# Two Routes to Validity: Nonstandard Standard Errors Are More Robust Than We Think

**Source:** [arXiv (econ.EM) — Ding, Lei, Zhang & Zhou](https://arxiv.org/abs/2612.17969) · Published 2026-12 · Added 2026-12-14
**Category:** Statistical Modeling · **Tags:** `cluster-robust-standard-errors`, `hac`, `two-way-clustering`, `spatial-standard-errors`, `design-based-inference`, `dual-validity`, `regression`, `when-to-cluster`

## TL;DR

Robust, clustered, HAC and spatial standard errors were built for dependence in the regression *errors*, yet many papers have found them valid when instead the *regressor* has the right structure (as in design-based inference for randomized experiments). Peng Ding, Lihua Lei, Zifeng Zhang and Wen Zhou give one explanation: the regression t-statistic is approximately symmetric in the residualized regressor and the residualized errors. So a standard error is valid if it captures the dependence in **either** one — "dual validity". The practical upshot: since the regressor is observed (and, in an experiment, its assignment is known), you can justify your choice of standard error from the regressor's dependence rather than from guesses about unobserved errors.

## 1. Business context

- **The everyday decision.** Every regression-based analysis — an experiment readout with covariates, a panel study, a geo analysis — has to pick a standard error: heteroskedasticity-robust, clustered (at what level?), two-way clustered, HAC, or spatial. In the model-based tradition this is justified by assumptions about the dependence of unobserved errors, which "are often difficult to test directly".
- **A pile of "surprises".** Design-based work has repeatedly found that these "nonstandard standard errors" (Angrist & Pischke's term) remain valid without those error assumptions, when restrictions are placed on the regressor instead. The question the paper asks: "Are these isolated surprises, or do they follow from a general principle?"

## 2. Technical details

- **Common framework.** Model-based and design-based inference are placed in one framework that does not require observations to be independent or identically distributed.
- **The symmetry.** For all the standard errors considered, the t-statistic is approximately X̃⊥ᵀε̃⊥ / √((X̃⊥ ⊙ ε̃⊥)ᵀ W (X̃⊥ ⊙ ε̃⊥)), where X̃⊥ and ε̃⊥ are the regressor of interest and the errors after residualizing on the other covariates, and W is the weight matrix that encodes the standard error's assumed dependence (cluster blocks, Bartlett kernel, spatial kernel…). This expression is symmetric in X̃⊥ and ε̃⊥.
- **Two routes.** (1) *Random-ε*: condition on the regressor and restrict the errors' dependence — the conventional route. (2) *Random-X*: condition on the errors and impose the analogous restriction on the residualized regressor. Under either set of low-level assumptions, inference is asymptotically exact (or conservative under a weaker condition). The authors formalize this for one-way clustered, two-way clustered, temporal HAC and spatial correlation robust standard errors, plus the non-robust SE.
- **Relation to double robustness.** Like double robustness, one of two non-nested assumptions suffices — but dual validity concerns dependence, not nuisance models, and requires estimating nothing extra.
- **Practical asymmetry.** The theory is symmetric, practice is not: error dependence is unobserved, while the regressor's dependence "only involves observables" and in experiments is known by design. Principle: "when the error dependence is hard to justify, researchers may instead choose the nonstandard standard error to match the dependence structure of the regressor" — echoing the rule of thumb to cluster at the level at which the regressor varies.

## 3. Impact — potential & realized

**Realized — four semi-synthetic illustrations built on real data:**
- **Cluster-robust (ACS 2024 PUMS, n = 980,254; log income → log property value).** Clustering at division (9), state (51) or PUMA (2,462) level, with Bell–McCaffrey or wild cluster bootstrap. Division clustering performed best (the structure is in both regressor and errors). State clustering was valid when the regressor had no cross-state dependence even though errors did, and degraded only gradually as regressor dependence grew — coverage is "governed by the weaker source of dependence". PUMA clustering performed poorly.
- **HAC (Farber et al. 2021 union density vs top-10% income share; 47 states × 77 years).** Residuals showed much stronger serial correlation than the regressor. Adding common shocks to either the errors or the regressor, coverage with HAC (Bartlett, lag 20) stayed stable as shock size grew — valid as long as the weighting captured one side's dependence.
- **Two-way clustering (Henn et al. 2025, Kimia II campaign, 3,281 village-years from 193 villages)** — used to test whether an added clustering dimension is needed, applying the test to the regressor and residuals separately.
- **Spatial correlation robust SEs** — a fourth application.

**Potential.** A principled, observable basis for one of the most argued-over choices in applied analysis — and a reminder that, in a randomized experiment, clustering at the randomization unit is justified by the design itself.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Unifies a decade of "why does clustering still work?" results into one usable principle

The individual results being unified are known (design-based validity of EHW and cluster SEs, Abadie et al.'s "when should you cluster"), but a single symmetry argument covering one-way, two-way, HAC and spatial SEs is genuinely clarifying. For data scientists the takeaway is operational: look at how your treatment/regressor is assigned and how it correlates across units and time, then choose the SE that captures that — you don't need to defend a story about the errors. It's also a useful lens for geo experiments and switchbacks, where regressor dependence is set by the design.

Caveats: the results are asymptotic and the illustrations semi-synthetic; with few clusters you still need small-sample corrections (the paper uses Bell–McCaffrey and wild bootstrap). And "either side" means *residualized* regressor — covariate adjustment changes what dependence remains.

### Similar / related work

- [**Sampling-based versus design-based uncertainty in regression analysis**](https://doi.org/10.3982/ECTA12675) — Abadie, Athey, Imbens & Wooldridge (Econometrica 2020); the design-based view this paper generalizes.
- [**Unlocking 66% Faster Experiments with Covariate Adjustment**](2026-10-12-instacart-covariate-adjustment-power-analysis-clustered-data.md) (in this bank) — Instacart's clustered-data regression SEs in practice.
- [**Anytime-Valid Inference in Linear Models with Clustered Outcomes**](2026-10-20-arxiv-anytime-valid-clustered-linear-models.md) (in this bank) — clustered regression inference in the sequential setting.

### Jargon buster

- **Nonstandard standard error** — Any standard error that allows for heteroskedasticity or dependence: robust, clustered, HAC, spatial.
- **HAC** — Heteroskedasticity- and autocorrelation-consistent SE, for time-series dependence (e.g. Newey–West with Bartlett weights).
- **Design-based inference** — Uncertainty comes from how the treatment/regressor was assigned (e.g. randomization), not from a model of the outcome's errors.
- **Residualized** — What's left of a variable after regressing it on the other covariates.
- **Dual validity** — The paper's term: the SE is valid if it matches the dependence in either the residualized regressor or the residualized errors.
