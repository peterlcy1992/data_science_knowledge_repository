---
id: arxiv-forecast-information-ai-predictions-ab-tests
title: "Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement"
source: "Amazon & UC Berkeley (arXiv econ.EM)"
url: "https://arxiv.org/abs/2612.02894"
published: "2026-12"
added: "2026-12-03"
category: experimentation-causal
tags: [a-b-testing, llm-forecasts, best-linear-predictor, shrinkage, measurement-error, surrogate-evaluation, decision-making, in-context-learning, amazon]
novelty: 4
sourced_via: "full-text fetch"
---

# Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement

**Source:** [Amazon & UC Berkeley (arXiv econ.EM)](https://arxiv.org/abs/2612.02894) · Published 2026-12 · Added 2026-12-03
**Category:** Experimentation & Causal Inference · **Tags:** `a-b-testing`, `llm-forecasts`, `best-linear-predictor`, `shrinkage`, `measurement-error`, `surrogate-evaluation`, `decision-making`, `in-context-learning`, `amazon`

## TL;DR

Kessler (Amazon) and Taubinsky (UC Berkeley, as an Amazon Scholar) define **forecast information**: the share of variation in a forecast that comes from the true effects. They show it is a sufficient statistic for the value of the forecast in prediction and, under joint normality, in launch decisions. It can be estimated as Corr(A/B estimate, forecast)² divided by the A/B estimates' signal-to-noise ratio. Applied to LLM forecasts of 1,543 Amazon product changes, forecast information ranges from 0.15 to 0.43. Combining the best forecasts with A/B estimates is worth as much as a 38% (prediction) or 37% (decisions) larger sample in every test. The forecasts match the A/B sign only about half the time.

## 1. Business context

A/B tests, conjoint studies and quasi-experiments are slow, costly and still noisy. Firms increasingly ask human experts, ML models or agentic AI to forecast the value of product changes. The open question is how to judge and combine such forecasts under explicit assumptions. The paper argues that common quality checks mislead. **Unbiasedness** is neither necessary nor sufficient: a forecast that always doubles the true effect still ranks changes perfectly. **Matching the empirical estimate** penalises even a perfect forecast when the A/B estimates are noisy. **Sign agreement** gives as much weight to near-zero effects as to large ones.

## 2. Technical details

- **Model.** For each change i, the firm sees an empirical estimate Δ̂ᵢ (variance τᵢ²) and a forecast Δ̂ᵢA as independent signals of a true value Δᵢ. Forecasts may carry **level** and **scale** bias, via a linear projection with α₀, α₁.
- **Forecast information** ρ_A is the R² of the forecast regressed on the true values. It does not depend on level bias and is not confounded by A/B noise. The analogue for the A/B estimates is ρ_D = σ²/Var(Δ̂ᵢ).
- **Results.** The best linear predictor (BLP) of Δᵢ is derived using the forecast alone and combined with Δ̂ᵢ. Linear predictors are robustly optimal given only first and second moments. ρ_A is a sufficient statistic for the MSE reduction. Under joint normality it is also sufficient for the value of launch decisions, with higher ρ_A always better. More generally, a forecast that equals a higher-information forecast plus independent noise is weakly worse for decisions.
- **Estimation (eq. 31).** ρ_A = Corr(Δ̂ᵢ, Δ̂ᵢA)² / ρ_D, a consistent plug-in estimator. The authors note this grounds measurement-error-adjusted correlations used elsewhere, including Ashokkumar et al. (2026) and the trial-level surrogacy measure of Schultzberg (2026). Debiasing and weighting new forecasts requires (α₀, α₁, σ_A², σ²) to be stable between the historical and new changes.
- **Application.** 1,898 changes from 1,383 Amazon retail A/B tests (Jan–Aug 2026), outcome = % impact on a primary revenue metric. Text descriptions were written before the tests. Two unnamed off-the-shelf LLMs ("lower-" and "higher-capability") forecast each change, with and without 100 in-context examples of other changes plus their A/B results. Each forecast is the mean of five samples. After removing in-context-example tests and low-quality descriptions, 1,543 changes from 1,155 tests remain. Uncertainty comes from a Bayesian bootstrap (2,000 reps) clustered by test. Launch rule: launch if the BLP exceeds a threshold calibrated to launch 20% of changes.

## 3. Impact — potential & realized

**Measured (Amazon A/B corpus).**
- **Forecast information:** lower model 0.15 → 0.38 with examples; higher model 0.41 → 0.43. Examples and capability act as **substitutes**: a small example set closes most of the gap between models. Forecasts cite a specific historical change in 6.0–8.1% of with-example cases.
- **Value:** MSE of the BLP falls 5.8–19.5%, equivalent to a **9.5–38.4%** larger sample in every test. Expected net launch value rises 0.6–2.0%, equivalent to **8.7–37.1%** more sample. Results are robust at 10% and 30% launch rates.
- **Bias:** forecasts are informative but attenuated (α₁ < 1), not unbiased estimates.
- **Concentration:** the top 5% of changes account for 97–98% of the forecast/A/B correlation and about 90% of the variance in true impacts. Spearman correlations are only 0.05–0.10. Confidence intervals on ρ_A are wide (e.g. 0.43 [0.05, 0.77]).
- **Placebo:** shuffling descriptions across changes drives ρ_A to zero.
- **Sign agreement:** about 50%, illustrating why sign-based metrics understate value when true effects are widely dispersed.
- High-quality descriptions roughly double point estimates of ρ_A, though the difference is mostly not significant.

**Potential.** A principled way to compare forecasting methods (models, prompts, human experts) and to shrink A/B estimates toward debiased AI forecasts, giving more precise launch decisions without longer tests. Results are reported in relative terms for confidentiality.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Gives the "can LLMs predict A/B tests?" debate the right metric, plus a real corpus

The statistics are classical: BLP shrinkage, signal-to-noise, Kelley-style reliability. The value is in the reframing. Stop asking whether AI forecasts are unbiased or match the sign, and measure the information they carry, corrected for A/B noise. Then use them as a prior, not a replacement. The 1,500-test Amazon corpus with a placebo check is unusually convincing evidence. The finding that in-context examples substitute for model capability is directly actionable. Caveats: almost all the signal sits in the top 5% of changes, so ρ_A is imprecise, and the stability assumption needed to reuse α̂ and ρ̂_A will be tested as models and example sets change. This pairs naturally with Spotify's same-week post: same corrected R², opposite emphasis (Amazon on gains from combining, Spotify on the risk of skipping the test).

### Similar / related work

- [**When Can You Ship on Offline Evals Alone?**](2026-12-03-spotify-when-can-you-ship-on-offline-evals-alone.md) (in this bank). Spotify's decision-gate view of the same measurement-error-corrected surrogacy. This paper cites the accompanying Schultzberg (2026) work.
- [**Design-Based Inference with AI Predictions**](2026-12-01-arxiv-design-based-inference-ai-predictions.md) (in this bank). Another framework for combining AI predictions with randomized data while keeping valid inference.
- [**Partial pooling beats synthetic respondents as estimators, not as covariates: a preregistered small-sample tournament**](2026-11-13-arxiv-partial-pooling-vs-synthetic-respondents-small-area.md) (in this bank). Related evidence on when LLM outputs help as auxiliary information rather than as substitutes for data.

### Jargon buster

- **Forecast information (ρ_A)** — fraction of a forecast's cross-change variance explained by the true effects; 1 means perfectly informative up to a linear rescaling.
- **Signal-to-noise ratio (ρ_D)** — share of the variance in A/B estimates that is true-effect variance rather than sampling noise.
- **Best linear predictor (BLP)** — the minimum-MSE linear combination of the available signals; here it shrinks noisy A/B estimates toward a debiased forecast.
- **Equivalent sample-size increase** — how much bigger every A/B test would need to be to match the gain from adding the forecast.
- **Bayesian bootstrap** — resampling by random Dirichlet weights instead of drawing with replacement.
