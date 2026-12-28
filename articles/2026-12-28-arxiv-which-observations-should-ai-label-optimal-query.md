---
id: arxiv-which-observations-should-ai-label-optimal-query
title: "Which Observations Should AI Label? Optimal Query Strategy for Optimal Statistical Inference"
source: "arXiv (stat.ME) — Shan, Dai & Zhao (Wisconsin–Madison, National Cheng-Kung University)"
url: "https://arxiv.org/abs/2612.39758"
published: "2026-12"
added: "2026-12-28"
category: statistical-modeling
tags: [prediction-powered-inference, synthetic-labels, semi-supervised-inference, active-sampling, semiparametric-efficiency, llm-annotation, sample-allocation, cross-fitting]
novelty: 4
sourced_via: "full-text fetch"
---

# Which Observations Should AI Label? Optimal Query Strategy for Optimal Statistical Inference

**Source:** [arXiv (stat.ME) — Shan, Dai & Zhao (Wisconsin–Madison, National Cheng-Kung University)](https://arxiv.org/abs/2612.39758) · Published 2026-12 · Added 2026-12-28
**Category:** Statistical Modeling · **Tags:** `prediction-powered-inference`, `synthetic-labels`, `semi-supervised-inference`, `active-sampling`, `semiparametric-efficiency`, `llm-annotation`, `sample-allocation`, `cross-fitting`

> Reading note: written from the main text; the proofs in the appendix were not checked.

## TL;DR

You have a few human-labeled records, a huge unlabeled pool, and an AI that can label the rest for a price. Which ones should it label? This paper derives the best answer: spend the budget where the AI's label tells you most about the number you are estimating, and skip the rest. You can work this out from the labeled data before paying for any AI labels on the pool. In a tree-cover study, labeling 0.1% of the pool cut the main standard error from 4.52 to 2.07. Labeling everything would only have reached 1.80.

## 1. Business context

- **The cost.** AI labels are cheap one at a time, not by the million. One pathology study cited needed about 5,000 GPU-hours to label its slides.
- **The common setup.** A small human-checked sample, a large pool with only basic columns, and an AI that must read a long document, image or video.
- **What existing methods assume.** Prediction-powered inference corrects AI labels with a small human sample. It typically assumes the AI has already labeled everything.
- **The two questions.** Which records should the AI label, and how many are enough?

## 2. Technical details

**Step 1: combine the data safely.** Start from the human-labeled estimate. Then adjust it using two differences that should average zero: basic columns in the labeled sample versus the pool, and AI labels in the labeled sample versus the queried part of the pool. In large samples the result is no less precise than using human labels alone, even if the AI is biased.

**Step 2: choose what to label.** The human-labeled records are all AI-labeled too. For the pool, each record gets a *signal*: how much the AI's label, beyond the basic columns, would reduce the variance of the target. The rule is called *water-filling*:

- records below a signal threshold get no AI label
- above it, the chance of being labeled rises with the signal
- the budget sets the threshold

**Step 3: learn it before spending.** The signal is estimated from the labeled sample with cross-fitting, so only the chosen records ever need to be fetched or processed.

**How much is enough.** Gains always shrink as the budget grows. The paper gives a formula for the share of the full benefit recovered at each budget, and a procedure to pick a budget in advance. In its illustration, with moderately uneven signals, labeling 1.5 pool records per human-labeled record recovers 80% of the gain.

## 3. Impact — potential & realized

**Realized: simulation** (1,000 human labels, pool of 100,000; spread of the slope estimate relative to human labels only, lower is better)

| Approach | Pool labeled by AI | Relative spread |
|---|---|---|
| Human labels only | 0% | 1.00 |
| Plus basic columns | 0% | 0.86 |
| Random 1% | 1% | 0.66 |
| Optimal 1% | 1% | **0.37** |
| Optimal 9% | 9% | 0.29 |
| Everything | 100% | 0.26 |

- To recover 90% of the full gain, random selection needed about nine times as many AI labels.
- Coverage of 95% intervals ranged from 92.1% to 95.8%. The optimal 1% gave 94.9%.

**Realized: tree cover in the US** (983 hand-labeled pixels, pool of 983,238). Standard error for the climate (aridity) coefficient:

| Pool labeled | 0% | 0.1% | 0.5% | 2% | 100% |
|---|---|---|---|---|---|
| Standard error | 4.52 | 2.07 | 1.89 | 1.82 | 1.80 |

The AI labels already existed here. The authors hid them until "queried" to test the method.

**Conditions.** The guarantees are large-sample results. They assume the labeled sample and the pool come from the same population, and that the pool is much larger.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — asks the budget question most AI-labeling work skips, and gives a usable answer

**Why it matters.** The usual reflex is to run the model on every row. This says that, for estimating a specific number, most of those calls buy almost nothing.

**Where I would be careful**

- *It is tuned to one question.* The best records for estimating a slope are not the best for an average or a segment cut. If ten teams will reuse the labels, labeling broadly may still be right.
- *The simulation is favourable.* Its signal grows steeply in the tails, which is where targeted selection shines. With even signals, random selection does as well.
- *Same population is a strong condition.* Human-labeled samples are often picked for convenience or because they were escalated. That breaks the guarantee.
- *Little to go on.* With only a hundred or so human labels, the estimated signal will itself be noisy.

**What to do on Monday.** Before the next bulk labeling job, label a random 1% of the pool with the AI and compute your standard error. Double it and look again. If the error barely moves, stop: the limit is now your human labels, not your AI budget.

### Similar / related work

- [**Design-Based Inference with AI Predictions**](2026-12-01-arxiv-design-based-inference-ai-predictions.md) (in this bank) — correcting AI predictions when the study design is known
- [**Longitudinal Prediction-Powered Inference**](2026-12-11-arxiv-longitudinal-prediction-powered-inference.md) (in this bank) — the same family of methods for repeated measurements
- [**Prediction-Powered Inference**](https://arxiv.org/abs/2301.09633) — the paper that started this line of work
- [**Active Statistical Inference**](https://arxiv.org/abs/2403.03208) — the mirror-image problem: which records *humans* should label

### Jargon buster

- **Synthetic label** — A label produced by an AI model rather than measured or checked by a person.
- **Prediction-powered inference** — Using many AI predictions plus a few true labels to get valid estimates.
- **Standard error** — How much an estimate would typically vary from sample to sample.
- **Efficiency bound** — The best precision any well-behaved method could achieve with the given data.
- **Cross-fitting** — Learning helper models on one part of the data and applying them to another.
- **Coverage** — How often a 95% interval really contains the true value.
