---
id: arxiv-distributional-treatment-effects-partially-observed-outcomes
title: "Efficient Inference for Distributional Treatment Effects with Partially Observed Outcomes"
source: "Hirata, Byambadalai, Oka, Yasui (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.35570"
published: "2026-11"
added: "2026-12-01"
category: experimentation-causal
tags: [distributional-treatment-effects, surrogates, prediction-powered-inference, llm-judges, ordinal-outcomes, uniform-confidence-bands, semiparametric-efficiency, cross-fitting, llm-evaluation]
novelty: 3
sourced_via: "full-text fetch"
---

# Efficient Inference for Distributional Treatment Effects with Partially Observed Outcomes

**Source:** [Hirata, Byambadalai, Oka, Yasui (arXiv stat.ME)](https://arxiv.org/abs/2611.35570) · Published 2026-11 · Added 2026-12-01
**Category:** Experimentation & Causal Inference · **Tags:** `distributional-treatment-effects`, `surrogates`, `prediction-powered-inference`, `llm-judges`, `ordinal-outcomes`, `uniform-confidence-bands`, `semiparametric-efficiency`, `cross-fitting`, `llm-evaluation`

## TL;DR

In an experiment comparing two LLMs (or prompts), an automated judge can score every response but humans rate only a subsample. The paper estimates the **distributional treatment effect** (DTE): the difference in the probability of a human rating at or below each cutpoint, which shows, say, whether an update reduces poor responses even when the median doesn't move. A cross-fitted estimator combines conditional CDFs with and without the surrogate, comes with uniform confidence bands across cutpoints and an efficiency bound, and allows labeling to depend on observables and the surrogate (MAR) and the judge's scale to differ from the human scale. Bootstrap SEs were lower than IPW in all 18 dataset–cutpoint cells.

## 1. Business context

LLM evaluation increasingly runs as a randomized comparison: change the model, prompt or generation policy, and measure quality. Human ratings are expensive; LLM judges are cheap but make systematic errors. Prediction-powered inference and surrogate-assisted ATE estimation (Kallus & Mao, 2025) use the cheap scores without treating them as ground truth. Many rubrics are ordinal (MT-Bench 1–10, Prometheus 1–5, HelpSteer2 0–4), and the average can hide changes in the tails. Two arms can share median 3 while the share rated ≤1 falls from 20% to 10%.

## 2. Technical details

- **Estimand.** Δ(y) = F₁(y) − F₀(y) for human-rated outcome Y across cutpoints y; invariant to monotone recoding of the scale; works for discrete and mixed outcomes (QTE methods like Jiang et al. 2023 assume continuity).
- **Estimator.** Cross-fitted, combining conditional CDFs of Y given covariates with and without the surrogate S, plus known/estimated labeling and treatment probabilities (doubly-robust-style score Ψ_w). Labeling may be MAR given covariates, treatment and surrogate.
- **Theorem 1.** Gaussian-process limit in ℓ^∞ over cutpoints; uniform bands via a Rademacher multiplier bootstrap with studentization. Nuisance product-rate conditions; o_P(n^{−1/4}) rates suffice, and known weights remove the corresponding product restrictions.
- **Efficiency.** Identifies the semiparametric efficiency bound and decomposes the variance gain over IPW on the labeled subsample and over covariate-only adjustment without the surrogate.
- No continuous density and no agreement between surrogate and primary scales required.

## 3. Impact — potential & realized

**Measured.**
- **Simulation (n = 2,000, 500 reps, five-category ordinal outcome, 20% MCAR labeling):** MSE across cutpoints 30–45% lower than labeled-only, 34–48% lower than untuned thresholdwise PPI, 8–21% lower than covariate-only adjustment; 9–23% lower than raw-score PPI++, 4–15% lower than learned-CDF PPI++, 18–24% lower than labeled-only regression adjustment. Pointwise coverage 0.958–0.962.
- **BiGGen Bench:** Mistral-7B-Instruct-v0.2 vs Mixtral-8x7B-Instruct-v0.1 on 695 prompts, 200 human 1–5 ratings, GPT-4 Turbo judge as surrogate. SE ratios vs IPW 0.61–0.95; vs covariate-only 0.95–1.03; MSE vs covariate-only 0.78–0.90 over 500 repeated assignments. Comparable to thresholdwise PPI++.
- **Other applications:** HelpSteer2 (399 human ratings, 2% mask), US wine reviews (LLM 1–5 score of tasting note as surrogate for professional points), ACTG 175 (week-20 CD4 as surrogate for week-96 CD4). Across all 18 cells, SEs lower than IPW in all 18 (5–64% reductions) and lower than covariate-only in 16.
- **Stated limits:** continuous-outcome bands slightly under-cover in simulation; how much labeled data suffices for reliable bands is unresolved. Bootstrap SEs ignore prompt, reviewer and trial-design dependence.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — The right estimand for rubric-scored LLM A/B tests, assembled from known parts

DTEs plus surrogate-assisted efficient estimation plus uniform bands is a careful combination rather than a new idea, but it fits a real need: LLM evaluation teams report mean judge scores when the decision is usually about the share of bad outputs. The honest finding is that gains over covariate adjustment are modest when the judge is weak (BiGGen) and large when the surrogate is informative (wine). Worth adopting as the default readout for ordinal human-rated evals.

### Similar / related work

- [**Design-Based Inference with AI Predictions**](2026-12-01-arxiv-design-based-inference-ai-predictions.md) (in this bank). Same predict-and-correct logic for linear functionals; this paper extends to the whole CDF with MAR labeling.
- [**Score-aware nonparametric adaptation of prediction-powered inference**](2026-11-24-arxiv-score-aware-prediction-powered-inference-glm.md) (in this bank). Another adaptation of PPI to how informative the predictions are.
- [**Trustworthy Method Comparison with AI Judges: Estimation and Design under Order, Batch, and Aggregation Effects**](2026-10-07-arxiv-trustworthy-method-comparison-ai-judges.md) (in this bank). Judge-based comparison design; complements this paper's inference.
- [**PPI++: Efficient prediction-powered inference**](https://arxiv.org/abs/2311.01453). Thresholdwise baseline in the experiments.

### Jargon buster

- **Distributional treatment effect (DTE)** — difference between arms in the probability of an outcome at or below each threshold.
- **Surrogate** — a cheap, always-observed proxy (here an LLM judge score) for the expensive outcome.
- **MAR labeling** — which units get human labels may depend on observed information, but not on the unobserved rating itself.
- **Uniform confidence band** — a band that covers the whole curve across all cutpoints simultaneously at the stated level.
- **Semiparametric efficiency bound** — the lowest variance any regular estimator can achieve under the model.
