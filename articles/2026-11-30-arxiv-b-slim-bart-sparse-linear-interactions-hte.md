---
id: arxiv-b-slim-bart-sparse-linear-interactions-hte
title: "B-SLIM: BART Sparse Linear Interactions Model for Heterogeneous Treatment Effects"
source: "Balci et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.33246"
published: "2026-11"
added: "2026-11-30"
category: statistical-modeling
tags: [heterogeneous-treatment-effects, cate, bart, bayesian-causal-forest, horseshoe-prior, global-local-shrinkage, semi-parametric, effect-modifiers, shapley-values, ihdp, clinical-trials, personalized-medicine, uplift]
novelty: 3
sourced_via: "full-text fetch"
---

# B-SLIM: BART Sparse Linear Interactions Model for Heterogeneous Treatment Effects

**Source:** [Balci et al. (arXiv stat.ME)](https://arxiv.org/abs/2611.33246) · Published 2026-11 · Added 2026-11-30
**Category:** Statistical Modeling · **Tags:** `heterogeneous-treatment-effects`, `cate`, `bart`, `bayesian-causal-forest`, `horseshoe-prior`, `global-local-shrinkage`, `semi-parametric`, `effect-modifiers`, `shapley-values`, `ihdp`, `clinical-trials`, `personalized-medicine`, `uplift`

## TL;DR

B-SLIM keeps Bayesian Causal Forest's flexible BART model for baseline risk but replaces BCF's second forest, the one for the treatment effect, with a linear model in all main effects and pairwise interactions, under horseshoe-type shrinkage. You get coefficient-level inference on effect modifiers and analytic Shapley values. When effects really are (near-)linear, it beats BCF: CATE RMSE 0.574 vs 0.993 at N = 250. On a strongly non-linear effect, BCF wins on magnitudes: at N = 3,000, B-SLIM's CATE coverage drops to 42%, though it still ranks patients better. On IHDP the two Bayesian models tie and beat DR-, S- and R-learner implementations. In the CANVAS diabetes trials it flags baseline HbA1c, age and race as effect modifiers.

## 1. Business context

The paper frames four questions behind personalized treatment decisions: who benefits, why (which covariates drive the effect), how certain we are, and what would have happened under the other arm. Clinical subgroup analyses answer the "why" one covariate at a time, and "often suffer from a lack of statistical power and prevalent Type-I errors".

Tree-based Bayesian methods, notably BART and Bayesian Causal Forests (Hahn et al.), "frequently outperform other methods" in causal inference competitions. The authors see two remaining problems for practitioners:
- **Uncertainty.** Credible intervals for CATEs exist, but their frequentist coverage "can depend on regularization and the treatment effect structure".
- **Interpretability.** A forest for τ(x) gives little direct insight into which covariates drive heterogeneity. Post-hoc surrogate models add a second modelling step and extra variance.

Medical heterogeneity is also typically *small*, and flexible ML "may require large samples" to detect it. The bet is that a parametric, sparse treatment-effect model is more sample-efficient when heterogeneity is roughly linear-plus-interactions, while a nonparametric prognostic model protects against misspecifying baseline risk. Prior semi-parametric BART models (Zeldow et al.; Prado et al.) used non-sparse priors, which forces pre-selection of candidate modifiers and dropping their interactions; "in practice effect modifiers are rarely known beforehand".

## 2. Technical details

- **Model.** y_i = μ(x_i, π̂(x_i)) + u_i τ(x_i) + ε_i, with Gaussian noise. μ has a standard BART prior. τ(x) = α + Σ β_j x_j + Σ_{j<k} β_{jk} x_j x_k over *all* covariates; the same covariates can enter both parts. Products of two contrast columns from categorical covariates are excluded.
- **Regularization-induced confounding.** The fitted propensity score π̂ enters μ as a covariate, following Hahn et al. In observational data it comes from a Bayesian logistic regression with main effects and pairwise interactions. In an RCT the assignment probability is known, and a constant adds nothing as a split variable.
- **Treatment coding.** u_i = z_i (0/1) or z_i − ½ (symmetric). Symmetric coding gives both arms' mean functions equal prior variability; 0/1 lets the treated arm vary more. The authors recommend choosing by context (BCF instead estimates the coding).
- **Shrinkage prior.** α ~ N(0, 10²). Main effects: β_j ~ N(0, σ²λ_j²) with half-Cauchy λ_j, so no global scale. Interactions: β_jk ~ N(0, σ²λ_jk²λ_glob²) with half-Cauchy local and global scales. σ² ~ InvGamma(1, 0.001). Gibbs sampling uses the Makalic–Schmidt auxiliary-variable form. A 95% interval excluding zero is read as evidence of effect modification (pointwise).
- **Fitting.** Bayesian backfitting alternates: draw BART μ on residuals y − uτ; draw the linear τ block on residuals y − μ; draw σ². BART uses 250 trees, split probability 0.95(1+d)⁻², maximum depth 10, ≥ 5 observations per leaf. Four chains, 2,000 burn-in and 4,000 retained draws each, after 25 grow-from-root iterations. One N = 500 fit took 2.2 minutes on a laptop CPU (Intel i5-1335U).
- **Interpretation.** Because τ is linear, marginal Shapley values for τ(x_i) are analytic (equation 5) and split into main-effect and interaction parts, giving a posterior for variable importance.
- **Variant tested and rejected.** Residualizing treatment (u = z − π̂, Robinson-style) *increased* CATE RMSE by 14.3–36.2% in a paired simulation.
- **Simulation design.** The Hahn et al. data-generating process: five covariates, linear or non-linear prognosis, targeted selection (worse prognosis, more likely treated). N from 250 to 3,000, 200 replicates per cell. Four effect shapes: homogeneous τ = 3; linear interaction τ = 1 + 2x₂x₄; heavy sigmoid saturation in x₁ (slope 2.5); mild saturation (slope 0.4). The comparison is with BCF only, since both share the BART prognostic part.
- **IHDP design.** 747 children, 25 covariates (27 encoded columns), 139 (18.6%) treated, 100 simulated outcome surfaces. The true τ is a difference of an exponential and a linear surface, so it is outside B-SLIM's basis. Ten-fold out-of-sample evaluation with cross-fitted propensities. Comparators: BCF, plus a DR-learner (SuperLearner + AIPW pseudo-outcome), an R-learner (causal forest) and an S-learner (SuperLearner).

## 3. Impact — potential & realized

**Measured — simulations.**
- **Linear-interaction effect.** B-SLIM has lower CATE RMSE, shorter intervals and higher CATE coverage than BCF. Linear prognosis, N = 250: CATE RMSE 0.574 vs 0.993. At N = 3,000: 0.149 vs 0.331, with interval length 0.652 vs 1.289 and coverage 0.97 vs 0.94. The gap is largest from N = 250 to 1,000, where BCF "often shrinks the treatment effect back towards homogeneity".
- **Heavy saturation (misspecified).** BCF wins on magnitudes. Linear prognosis, N = 3,000: CATE RMSE 0.452 vs 0.211, and B-SLIM coverage 0.42 vs 0.95. B-SLIM's posterior "concentrates around a biased linear approximation". But B-SLIM has higher Spearman rank correlation with the true CATE in *every* heterogeneous cell. Under heavy saturation its interval-based rule recovers on average 29.9% of the true top decile at precision 0.994, vs 1.3% at 0.757 for BCF.
- **Mild saturation.** From N = 500, B-SLIM has lower CATE RMSE with coverage near or above nominal.
- **Homogeneous effect.** Both shrink towards homogeneity; BCF has lower CATE RMSE under linear prognosis.
- **ATE.** Nominal 95% ATE intervals cover 94.0–97.5% under linear prognosis for both models, with a small positive bias. Coverage is "less satisfactory in some settings" under non-linear prognosis.

**Measured — IHDP (100 replicates).**
- Mean CATE RMSE: BCF 1.720, B-SLIM 1.739, DR-learner 2.343, S-learner 3.109, R-learner 4.212. BCF wins in 75 of 100 data sets. Spearman 0.892 vs 0.879 (DR 0.716). Calibration slope: BCF 0.928, B-SLIM 0.808.
- By signal strength (quartiles of sd(τ)): BCF wins 24 of 25 in the weakest quartile; B-SLIM wins 16 of 25 in the strongest.
- Individual intervals: coverage 93.0% (B-SLIM) vs 91.4% (BCF); B-SLIM is wider (5.04 vs 4.55), with fewer Type S errors overall and higher sign AUC (0.992 vs 0.976). After rescaling both to ~95% empirical coverage, the share of children whose interval excludes zero is 87.6% vs 87.8%.

**Measured — CANVAS Program** (two randomized, double-blind, placebo-controlled canagliflozin trials in type 2 diabetes; data via YODA). Outcome: 52-week change in HbA1c. Trained on CANVAS-R (5,018), validated on CANVAS (3,004).
- Out-of-sample CATE correlation between the models: 0.69 at N = 1,000, 0.84 on the full sample. B-SLIM has lower outcome RMSE at every training size.
- Both uplift curves stay close to the random-targeting diagonal, which "limits the evidence for improved targeting".
- Race (grouped), baseline HbA1c and age have the largest Shapley contributions, mostly through main effects. Simultaneous 95% intervals for these contrasts exclude zero. Higher baseline HbA1c goes with a larger treatment-related reduction (coefficient −0.094, CI [−0.145, −0.044]); older age with a smaller one (0.090, [0.033, 0.147]). The reduction is larger in Black or African American than in White participants.

**Limitations the authors state.** Strong non-linearity in τ cannot always be captured by main effects and pairwise interactions. Computation grows with covariates and interactions. Coverage is below nominal for both Bayesian methods on IHDP except in the weakest quartile. The Student-t and probit variants are implemented but untested.

**Potential.** Practical guidance from the authors: use B-SLIM when heterogeneity plausibly fits main effects plus pairwise interactions and you need modifier-level inference or both potential outcomes; use BCF when strong non-linearity is plausible. On real data, compare out-of-sample outcome prediction, check group-level calibration in a randomized validation set, and check whether the two models' rankings agree; strong disagreement "calls for further model checking". Code: R package `bslim`, built on `stochtree`.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A sensible, well-evaluated hybrid: BCF's prognostic forest plus a horseshoe interaction model for τ

Each part is known: BART prognosis with a propensity covariate (BCF), sparse linear CATE models with interactions (Tian et al. 2014), horseshoe priors, and semi-parametric BART (Zeldow, Prado). The contribution is combining them with sparsity over the full pairwise space and testing it honestly. The authors include a scenario designed to break their model and report 42% coverage there. They also coverage-match intervals before comparing detection rates, which is rare in CATE papers. I would remember two findings. A misspecified linear τ can still *rank* patients better than a forest even when its magnitudes are badly biased. And at small N, BCF's forest for τ tends to collapse to homogeneity.

For tech experimentation teams, this is a strong template for "explainable uplift" when you need to tell a product owner which segments drive the effect, with posterior intervals per modifier, rather than handing over a black-box CATE score. My caveats: CANVAS's flat uplift curves are a reminder that statistically significant modifiers need not give useful targeting. And pointwise coefficient intervals over a quadratic number of terms invite multiplicity problems; the paper uses simultaneous intervals for its CANVAS contrasts, and I would make that the default.

### Similar / related work

- [**Bayesian regression tree models for causal inference: regularization, confounding, and heterogeneous effects**](https://arxiv.org/abs/1706.09523) — Hahn, Murray & Carvalho: Bayesian Causal Forests, the direct baseline. B-SLIM keeps its prognostic forest and propensity covariate and swaps the τ forest for a sparse linear model.
- [**Bayesian Causal Forests for Zero-Inflated Continuous Outcomes**](2026-10-16-arxiv-bcf-zero-inflated-continuous-outcomes.md) (in this bank) — another BCF extension, changing the outcome model (hurdle plus smearing) rather than the treatment-effect model.
- [**Priors and parameterizations for Bayesian regression with categorical variables and interactions (BayesABCs)**](2026-10-29-arxiv-bayesabcs-categorical-interactions-shrinkage-priors.md) (in this bank) — shrinkage priors for main effects and interactions in regression; relevant to B-SLIM's handling of categorical contrasts and its suggested linked main/interaction shrinkage.
- [**A Bayesian machine learning approach to direct and spillover effects in cluster-randomized trials with noncompliance**](2026-10-21-arxiv-bayesian-bart-spillover-cluster-trials-noncompliance.md) (in this bank) — another BART-based causal model, applied to a cluster-randomized deworming trial.
- [**Chiseling: Powerful and Valid Subgroup Selection via Interactive Machine Learning**](https://arxiv.org/abs/2509.19490) — Cheng, Spector & Janson: error-controlled benefit-subgroup selection, which the authors cite as a future direction instead of estimating τ(x).

### Jargon buster

- **CATE** — conditional average treatment effect: the expected effect for people with a given covariate profile.
- **Prognostic function μ(x)** — the expected outcome without treatment as a function of covariates (baseline risk).
- **BART** — Bayesian Additive Regression Trees: a sum of many small, heavily regularized trees with a full posterior.
- **Bayesian Causal Forest (BCF)** — two BART models, one for prognosis and one for the treatment effect, with the propensity score fed into the prognostic part.
- **Global–local (horseshoe-type) shrinkage** — a prior with a global scale pulling all coefficients to zero and per-coefficient scales that let strong signals escape.
- **Regularization-induced confounding** — bias when a heavily shrunk outcome model under-adjusts for confounders; mitigated by including the propensity score.
- **Shapley values for τ** — a split of each person's predicted effect into per-covariate contributions; analytic here because τ is linear.
- **Type S error** — an interval excludes zero but on the wrong side, getting the sign of the effect wrong.
- **IHDP** — a semi-synthetic benchmark with real covariates and simulated outcomes, so true individual effects are known.
