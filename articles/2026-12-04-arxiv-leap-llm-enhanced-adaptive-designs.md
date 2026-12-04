---
id: arxiv-leap-llm-enhanced-adaptive-designs
title: "Language Model Enhanced Adaptive Designs for Power and Participant Welfare"
source: "UC Berkeley, USC & UC San Diego (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.04836"
published: "2026-12"
added: "2026-12-04"
category: experimentation-causal
tags: [response-adaptive-randomization, cara, regression-adjustment, llm-predictions, few-shot, rag, variance-reduction, clinical-trials, valid-inference]
novelty: 3
sourced_via: "full-text fetch"
---

# Language Model Enhanced Adaptive Designs for Power and Participant Welfare

**Source:** [UC Berkeley, USC & UC San Diego (arXiv stat.ME)](https://arxiv.org/abs/2612.04836) · Published 2026-12 · Added 2026-12-04
**Category:** Experimentation & Causal Inference · **Tags:** `response-adaptive-randomization`, `cara`, `regression-adjustment`, `llm-predictions`, `few-shot`, `rag`, `variance-reduction`, `clinical-trials`, `valid-inference`

## TL;DR

**LEAP** uses arm-specific LLM outcome predictions as regression-adjustment covariates *and* to drive covariate-adjusted response-adaptive randomization (CARA). Predictions are tailored with few-shot examples or RAG drawn from earlier trial participants, and averaged over resampled example sets so the dependence this creates can be analysed as a U-statistic-like structure. The authors prove asymptotic normality and consistent variance estimation. In BRIGHTEN-calibrated simulations (Qwen3-8B), LEAP with RAG cut estimated variance by 33.20% (efficiency objective) and optimized unfavorable-outcome risk by 19.50% (welfare objective) relative to regression adjustment.

## 1. Business context

- Trials (and online experiments) collect rich baseline data, including free text, but sample sizes are small, so conventional regression adjustment with many covariates overfits, and unstructured data is hard to use at all.
- Two payoffs from using baseline information: more precise effect estimates (covariate adjustment), and adaptive allocation during enrollment, either toward the arm with greater adjusted variability (precision) or toward the arm with lower risk of unfavorable outcomes (participant welfare). These are CARA designs.
- LLMs can turn structured plus free-text baselines into outcome predictions using pretrained knowledge. The difficulty is that predictions built from earlier participants then guide later assignments, coupling prediction, allocation and the final analysis.

## 2. Technical details

- **Design.** Two-arm (extended to multi-arm) CARA trial in T stages within prespecified strata. After an equal-allocation exploration period, allocation probabilities are updated per stratum (bounded in [δ, 1−δ]) under one of two objectives: I) statistical efficiency (Neyman-type allocation on adjusted variances), II) participant welfare (minimise unfavorable-outcome risk subject to a precision tolerance κ relative to the regression-adjusted benchmark).
- **Predictions.** Arm-specific LLM predictions of each participant's outcome, used as extra regression-adjustment covariates. *LEAP_f*: few-shot examples sampled from earlier participants in the same stratum and arm. *LEAP_r*: retrieval of similar participants plus external knowledge passages.
- **Stabilization.** Predictions are averaged over B repeatedly sampled example sets of size M; the U-statistic-like representation is what allows proofs of adjustment stability, allocation convergence, asymptotic normality and consistent variance estimation under regularity conditions.
- **Gain decomposition.** Four layers: LLM-enhanced (adjustment at fixed allocation), design-enhanced, few-shot-enhanced, RAG-enhanced. LLM-based adjustment is shown to be asymptotically at least as efficient as structured-covariate adjustment under the same allocation.
- **Simulation.** A synthetic population (18,106 records) generated with CTGAN from BRIGHTEN (a remote depression trial; iPST vs control) structured covariates and PCA-compressed text embeddings, with free text matched to a paraphrase bank. Outcome: end-of-study PHQ-9 (ATE 1.28). Comparators: difference in means (DM), regression adjustment on age (REG), REG + zero-shot Qwen3-8B (ZS), LEAP_f and LEAP_r (M = 3, B = 5, temperature 0.2; LEAP_r adds 11 one-sentence evidence passages). 200 replications of N = 1,000 in 100 stages of 10.

## 3. Impact — potential & realized

**Measured (simulation only).**
- *Objective I:* empirical SD of the ATE estimate fell from 0.2605 (REG) to 0.2284 (ZS), 0.2187 (LEAP_f) and 0.2051 (LEAP_r). Absolute bias < 0.05, SE close to SD, coverage near 95% (REG 92.5%, LEAP_f/LEAP_r 94.5%).
- *Variance reductions vs REG:* 26.41% (LEAP_f), 33.20% (LEAP_r). LEAP_r reached REG's final precision at about 635 participants (36.5% fewer).
- *Objective II:* Layer 1 precision gain 13.00%; Layers 2–4 reduced optimized unfavorable-outcome risk by 14.80% (LEAP_f) and 19.50% (LEAP_r). Observed unfavorable-outcome rates ≈ 0.113 (REG) vs 0.093 (LEAP_r), about 20 fewer per 1,000 participants including exploration.
- *Cost:* adding external knowledge to retrieval took about 205,000 extra input tokens per trial at N = 1,000.

**Potential.** A template for using LLM predictions in adaptive experiments without giving up valid inference. Future directions named: adaptively allocating LLM calls under compute limits, and selectively verifying gold-standard outcomes.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — LLM-as-covariate meets adaptive allocation, with theory for the feedback loop

Using foundation-model predictions as covariates in randomized analyses is now well established, and CARA is classical. The new part is letting predictions built from *earlier participants' outcomes* steer *later assignments* while keeping the inference valid. That is the same structure as an online experiment that uses accumulating data to adapt traffic, so the U-statistic trick should transfer. Caveats: the evidence is a single synthetic population with a modest true effect, the welfare objective barely changes precision, and REG adjusts only for age, which flatters the LLM layers. The cost/benefit of RAG (≈4 variance units for ~205k tokens per trial) is a nice honest touch.

### Similar / related work

- [**Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement**](2026-12-03-arxiv-forecast-information-ai-predictions-ab-tests.md) (in this bank) — combines AI forecasts with A/B estimates at the *portfolio* level; LEAP does it within one trial.
- [**Covariate-adaptive randomization using historical data and bootstrap-based inference**](2026-10-20-arxiv-covariate-adaptive-randomization-historical-data.md) (in this bank) — another way to bring outside information into allocation.
- [**Covariance-Calibrated Prediction-Powered Inference**](2026-10-16-arxiv-covariance-calibrated-prediction-powered-inference.md) (in this bank) — valid inference with model predictions in a non-adaptive setting.

### Jargon buster

- **CARA (covariate-adjusted response-adaptive randomization)** — allocation probabilities that change during the trial based on covariates and outcomes so far.
- **Regression adjustment** — adding prognostic covariates to the effect estimate to reduce variance without introducing bias under randomization.
- **Neyman allocation** — assigning more units to the arm with higher outcome variance to minimise the variance of the difference.
- **Few-shot in-context learning** — giving the LLM a handful of worked examples in the prompt.
- **RAG** — retrieving relevant examples or documents and adding them to the prompt.
- **U-statistic** — an average over all (or resampled) subsets of observations; its theory handles the dependence from shared examples.
