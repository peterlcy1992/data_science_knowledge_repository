---
id: amazon-chronos-3-text-steered-forecasting
title: "Introducing Chronos-3: Steering forecasts with natural language"
source: "Amazon Science"
url: "https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language"
published: "2026-12"
added: "2026-12-08"
category: forecasting-timeseries
tags: [time-series-foundation-model, zero-shot-forecasting, text-conditioned-forecasting, synthetic-data, probabilistic-forecasting, temporal-aggregation, fev-bench, gift-eval, open-weights, amazon]
novelty: 4
sourced_via: "full-text fetch"
---

# Introducing Chronos-3: Steering forecasts with natural language

**Source:** [Amazon Science](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language) · Published 2026-12 · Added 2026-12-08
**Category:** Forecasting & Time Series · **Tags:** `time-series-foundation-model`, `zero-shot-forecasting`, `text-conditioned-forecasting`, `synthetic-data`, `probabilistic-forecasting`, `temporal-aggregation`, `fev-bench`, `gift-eval`, `open-weights`, `amazon`

## TL;DR

Chronos-3 is Amazon's new open-weights (Apache 2.0) time-series foundation model. It can be *steered* with text. An LLM translates free-form context ("Monday is Easter Monday…") into a restricted template vocabulary, a frozen Qwen3-Embedding-0.6B encoder turns that into prefix tokens, and the model was trained on synthetic series whose injected events are described by templates that are "accurate by construction". On the new fev-text benchmark, text context cuts forecast error by about 30% on average. A new aggregation layer forecasts totals, maxima and minima over a horizon directly. Chronos-3 (Large) ranks first on fev-bench, GIFT-Eval and TIME.

## 1. Business context

- **Adoption.** The Chronos family has been downloaded more than 1.3 billion times from Hugging Face. Chronos-2 (a year ago) added zero-shot multivariate and covariate-informed forecasting.
- **The gap.** Much useful context isn't numerical: holidays, policy changes, event announcements, vendor communications, deployment notes. Users must hand-engineer covariates, and some context cannot be turned into a covariate at all.
- **Period questions.** Planners ask "how many units next week?" or "tomorrow's peak load?", but most TSFMs forecast each step separately and those forecasts can't simply be summed. The post's example: an item selling about one unit a week on an unpredictable day has a per-day mode of 0, so summed daily modes give 0 for a week whose most likely total is 1.

## 2. Technical details

- **Architecture.** A text encoder (frozen Qwen3-Embedding-0.6B) converts templated statements into prefix tokens added before the time-series tokens. Binary event markers flag the time steps a statement refers to.
- **Training data.** Large text-annotated time-series corpora don't exist publicly, so synthetic generators inject spikes, level shifts and trends and describe each event with text templates. Because the text is derived from the generator's own event record, it is "true by construction".
- **Restricted vocabulary + LLM translator.** The templates form a domain-agnostic vocabulary. At inference an LLM (the post evaluates Opus 5.5 and Haiku 5.5) translates domain context into it.
- **Aggregation layer.** Natively forecasts the total, maximum or minimum over any number of steps, with uncertainty.
- **Sizes.** Tiny, Mini, Small, Base and Large.
- **Evaluation setup.** fev-text, a new benchmark of real and simulated scenarios with text context in seven families (e.g. planned events, capacity changes, irrelevant text that should be ignored). Timing is the mean end-to-end time per forecast across 515 forecasts from 44 tasks. Skill scores are relative to quantile loss.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Text helps.** About 30% average forecast-error reduction on fev-text from using the context.
- **Showcase cases.** 53% error cut on the Austrian Easter-Monday load (ENTSO-E). 79% on a simulated supermarket soft opening. 92% on a simulated cloud traffic handover.
- **Versus LLM baselines on fev-text.** Chronos-3 (Base) with Opus 5.5 as translator scored 59.1, against Opus 5.5 revising the forecast at 62.1 and Opus 5.5 forecasting directly at 61.7. It was about 12x faster (<10 s vs about 100 s per forecast) and about 98% cheaper ($27 vs about $1,120 per 1,000 forecasts at Bedrock on-demand pricing, December 2026). With Haiku 5.5, Chronos-3 was 32–33x faster than Haiku revising or forecasting directly, and more accurate.
- **Leaderboards.** Large ranks first on fev-bench, GIFT-Eval and TIME. Base beats Chronos-2 on 90% of benchmark tasks, and even Tiny beats Chronos-2.
- **Aggregation.** Up to 30% lower error on fev-bench than naively combining per-step forecasts.

**Potential.** Planners and analysts can feed operational notes (openings, migrations, promotions) straight into a probabilistic forecast without building covariates, and get coherent period totals and peaks. The template-vocabulary design also gives an audit trail of exactly what the model was told.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Text-steered forecasting done with a clever synthetic-data trick, though it needs independent checks

The idea worth copying is the restricted vocabulary. Instead of hoping a model learns to read arbitrary prose, Amazon trains on synthetic events described by templates and lets an LLM do the translation. That keeps the forecaster's text inputs small and checkable. The aggregation layer addresses a real practitioner pain that is underrated. Caveats: fev-text is Amazon's own benchmark, the three headline cases are partly simulated and chosen to show off steering, and the full-LLM baselines still score 2–3 points higher, so the win is on cost and latency rather than accuracy. Users should test the "irrelevant text" family on their own data. A translator that turns noise into a level shift is a new failure mode, and leaderboard ranks should be read with the resolution caveats from recent leaderboard work.

### Similar / related work

- [**t0: A Time-Series Foundation Model for Forecasting with Context**](2026-10-13-arxiv-t0-time-series-foundation-model-context.md) (in this bank) — another context-conditioned TSFM; compare how text or context enters the model.
- [**TimesFM-3: A Zero-Shot Foundation Model for Multivariate Forecasting**](2026-09-03-google-timesfm3-multivariate-forecasting.md) (in this bank) — Google's competing zero-shot TSFM release.
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — how much "#1 on fev-bench/GIFT-Eval" can actually tell you.

### Jargon buster

- **Time-series foundation model (TSFM)** — A model pretrained on many series that forecasts new series zero-shot, without task-specific training.
- **Skill score (quantile loss)** — Improvement in probabilistic forecast loss relative to a baseline. Higher is better.
- **Prefix tokens** — Extra input tokens placed before the series tokens, here carrying the encoded text context.
- **Restricted vocabulary** — A fixed set of template statements the model was trained on. An LLM maps free text into it.
- **Temporal aggregation** — Forecasting a quantity over a period (sum, max, min) instead of per step. Per-step quantiles do not add up.
