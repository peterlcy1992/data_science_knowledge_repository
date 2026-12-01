---
id: arxiv-synthetic-participants-behavioral-rcts-fine-tuned-llms
title: "Synthetic Participants for Real Interventions: The Limits of Augmenting Behavioral RCTs with Fine-Tuned LLMs"
source: "University of Oxford / University of Florence (arXiv econ.EM)"
url: "https://arxiv.org/abs/2611.38608"
published: "2026-11"
added: "2026-12-01"
category: experimentation-causal
tags: [synthetic-participants, llm-simulation, randomized-controlled-trials, fine-tuning, pilot-studies, prediction-powered-inference, predict-then-debias, vaccination, preregistration, field-experiments]
novelty: 4
sourced_via: "full-text fetch"
---

# Synthetic Participants for Real Interventions: The Limits of Augmenting Behavioral RCTs with Fine-Tuned LLMs

**Source:** [University of Oxford / University of Florence (arXiv econ.EM)](https://arxiv.org/abs/2611.38608) · Published 2026-11 · Added 2026-12-01
**Category:** Experimentation & Causal Inference · **Tags:** `synthetic-participants`, `llm-simulation`, `randomized-controlled-trials`, `fine-tuning`, `pilot-studies`, `prediction-powered-inference`, `predict-then-debias`, `vaccination`, `preregistration`, `field-experiments`

## TL;DR

A preregistered test of whether LLMs, used as released or fine-tuned on trial-specific data, can stand in for participants in two real COVID-19 vaccination field trials (rural Ghana, Sweden). Released and corpus-tuned models misestimated arm vaccination rates by up to 75 pp, and their treatment effects varied erratically in sign and size. Fine-tuning on a pilot brought rates within sampling error, but the synthetic effects just copied the pilot's own contrasts, and their errors were indistinguishable from forecasts using no model at all (the pilot's estimate, or zero effect). Only in Sweden, where attitude items were recorded, did pilot-tuned predictions raise precision (up to 15%), and a logistic regression on the same four items did nearly as well.

## 1. Business context

RCTs are costly and slow. LLM "synthetic participants" promise to forecast arm outcomes before a trial (for power analysis, instrument design, hypothesis screening) and to sharpen estimates afterwards when combined with a small human sample. Existing evidence is mixed and mostly comes from online, text-based experiments with attitudinal outcomes, or from correlations pooled across many studies. Batistoni, Beretta, Low, Niccoli and Duch take the experimentalist's narrower question: can predictions be trusted for *this* intervention, population and behavioural outcome, using data an experimentalist could plausibly get?

## 2. Technical details

- **Trials.** Cluster-randomized trial in rural Ghana and individually randomized trial in Sweden, both with vaccination verified in administrative records. Interventions range from informational nudges to cash incentives.
- **Models.** GPT-4o (released only) and four open-weight models: OLMo 2 7B/32B and Qwen3 8B/32B. 34 combinations of trial, model and protocol.
- **Training protocols.** T0 released; T1 fine-tuned on a curated corpus of related trials and surveys; T2 fine-tuned on a pilot (20% of the trial's units); T3 corpus then pilot. The authors map these to trial-methodology counterparts: historical controls, internal pilots, and prognostic-score adjustment.
- **Split.** Pilot 20%, labeled 20%, held-out 60%. One standardized prompt per participant (setting, participant profile, assigned treatment) returns a vaccination probability.
- **Four evaluation dimensions.** D1 recovery of held-out treatment effects; D2 within-arm outcome distributions; D3 individual prediction accuracy; D4 precision gain from **Predict-Then-Debias** (PTD) inference, a PPI variant handling cluster randomization.
- **Benchmark contrasts.** Eight effects re-estimated on the held-out sample: five in Sweden (SEK 200 payment +4.7 pp, OR 1.32, 95% CI 1.05–1.64; four others −2.1 to +0.8 pp) and three in Ghana (low cash incentive +13.3 pp, OR 2.06, CI 1.02–4.19; high incentive +11.2 pp; health message −3.2 pp). Only the payment and the low cash incentive are statistically distinguishable from zero.
- Models, corpus, prompts, hyperparameters and metrics were preregistered; deviations and exploratory analyses are flagged.

## 3. Impact — potential & realized

**Measured.**
- **Without pilot data (T0, T1):** arm vaccination rates off by up to 75 pp; treatment effects vary widely in sign and size across model families, sizes and trials.
- **With pilot data (T2, T3):** rates fall within sampling error of observed rates, but inherit the pilot's sampling error. Synthetic effects follow the pilot's contrasts: closely in Sweden, and in Ghana as a heavily damped copy reproduced in the pilot's villages and barely carried to others. Across all eight contrasts, pilot-tuned errors lie within the range that sampling noise in the human benchmark produces by itself, and so do the errors of two no-model forecasts (the pilot's own estimate and a zero-effect forecast).
- **Precision (D4):** gains only where the participant profile carries information beyond the covariates already used. In Sweden, four vaccine-attitude items give gains equivalent to up to 15% more labeled participants; a logistic regression on those items comes within 3 pp of the best model's gain in every arm.

**Conclusion (authors):** "Models trained on quantitative data can thus reproduce observed outcomes without learning how interventions change them."

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — The most careful negative result yet on synthetic participants for behavioural field trials

Its strength is the design: real behavioural outcomes verified in records, two very different populations, preregistration, and, crucially, no-model baselines. Showing that pilot-tuned models match the "pilot estimate" and "zero effect" forecasts is the comparison most LLM-simulation papers omit. For product experimenters the lesson transfers directly: an LLM fine-tuned on your past tests may reproduce baseline rates while adding nothing about a *new* treatment's effect, and any precision gain should be benchmarked against a plain regression on the same inputs. The scope is two trials and one outcome type, so it does not rule out gains in text-heavy settings where the treatment itself is language.

### Similar / related work

- [**What Does Matching a Human Intervention Effect Establish? Benchmark Checks for LLM Simulations**](2026-11-23-arxiv-benchmark-checks-llm-simulations-zero-reference.md) (in this bank). Shows a zero-effect reference often passes equivalence tests; this paper finds the same no-model baselines match fine-tuned models in the field.
- [**Partial pooling beats synthetic respondents as estimators, not as covariates: a preregistered small-sample tournament**](2026-11-13-arxiv-partial-pooling-vs-synthetic-respondents-small-area.md) (in this bank). Another preregistered test where simple statistical baselines rival LLM respondents.
- [**Design-Based Inference with AI Predictions**](2026-12-01-arxiv-design-based-inference-ai-predictions.md) (in this bank). The PPI machinery used for D4; that paper reports larger gains on a different RCT with outcomes the model may have seen.

### Jargon buster

- **Synthetic participant** — an LLM prompted with a person's profile and treatment to predict their response.
- **Pilot sample** — a small early slice of a trial; its effect estimates are known to be too noisy even for power calculations.
- **Predict-Then-Debias (PTD)** — a prediction-powered inference method: use predictions for everyone, then correct their bias with the labeled subset; this version handles cluster randomization.
- **Cluster randomization** — whole groups (here villages) are assigned to treatment, not individuals.
