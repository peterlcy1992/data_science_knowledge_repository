---
id: arxiv-averaging-cate-strata-bayesian-partial-pooling
title: "Averaging Conditional Treatment Effects within Strata via Bayesian Partial Pooling of Covariate Distributions"
source: "Tokyo University of Science & Keio (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.01966"
published: "2026-12"
added: "2026-12-03"
category: experimentation-causal
tags: [heterogeneous-treatment-effects, standardization, g-formula, bayesian-bootstrap, mixture-models, partial-pooling, bart, subgroup-analysis, small-strata]
novelty: 3
sourced_via: "full-text fetch"
---

# Averaging Conditional Treatment Effects within Strata via Bayesian Partial Pooling of Covariate Distributions

**Source:** [Tokyo University of Science & Keio (arXiv stat.ME)](https://arxiv.org/abs/2612.01966) · Published 2026-12 · Added 2026-12-03
**Category:** Experimentation & Causal Inference · **Tags:** `heterogeneous-treatment-effects`, `standardization`, `g-formula`, `bayesian-bootstrap`, `mixture-models`, `partial-pooling`, `bart`, `subgroup-analysis`, `small-strata`

## TL;DR

A stratum's average treatment effect (ATE) is the conditional effect averaged over that stratum's covariate distribution. In small strata that distribution is poorly estimated. Ohigashi and Sugasawa model the covariate distributions with a **Bayesian latent cluster mixture (LCM)**: Gaussian components shared across strata, with stratum-specific mixing weights. Small strata borrow from similar strata rather than from a single pooled distribution. LCM often lowers RMSE in sparse strata (e.g. 0.046 vs 0.072 for the Bayesian bootstrap at n = 5), but gains depend on the distributional structure and nominal coverage is not consistently reached.

## 1. Business context

Average effects can hide subgroup benefit or harm, so analysts estimate ATEs per stratum (age band, disease type, or in industry a market or customer segment). Standardization (a g-formula special case) needs both an outcome model and each stratum's covariate distribution. Common choices are the **empirical distribution** (ignores its uncertainty) and the **Bayesian bootstrap** (BB). Both are restricted to covariate values seen in that stratum, so they cannot borrow from others. The **hierarchical Bayesian bootstrap** (HBB; Oganisian et al., 2024) shrinks every stratum toward the pooled distribution by an amount set by sample size and a concentration parameter, not by how similar the strata are. This can bias heterogeneous strata.

## 2. Technical details

- **LCM.** Covariates in stratum v follow Σₗ π_{v,l} N(μₗ, Σₗ) with L components shared across strata and stratum-specific Dirichlet mixing proportions (total concentration α = 0.1). Covariates are conditionally independent within a component, and continuous plus categorical covariates are modelled jointly. Gaussian kernels put density on unseen continuous values, unlike the empirical distribution, BB or HBB.
- **Modularity.** The covariate model is fitted **separately** from the outcome regression, and posterior draws of both are paired in standardization, so both uncertainties propagate. This works with any Bayesian outcome model, e.g. BART or Bayesian causal forests. The R package is **strataLCM**.
- **Simulations.** 12 strata in 3 distributional groups with stratum sizes 200/80/20/5 (n = 915) and 4-D covariates from a four-component Gaussian mixture. Group ATEs (≈ −0.017, 0.113, 0.271) differ only through covariate distributions. Three settings: (a) known effect function; (b) Bayesian logistic outcome model; (c) logit-BART. 1,000 replications each, with an oracle-group benchmark.
- **Case study.** SUPPORT right-heart-catheterization (RHC) data: 5,218 patients, 15 strata from four diagnostic indicators (sizes 9–1,305), 40 covariates, outcome = 180-day death (risk difference). Stratum-specific Bayesian logistic regression (Stan, 5,000 draws); LCM with 60 components.

## 3. Impact — potential & realized

**Measured.**
- **Known effect function:** as strata shrink, Empirical/BB RMSE grows while LCM stays lower, especially in sparse strata. At n = 5 in Group 2 the RMSE is 0.046 (LCM) vs 0.072 (BB), with a small difference in Group 1. HBB does well in Group 2 but much worse in Groups 1 and 3, the cost of shrinking toward a pooled distribution.
- **Logistic outcome model:** at n = 5, LCM coverage is 0.91–0.95 against 0.62–0.81 for Empirical, with shorter intervals than BB, but below nominal in some settings. HBB's narrow intervals undercover in Groups 1 and 3.
- **BART:** RMSE at n = 5 in Group 2 is 0.060 (LCM) vs 0.092 (BB). Coverage is less uniform: in Group 3, Empirical covers slightly better than LCM.
- **RHC:** all four methods agree that only two strata (respiratory-only, n = 1,245, LCM 0.075 [0.015, 0.129]; cardiovascular-only, n = 1,305, 0.100 [0.053, 0.151]) exclude zero. LCM intervals are narrower than HBB in all eight strata with fewer than 100 patients. Smaller strata borrow more.
- **Robustness (authors):** some stability with incompatible strata or tail differences, but performance can deteriorate at intermediate distributional separation and under misspecification. Better covariate distributions cannot remove outcome-model uncertainty.

**Potential.** A drop-in replacement for the covariate-averaging step in Bayesian subgroup and segment-level effect reporting when some segments are tiny.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Sensible fix to an overlooked half of standardization, honestly reported

Most HTE work focuses on the outcome model. This paper points out that the covariate-distribution half also needs regularising in small strata, and that HBB's "shrink toward the pool" can hurt. Sharing mixture components so that borrowing follows similarity is a clean idea taken from small-area estimation. The results are refreshingly hedged: gains are setting-dependent and coverage is not guaranteed. For product DS this maps to segment-level lift reporting (small markets or cohorts), where the same issue appears.

### Similar / related work

- [**Partial pooling beats synthetic respondents as estimators, not as covariates: a preregistered small-sample tournament**](2026-11-13-arxiv-partial-pooling-vs-synthetic-respondents-small-area.md) (in this bank). Partial pooling for small groups, there for outcomes rather than covariate distributions.
- [**Stratified Randomization Incorporating Historical Control Data**](2026-11-17-arxiv-stratified-randomization-historical-control-data.md) (in this bank). Another stratum-level borrowing problem, at the design stage.
- [**BART: Bayesian additive regression trees**](https://arxiv.org/abs/0806.3286) (Chipman, George & McCulloch). The flexible outcome model used in the sensitivity analysis.

### Jargon buster

- **Standardization / g-formula** — estimate a stratum's ATE by averaging model-predicted treated-minus-control outcomes over that stratum's covariate distribution.
- **Bayesian bootstrap** — random Dirichlet weights on observed rows, giving posterior uncertainty for an empirical distribution.
- **Hierarchical Bayesian bootstrap** — BB whose weights are shrunk toward the pooled sample via a hierarchical Dirichlet process.
- **Latent cluster mixture** — mixture model whose components are shared by all groups while each group has its own mixing weights.
- **Coverage** — how often a nominal 95% interval contains the true value across replications.
