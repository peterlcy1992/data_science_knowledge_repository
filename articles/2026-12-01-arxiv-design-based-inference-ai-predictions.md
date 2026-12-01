---
id: arxiv-design-based-inference-ai-predictions
title: "Design-Based Inference with AI Predictions"
source: "Chernozhukov, Li, Ni, Hortaçsu, Zhang (arXiv econ.EM)"
url: "https://arxiv.org/abs/2611.39336"
published: "2026-11"
added: "2026-12-01"
category: experimentation-causal
tags: [prediction-powered-inference, riesz-representer, randomized-experiments, cross-fitting, llm-predictions, variance-reduction, stacking, treatment-effects, scarce-labels]
novelty: 4
sourced_via: "full-text fetch"
---

# Design-Based Inference with AI Predictions

**Source:** [Chernozhukov, Li, Ni, Hortaçsu, Zhang (arXiv econ.EM)](https://arxiv.org/abs/2611.39336) · Published 2026-11 · Added 2026-12-01
**Category:** Experimentation & Causal Inference · **Tags:** `prediction-powered-inference`, `riesz-representer`, `randomized-experiments`, `cross-fitting`, `llm-predictions`, `variance-reduction`, `stacking`, `treatment-effects`, `scarce-labels`

## TL;DR

When the study design tells you the weights that turn regression errors into errors in your target (the **Riesz representer**, e.g. known assignment probabilities in an RCT), any AI predictor can be bias-corrected *exactly* with a small labeled sample. Chernozhukov (MIT), Hortaçsu (Chicago) and coauthors extend prediction-powered inference from means to treatment effects, average derivatives, dose shifts and covariate-shift means. They show the estimator is unbiased for every admissible fixed predictor, so predictors can be fitted for *precision* rather than accuracy. Resampling a US cash-transfer RCT with 10% of outcomes labeled, stacked learners on Claude Opus 4.6 predictions, covariates and AI features cut variance by 15.3–45.6% across fourteen outcomes, with about 95% coverage.

## 1. Business context

Outcome labels are often the expensive part of a study: follow-up surveys, expert review, long waits. AI systems can now predict outcomes cheaply for everyone. The question is how to use those predictions without letting their errors bias the estimate.

Prediction-powered inference (PPI) does this for means. Many decisions instead rest on treatment effects, policy counterfactuals or average derivatives. The authors' key observation is that in many designs the weighting function linking regression errors to the target is *known*:
- randomization probabilities in RCTs;
- allocation rules in algorithmic quasi-experiments (lotteries, randomized tie-breaking);
- model-specified density ratios in structural counterfactuals.

When it is known, the correction for prediction error is exact, however bad the predictor.

## 2. Technical details

- **Identity (Lemma, eq. 2/4).** For target θ₀ = E_Q m(Z, γ₀) with known representer α₀, every admissible predictor f satisfies θ₀ = E_Q m(Z, f) + E_P α₀(X){Y − f(X)}. The first term evaluates the functional on predictions for the (large) target sample; the second corrects with weighted residuals on the (small) labeled sample.
- **Examples (Table 1).** Mean (α₀ = 1, recovers PPI); RCT effect (α₀ = d/π(w) − (1−d)/(1−π(w))); average derivative (−∂_d log ρ(d|w)); dose shift; mean under covariate shift (density ratio).
- **Unbiasedness.** With independent labeled and target samples, sample averages give an exactly unbiased estimator for any fixed f. Prediction quality affects only the variance.
- **Cross-fitting.** Valid inference after fitting, allowing the fitted predictor to converge to a *misspecified* limit and imposing no regression convergence rate.
- **Fitting for precision.** When labeled size T = o(N), the labeled correction dominates the variance, so one should minimise the variance of the weighted residual. For linear classes this is OLS with a free intercept after multiplying outcome and regressors by α₀ ("transformed least squares"), which asymptotically attains the smallest leading variance in the class. Full-variance optimisation via direct fitting and **stacking** covers general sample-size ratios.
- **Relation to prior work.** For a mean without shift the correction is PPI; PPI++ already tunes a scalar for variance. The contribution is the common known-representer structure across functionals and valid inference after fitting misspecified prediction classes. Estimated (not known) representers are explicitly outside scope (that case needs debiased-ML error control).

## 3. Impact — potential & realized

**Measured — OpenResearch Unconditional Income Study (ORUS)** (3,000 low-income adults in Illinois and Texas; 1,000 got $1,000/month for three years, 2,000 got $50/month).
- 500 resampling replicates; within each arm, labeled and target records drawn independently with replacement at 10% and 90% of the arm size. Fourteen outcomes (expenditure, employment and income, financial health and saving) whose full-sample effects are distinguishable from zero.
- **AI predictions:** Claude Opus 4.6 at temperature zero predicts each participant's outcome under both payments from baseline survey responses (zero-shot, and few-shot with five held-out examples), plus extra prompted "AI features" on liquidity constraints and labor supply.
- **Variance reduction vs. labeled-only difference in means (mean across outcomes, Table 2):** Fixed PPI 19.6%; PPI++ 21.0%; M1 calibrated zero-shot 21.7%; M2 + covariates 24.4%; M3 few-shot + covariates 26.8%; M4 + AI features 27.6%. Range: fixed PPI 8.5–42.7%, M4 15.3–45.6%.
- **Coverage:** 94.7–94.8% for M1–M4, 95.0% for fixed PPI.
- Stacking beats picking the lowest-variance learner by 0.9 pp and equal weights by 4.3 pp; ridge alone trails stacking by 0.3 pp. Prediction-loss, residual-variance and full-variance fitting give similar precision.

**Stated limits.** One trial, one language model, one seed. Outcomes were selected by full-cohort significance. The model was trained after the study's results became public. Coverage concerns the difference between the two empirical arm means, since source records and assignments stay fixed.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — The right generalisation of PPI for experimenters: known design weights make any predictor safe

For A/B testers this is a familiar idea made general: CUPED/regression adjustment in an RCT is already "predict, then correct with known propensities". The paper puts PPI, AIPW with known propensities and covariate adjustment under one identity, extends it to derivatives and shifts, and, most practically, licenses fitting the predictor for *variance* with stacking and cross-fitting without consistency assumptions. The ORUS numbers (≈20–28% average variance cut at 10% labels) are a realistic picture of what LLM predictions add over covariates: real but not magical, with covariates and few-shot examples doing a good share of the work.

The contamination caveat is serious: Claude Opus 4.6 postdates the published ORUS results, so the predictions could carry leaked outcome information. That does not break validity (the correction is exact) but could flatter the precision gains.

### Similar / related work

- [**Covariance-Calibrated Prediction-Powered Inference**](2026-10-16-arxiv-covariance-calibrated-prediction-powered-inference.md) (in this bank). Another refinement of how much to trust the predictions in PPI.
- [**Augmented Hypothesis Testing with Persona-Based LLM Simulations**](2026-09-25-amazon-ppi-persona-llm-ab-testing.md) (in this bank). PPI with LLM persona predictions for A/B tests, the product-experimentation version of this setup.
- [**Prediction-powered inference**](https://arxiv.org/abs/2301.09633) (Angelopoulos et al., Science 2023). The mean case this paper generalises.
- [**PPI++: Efficient prediction-powered inference**](https://arxiv.org/abs/2311.01453). Tunes a scalar weight on predictions; a special case of fitting for variance.

### Jargon buster

- **Riesz representer** — the weighting function that turns an error in the outcome regression into the resulting error in the target parameter; for an RCT effect it is the inverse-propensity weight.
- **Prediction-powered inference (PPI)** — combine predictions on a large unlabeled set with a small labeled set that corrects the predictions' bias.
- **Cross-fitting** — fit the predictor on some folds and evaluate on others, so fitting noise does not bias the estimate.
- **Stacking** — choosing weights for several learners' predictions; here, weights minimising the estimator's variance.
- **Transformed least squares** — OLS after multiplying outcome and regressors by the known representer.
