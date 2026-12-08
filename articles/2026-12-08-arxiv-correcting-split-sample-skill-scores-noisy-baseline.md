---
id: arxiv-correcting-split-sample-skill-scores-noisy-baseline
title: "Correcting Split-Sample Skill Scores for a Noisy Baseline"
source: "arXiv (cs.LG / stat.ME)"
url: "https://arxiv.org/abs/2612.06889"
published: "2026-12"
added: "2026-12-08"
category: statistical-modeling
tags: [skill-scores, out-of-sample-r2, measurement-error, disattenuation, cross-validation, leave-one-out, nadeau-bengio, benchmarking, perturb-seq, fmri]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.ME listing (backlog stub)"
---

# Correcting Split-Sample Skill Scores for a Noisy Baseline

**Source:** [arXiv (cs.LG / stat.ME)](https://arxiv.org/abs/2612.06889) · Published 2026-12 · Added 2026-12-08
**Category:** Statistical Modeling · **Tags:** `skill-scores`, `out-of-sample-r2`, `measurement-error`, `disattenuation`, `cross-validation`, `leave-one-out`, `nadeau-bengio`, `benchmarking`, `perturb-seq`, `fmri`

## TL;DR

When a prediction is scored by its improvement over a baseline that is itself an average of noisy training data, split-sample scoring removes the test noise but not the *baseline's* noise. The score then measures skill over a noisy baseline, and simple training-only shrinkage can score above zero. The paper corrects the level with classical disattenuation, R* = 1 − (1 − R)/(1 − q), with the noise share q estimated from independent training splits. It adds a shared-reference covariance term, a nested interval for leave-one-context-out with few contexts, and a reporting principle: base decisions on contrasts with pre-specified training-only comparators.

## 1. Business context

- **Where it bites.** Skill scores are common in forecasting (MSE skill score), regression (out-of-sample R² against a training mean) and ML benchmarks. The motivating case is few-shot transfer in single-cell perturbation screens, where the "mean of training lines" baseline averages only 2–4 noisy lines and is famously hard to beat.
- **The symptom.** On four CRISPRi Perturb-seq lines, four training-only shrinkages of the baseline, which cannot have learned anything about the new context, scored 0.07–0.14 over the measured mean. In fMRI (Natural Scenes Dataset), about half of the baseline's item-specific yardstick was noise. With four subjects every predictor scored 0.25–0.37 over the measured group mean, and none scored above the noise-free group mean.
- **Practical stake.** Benchmarks can declare a model "better than baseline" purely because the baseline is noisy.

## 2. Technical details

- **Diagnosis.** Split-sample inner products remove noise that differs between test halves, but baseline noise ε (m = m* + ε) is shared by both halves and stays in. Exactly, R = q_eff + (1 − q_eff)·R*, so the gap R − R* = q_eff·(1 − R*) (Props. 2–3). Within a context R* is an increasing affine function of R, so the correction never reorders predictors.
- **Correction.** R* = 1 − (1 − R)/(1 − q). This is method-of-moments disattenuation (Spearman, Fuller) applied on the reference side, with the noise energy estimated by cross-validated inner products across training halves.
- **Shared-reference covariance.** Every context scored against the same training data shares the error in q̂. The paper gives its exact covariance, including under leave-one-context-out (Prop. 4), and a plug-in V̂q. It proves that, with one shared training set and Gaussian context effects, adding a term at least this large does not lower first-order coverage. That the plug-in is large enough rests on simulation.
- **Nested interval for few contexts.** Folds share training data, so the usual interval is too narrow. The dependence starts at the pairwise interaction between held-out and training contexts, estimated from refits that leave out *pairs* of contexts. The bias of that pair term can have either sign.
- **Reporting principle.** Decide on contrasts with pre-specified training-only comparators, whose sign per context needs no q̂. Report R* and q̂ for the level.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Simulation, exchangeable contexts.** The nested interval covered 0.93–0.97 with 4–10 contexts, versus 0.87–0.91 for the usual interval. It under-covered (0.88–0.89 with 7 and 10 contexts) for a panel-rescaled baseline against a comparator selected on the same folds.
- **Versus Nadeau–Bengio.** That correction, which needs no refits, covered comparably from seven contexts. The nested interval was narrower there (1.2–1.3x vs 1.5x the usual width) but wider with study-clustered contexts.
- **Real cell lines.** On subsets of 4 and 8 of 43 lines it covered 0.98 and 0.95 for a plug-in target.
- **Where no interval works.** None of the intervals is justified for a new-study target under leave-one-out. With study-clustered contexts, the leave-one-out mean was biased upward by 0.19–0.59.
- **Downsampling check.** Downsampling the reference raised R by 0.35–0.45 for fixed predictions but moved R* by at most 0.008.

**Potential.** A cheap audit for any benchmark whose baseline is an average of few noisy replicates. Report R* alongside R, and always include a training-only shrinkage comparator. The paper is explicitly limited to targets like the analysed contexts, and it needs both test halves of every scored item.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Old disattenuation, aimed at a blind spot in modern benchmark scoring

The correction itself is a century old, and the author says so. The value is in the diagnosis: "split-sample scoring is noise-free" is only true on the target side. A noisy *baseline* inflates every model's skill. It also gives a concrete defence (training-only shrinkage comparators) that any team running offline model comparisons can adopt today, whether or not they estimate q. The inference machinery is careful but heavy and leans on simulation, and the author notes substantial LLM assistance in the derivations and code (code is promised for a later version). The DS lesson pairs naturally with yesterday's "average first, then normalise": check what your baseline-relative score is actually measuring before you trust it.

### Similar / related work

- [**Average first, then normalise: Pitfalls of relative scores in forecast evaluation**](2026-12-07-arxiv-average-first-then-normalise-relative-scores-forecast-evaluation.md) (in this bank) — a different flaw in baseline-relative scores: how ratios are aggregated, rather than noise in the baseline.
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — what benchmark comparisons can and cannot resolve.
- **Nadeau & Bengio (2003), Inference for the generalization error** — the classic correction for the shared-training-data dependence between cross-validation folds, used here as the comparator.

### Jargon buster

- **Skill score** — 1 − (model error / baseline error). Positive means better than the baseline.
- **Split-sample scoring** — Estimating errors from two independent halves of the test data so the target's own noise cancels.
- **Disattenuation** — Correcting a statistic for the dilution caused by measurement noise, here in the reference rather than the predictor.
- **Leave-one-context-out** — Cross-validation that holds out a whole context (cell line, subject) at a time. Folds share training data, so naive intervals are too narrow.
- **Training-only comparator** — A baseline rule fitted only on training data (e.g. shrinkage of the mean). Beating it is the honest test.
