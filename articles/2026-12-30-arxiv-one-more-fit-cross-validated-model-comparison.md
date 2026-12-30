---
id: arxiv-one-more-fit-cross-validated-model-comparison
title: "One More Fit Can Eliminate Variance Overestimation in Cross-Validated Model Comparison"
source: "arXiv (cs.LG) — Luo, Cheng, Cremers & Meng (TU Munich)"
url: "https://arxiv.org/abs/2612.43100"
published: "2026-12"
added: "2026-12-30"
category: statistical-modeling
tags: [cross-validation, model-comparison, confidence-intervals, variance-estimation, undercoverage, algorithmic-stability, nested-cv, offline-evaluation]
novelty: 4
sourced_via: "full-text fetch"
---

# One More Fit Can Eliminate Variance Overestimation in Cross-Validated Model Comparison

**Source:** [arXiv (cs.LG) — Luo, Cheng, Cremers & Meng (TU Munich)](https://arxiv.org/abs/2612.43100) · Published 2026-12 · Added 2026-12-30
**Category:** Statistical Modeling · **Tags:** `cross-validation`, `model-comparison`, `confidence-intervals`, `variance-estimation`, `undercoverage`, `algorithmic-stability`, `nested-cv`, `offline-evaluation`

## TL;DR

Cross-validation is the standard way to say model A beats model B, and its usual error bars are too narrow. Across 28,800 trials on tabular data, intervals labelled 95% missed the truth 10.9% of the time. The authors train each model one extra time on a split that overlaps the others. That shows how much the scores depend on which data was used for training. Misses fell to 3.3%. A thorough alternative needs 2,850 fits per model where this needs 11.

## 1. Business context

- **The decision.** Teams choose models from cross-validation results. If the error bars are too short, they switch to a "better" model that is not.
- **Why the bars are wrong.** With ten folds, any two training sets share most of their data. Errors in different folds are therefore related, and the usual formula ignores this.
- **The dilemma.** Without extra training runs, one table of scores can come from a harmless case or a harmful one. A rule that is safe for both has to be very wide.

## 2. Technical details

**What the usual table cannot show.** The authors prove that any method using only the standard table, and never underestimating the variance on average, must overestimate it in some harmless cases. With ten folds of 200, the factor is at least about 4.5.

**OneFit**

- Before looking at the data, set aside one extra validation fold that overlaps all the original folds.
- Train each model once more without it.
- Some observations now have two scores from different training sets. Compare the two.
- If all scores in a cell move by the same amount, the shift is harmless and cancels. If they move unevenly, that spread is added to the variance.
- Build the interval with 2.05 standard errors instead of 1.96.

**A shortcut.** If the ordinary interval already includes zero, the extra fit cannot change the answer, so skip it. This saved 63% of the extra fits in the main benchmark.

**What the interval is about.** It covers the models actually fitted in this cross-validation, not the average over all datasets you might have drawn.

## 3. Impact — potential & realized

**Realized: 96 tabular settings, 28,800 trials (target miss rate 5%)**

| Method | Missed the truth | Correct calls | Wrong calls |
|---|---|---|---|
| Usual interval | 10.9% | 10,250 | 770 |
| OneFit | 3.3% | 8,569 | 70 |
| Fixed widening (×1.45 or ×1.5) | 3.1% | 8,853 | 134 |
| Guaranteed-safe widening, no extra fit | 1.8% | 8,447 | 31 |

- **Against the safe version.** Across seven other comparisons with ten folds, OneFit made 4,471 correct calls against 2,706.
- **Against nested cross-validation.** On stable flight-delay data it kept 88% as many detections (195 vs 222) with 11 fits per model instead of 2,850. Over all 14 settings it was 477 vs 629.
- **The metric matters.** On one task, scoring probabilities (Brier) instead of right-or-wrong raised correct calls from 818 to 1,388 out of 1,500.

**Limits stated by the authors**

- The variance guarantee holds on average. A 95% interval needs further conditions.
- Four of the 96 settings still missed too often.
- A fixed widening has no general guarantee, but it made more correct calls on the tabular suite.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — one cheap extra run answers a question the table cannot

**Why it scores a 4.** The problem has been known for decades, and the usual answers were "very wide" or "very expensive". Proving that the table alone is not enough, then fixing it with a single run, is a neat pairing.

**A free option is sitting in the same table.** Multiplying the usual error bar by about 1.5 did nearly as well on ordinary tabular tasks. It made more wrong calls, 134 against 70. If you cannot change your training pipeline this week, start there.

**Where I would be careful**

- *It covers one comparison.* Picking the best of twenty models needs a further correction.
- *It says nothing about data drift.* A tight interval on last year's data is still about last year's data.
- *Rows must be independent.* Repeated customers or time series need a different split.

**What to do on Monday.** Take the last model you promoted on cross-validation results. Multiply its error bar by 1.5. If the interval now includes zero, treat the win as unproven and run the extra fit.

### Similar / related work

- [**Cross-validation Inference for Comparing Procedures with Similar Predictive Performance**](2026-12-17-arxiv-cross-validation-inference-similar-procedures.md) (in this bank) — left open a question about unknown signal strength that this paper answers for one regression setting
- [**When Can You Ship on Offline Evals Alone?**](2026-12-03-spotify-when-can-you-ship-on-offline-evals-alone.md) (in this bank) — the step after winning offline

### Jargon buster

- **Cross-validation** — Splitting data into parts and testing each part with a model trained on the rest.
- **Fold** — One of those parts.
- **Miss rate (miscoverage)** — How often an interval fails to contain the true value.
- **Nested cross-validation** — Repeating cross-validation inside itself many times to get honest error bars.
- **Brier score** — The squared gap between a predicted probability and what happened.
