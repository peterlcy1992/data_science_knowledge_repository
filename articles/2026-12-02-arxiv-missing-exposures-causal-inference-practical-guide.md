---
id: arxiv-missing-exposures-causal-inference-practical-guide
title: "Addressing Missing Exposures in Causal Inference: A Practical Guide"
source: "Wang et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.33336"
published: "2026-11"
added: "2026-12-02"
category: experimentation-causal
tags: [missing-data, missing-exposure, aipw, doubly-robust, multiply-robust, multiple-imputation, complete-case, observational-studies, simulation]
novelty: 3
sourced_via: "full-text fetch"
---

# Addressing Missing Exposures in Causal Inference: A Practical Guide

**Source:** [Wang et al. (arXiv stat.ME)](https://arxiv.org/abs/2611.33336) · Published 2026-11 · Added 2026-12-02
**Category:** Experimentation & Causal Inference · **Tags:** `missing-data`, `missing-exposure`, `aipw`, `doubly-robust`, `multiply-robust`, `multiple-imputation`, `complete-case`, `observational-studies`, `simulation`

## TL;DR

When the treatment/exposure variable itself is partly missing, running AIPW on complete cases is not protected by double robustness: in simulations with 40% missing exposure it had −13% to −21% relative bias under MAR (coverage 88% and 74%) and −36% under MNAR (coverage 37%). The authors (Johns Hopkins Biostatistics) frame single imputation, multiple imputation and a multiply-robust (MR) estimator as ways to impute different parts of the ideal complete-data AIPW estimator. Main practical rule: put the observed outcome Y in the exposure imputation model. Leaving it out gave −46% to −68% bias.

## 1. Business context

AIPW is now a default observational-effect estimator because it is doubly robust and works with ML nuisance models. But the paper's examples (EHR lab tests never ordered, missed cohort-study visits, intermittent pollution monitors) show the exposure is often missing. The same thing happens in product data whenever "was this user treated/exposed?" comes from patchy logging, surveys or self-report. Dropping those rows is the most common fix. Teams also hesitate to use the outcome when imputing treatment, because "keep design separate from analysis" (Rubin 2007) seems to forbid it. The paper settles when complete cases are safe, which method to use, and whether Y belongs in the missingness models.

## 2. Technical details

- **Setup.** Observe O = (X, R, RA, Y), with binary exposure A observed only when R = 1. Estimand: ATE τ = E{Y(1) − Y(0)} under consistency, positivity and conditional exchangeability. Mechanisms: MCAR, MAR given X, MAR given (X, Y) (e.g. two-phase designs that measure exposure more often in cases), and MNAR.
- **Why complete-case AIPW fails.** Two separate problems: (1) selection changes the nuisance functions, so m_CC and g_CC differ from their full-data versions *even if learned consistently*. This is not misspecification. (2) Contributions are averaged over the complete-case covariate distribution, which misses τ when R depends on X and the CATE is heterogeneous (per Ross et al. 2020). Under MCAR it is consistent but less precise.
- **Single imputation.** Fit P(A=1 | X, Y, R=1) on complete cases, draw Bernoulli imputations, then run AIPW. The imputation model needs Y even when missingness depends on X only. Otherwise imputed A is independent of Y within covariate strata, which weakens the exposure–outcome association. Treating imputations as observed understates SEs.
- **Multiple imputation.** M completed datasets, AIPW on each, pooled with Rubin's rules T = Ū + (1 + 1/M)B. Same requirement to include Y.
- **Multiply-robust (MR).** Treat the AIPW contribution H(O^C; m, g) as a pseudo-outcome. Regress it on always-observed (X, Y) to get q, model the observation probability π(X, Y), and form an AIPW-style estimator for the mean of H. It is consistent if (one of m, g) **and** (one of q, π) is consistent (Levis et al. 2024). When R depends on X only, q and π can use X alone.
- **Simulation design** (adapted from Shi et al. 2025): three N(0,1) covariates, logistic exposure and outcome, n = 2,000, missingness calibrated to 40%, 500 replications. 10-fold cross-fitting, propensities truncated to [0.025, 0.975], MI with 10 datasets × 10 iterations. Packages: R `AIPW`, `mice`, `drcmd`. Code on GitHub.

## 3. Impact — potential & realized

**Measured (simulation only; no real-data application):**
- **Mechanisms:** under MCAR, complete-case AIPW showed little bias. Under MAR, SI, MI and MR had small bias. SI coverage was below 90% in every setting. MI and MR stayed near 95%, though MR had higher RMSE under MAR. Under MNAR every incomplete-data method was biased: CC −36%, SI/MI about −16%, MR −22%.
- **Effect heterogeneity** (exposure–covariate interaction 0 / 0.5 / 1): with main-effects models, SI and MI bias grew with interaction strength. Under MAR, coverage fell to about 30% (SI) and 60% (MI). Adding interactions to both the imputation and outcome models helped. MR and complete-data AIPW kept small bias and about 95% coverage. Complete-case bias flipped from negative to positive.
- **Leaving Y out:** SI/MI bias was −46% to −47% (coverage <25%) under MAR|X and −68% (coverage <1%) under MAR|(X,Y). Including Y brought bias to near zero, with MI coverage 96–98% and SI 76–85%. For MR, including Y under MAR|(X,Y) cut bias from −33% to −0.5% (coverage 69% → 91%). Under MAR|X it made little difference.
- **Nonlinear DGP (Kang–Schafer covariates, GLM vs random forest):** RF reduced bias for some estimators but did not consistently improve RMSE or coverage. MI kept positive bias. MR stayed below 95% coverage.

**Recommendations (authors):** double robustness does not protect against missing-exposure bias, so complete-case analysis needs a justification grounded in the study design. Including the observed outcome is "a reasonable default". Account for missingness in inference as well as estimation by preferring MI or MR over single imputation, and run specification sensitivity checks. Neither MI nor MR removed bias under MNAR.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clear tutorial with useful numbers, not a new method

All three methods already exist (Williamson et al. 2012; Levis et al. 2024; Feldman & Reiter 2026 on outcome-assisted MI). The contribution is putting them side by side as "reconstruct the complete-data AIPW" and giving a simulation that makes the stakes concrete. The most useful line for practitioners: impute treatment *with* the outcome, contrary to many people's instincts. Limitations: logistic DGPs only, 40% missingness only, no real dataset, and MR's coverage weakened under the nonlinear setup. The RMSE-versus-coverage tradeoff between MI and MR is left to the reader. For experimentation teams, this applies to exposure-logging gaps and triggered-analysis setups where the "exposed" flag is incomplete.

### Similar / related work

- [**When Listwise Deletion Works: Causal Diagrams and Complete-Case Regression**](2026-11-04-arxiv-when-listwise-deletion-works-causal-diagrams-complete-case.md) (in this bank). A graphical criterion for when complete-case ATE estimation stays valid. It complements this paper's warning about complete-case AIPW.
- [**When Sample-Splitting Choices Matter in TMLE and AIPW: Cross-Fitting, Targeting, and Repetition**](2026-10-15-arxiv-tmle-aipw-sample-splitting-cross-fitting.md) (in this bank). A simulation study of AIPW/TMLE coverage. This paper uses the same 10-fold cross-fitting.
- **Doubly robust estimators of causal exposure effects with missing data in the outcome, exposure or a confounder** (Williamson, Forbes & Wolfe, Statistics in Medicine 2012). Earlier doubly robust work this guide builds on.

### Jargon buster

- **AIPW** — augmented inverse probability weighting. It adds outcome-model predictions to propensity-weighted residuals and stays consistent if either model is right.
- **Complete-case analysis** — dropping every row with a missing value before analysis.
- **MAR vs MNAR** — missing at random: missingness is explained by observed variables. Missing not at random: it still depends on the missing value itself.
- **Multiply-robust estimator** — consistent if one model in each of two pairs is correct (here outcome/propensity, and pseudo-outcome/observation probability).
- **Rubin's rules** — the formula for pooling multiply-imputed estimates. Total variance = average within-imputation variance + (1 + 1/M) × between-imputation variance.
- **Pseudo-outcome** — a constructed quantity (here each unit's AIPW contribution) that is regressed on observed variables as if it were the outcome.
