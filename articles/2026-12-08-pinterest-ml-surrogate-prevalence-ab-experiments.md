---
id: pinterest-ml-surrogate-prevalence-ab-experiments
title: "How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments"
source: "Pinterest Engineering Blog"
url: "https://medium.com/pinterest-engineering/how-pinterest-scales-safety-measurement-across-thousands-of-a-b-experiments-1d588b772f1e"
published: "2026-12"
added: "2026-12-08"
category: experimentation-causal
tags: [guardrail-metrics, prevalence, trust-and-safety, ml-surrogate, calibration, llm-labels, post-stratification, segment-analysis, ab-testing, pinterest]
novelty: 4
sourced_via: "full-text fetch"
---

# How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments

**Source:** [Pinterest Engineering Blog](https://medium.com/pinterest-engineering/how-pinterest-scales-safety-measurement-across-thousands-of-a-b-experiments-1d588b772f1e) · Published 2026-12 · Added 2026-12-08
**Category:** Experimentation & Causal Inference · **Tags:** `guardrail-metrics`, `prevalence`, `trust-and-safety`, `ml-surrogate`, `calibration`, `llm-labels`, `post-stratification`, `segment-analysis`, `ab-testing`, `pinterest`

## TL;DR

Pinterest's platform prevalence pipeline already LLM-labels a daily sample of impressions. This post reuses those labels to build a calibration table from ML model score bucket to prevalence. Any experiment arm, country or cohort then gets a prevalence estimate as Σ_b P(bucket b) × (that segment's impression share in bucket b), computed from impression logs with no new labels. Across about 300 audits, the surrogate's 95% CI covers the LLM-based reference estimate 92% of the time. The method now gives about 400 experiments a year a daily per-arm safety guardrail at the same labelling budget.

## 1. Business context

- **Scale of the question.** Pinterest runs tens of thousands of A/B tests a year. Around 400 of them (bad-content filtering, spacing, ranking changes) directly move the prevalence of policy categories such as Adult Content, Self-harm and Graphic Violence.
- **Prior state.** Per-arm prevalence needed a dedicated impression sample plus LLM labelling, which would mean "tens of millions of labels annually per policy". So only a small fraction of experiments got a one-shot read, often near the end. The rest relied on confirmed user reports, which can be underpowered.
- **Segments are the hard case.** The platform sample is sized for a global estimate. Split by country or cohort, it leaves thin slices whose daily reads "swing substantially".
- **The bet.** Make one labelling investment, the existing daily batch prevalence pipeline (millions of AI labels per week), serve every experiment and segment.

## 2. Technical details

- **Calibrate once.** Divide an auxiliary ML model's scores into n bins and estimate the bucket-level prevalence P_{k,b} = P(Z_k = 1 | m_k ∈ b) from the existing LLM labels, where Z_k is the policy-k label.
- **Reuse everywhere.** For any segment S, compute the impression share per bucket c_{k,b}(S) = P(m_k ∈ b | impressions ∈ S) from logs. The estimate is P_k(S) ≈ Σ_b P_{k,b} · c_{k,b}(S). In effect this is post-stratification on the model score, and it assumes the score→prevalence calibration is shared across segments.
- **Offline calibration pipeline.** Refreshes P_{k,b} daily from the platform pipeline's labelled stream, which samples by ML score × impressions and so oversamples the high-score tail. No new samples are drawn.
- **Online per-experiment pipeline.** Daily, for every qualified experiment: join assignments with impression logs, attach model scores, compute each arm's bucket mix, apply the latest calibration and output per-arm prevalence with a 95% CI. Results land in a single deterministic SQL metric read by the experiment dashboard.
- **Decision read.** The treatment-minus-control delta Δ(d) over a trailing window, plus a sign-test style approximation p ≈ 2·min(P(Δ(d) > 0), 1 − P(Δ(d) > 0)) over day-level deltas.
- **Bucketing.** Equal-width buckets ([0, 0.1], …, (0.9, 1.0]) for now. Quantile or adaptive buckets are listed as future work to improve calibration in the high-score tail.

## 3. Impact — potential & realized

**Realized (reported by the source).**

On per-country prevalence for one Trust & Safety category across the six highest-engagement countries over 30 days, the surrogate and LLM-based estimates' 95% CIs overlapped in 100% of country-day cells, and the surrogate series is smoother with tighter CIs. Across about 300 audits on live experiments and daily platform checks, the surrogate CI covered the LLM-based point estimate in 92% of evaluations, and the two CIs overlapped in 96%. Coverage grew to more than 400 relevant experiments per year across all deployed policies at the same labelling budget, moving from one read per arm to a daily read per arm, which "substantially reduces measurement variance" (no variance figure given).

**Potential.** Safety and brand-quality prevalence becomes a standard launch guardrail alongside engagement metrics. Per-country and per-cohort reads become usable, and relative shifts of 2–5% (which the post says many real changes produce) become detectable by aggregating daily deltas. The "calibrate once, reuse everywhere" pattern extends to more categories and surfaces.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Post-stratification on a model score, turned into a cheap guardrail metric

The statistics are classical: stratify on a cheap proxy, estimate stratum means from a labelled sample, and reweight by each segment's stratum mix. The contribution is seeing that a platform-level labelling budget can underwrite thousands of experiment reads, plus the validation, where coverage of 92% against a nominal 95% is reported honestly. The key assumption, which the post does not stress, is that P(violation | score bucket) is the same in treatment and control and across countries. A treatment that changes *which* content lands in a bucket without moving its score (say, a ranking change that surfaces a different violation mix at the same score) would bias Δ. The daily sign-test also treats days as independent. Teams with any LLM- or human-labelled monitoring sample should copy this, but they should also audit the calibration *per arm*, not only per country.

### Similar / related work

- [**Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement**](2026-12-03-arxiv-forecast-information-ai-predictions-ab-tests.md) (in this bank) — the formal version of using cheap AI predictions plus a labelled subset to measure experiment outcomes.
- [**Design-Based Inference with AI Predictions**](2026-12-01-arxiv-design-based-inference-ai-predictions.md) (in this bank) — design-based guarantees for estimators that mix model predictions with gold labels.
- [**Prediction-Powered Inference (Angelopoulos et al.)**](https://arxiv.org/abs/2301.09633) — the debiasing framework that would turn Pinterest's calibrated surrogate into an estimator valid without assuming the calibration transfers.

### Jargon buster

- **Prevalence** — The share of impressions that are policy-violating (or sensitive or off-brand) for a given policy.
- **ML surrogate** — A cheap signal available everywhere (here, a classifier score) used in place of an expensive label, after calibrating it to the label.
- **Post-stratification** — Estimate the outcome within strata, then reweight by the target population's stratum shares. Here the strata are score buckets.
- **Guardrail metric** — A metric an experiment must not harm (safety, latency) even if it is not the metric being optimised.
- **Sign test** — A nonparametric test of whether positive and negative daily deltas are equally likely.
