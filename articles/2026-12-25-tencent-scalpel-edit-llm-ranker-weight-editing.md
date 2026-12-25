---
id: tencent-scalpel-edit-llm-ranker-weight-editing
title: "The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search"
source: "arXiv (cs.IR) — Bao et al. (Tencent Yuanbao)"
url: "https://arxiv.org/abs/2612.40698"
published: "2026-12"
added: "2026-12-25"
category: search-ranking
tags: [tencent, yuanbao, weight-editing, llm-ranker, fine-tuning, least-squares, regression-testing, a-b-testing, search-quality]
novelty: 3
sourced_via: "full-text fetch"
---

# The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search

**Source:** [arXiv (cs.IR) — Bao et al. (Tencent Yuanbao)](https://arxiv.org/abs/2612.40698) · Published 2026-12 · Added 2026-12-25
**Category:** Search & Ranking · **Tags:** `tencent`, `yuanbao`, `weight-editing`, `llm-ranker`, `fine-tuning`, `least-squares`, `regression-testing`, `a-b-testing`, `search-quality`

## TL;DR

Improving a shared search ranker for one topic, such as finance or medicine, can quietly make it worse elsewhere. Tencent treats the fix as a regression problem: solve directly for a small weight change that widens the right score gaps on the target topic, with a penalty for changing gaps on other queries. In the first case it changed 0.158% of a 1.32-billion-parameter ranker. Ranking quality rose 4.90% on the target topic and dipped 0.36% on general queries, a dip within noise. A two-week online test of an edited ranker reported better expert ratings and fewer bad results, without giving intervals.

## 1. Business context

- **The product.** Yuanbao Search uses one ranker for general queries and for specialist topics.
- **The trade-off.** One ranker per topic means more models to maintain and queries to route. Retraining on more data from one topic can shift results everywhere else.
- **The missing piece.** A training mix does not say which existing behaviour to keep. This method states it explicitly.
- **The guardrail.** An adapted ranker must keep at least 99.5% of the base ranker's quality score on general queries.

## 2. Technical details

**One quantity for both goals.** What matters in ranking is the *gap* between two documents' scores for the same query.

- On target queries, graded examples say how large the gap should be.
- On reference queries, the current ranker's own gaps are the thing to preserve.

**The fit.** A least-squares problem with three terms: reach the desired gaps, leave reference gaps alone, and keep the update small. For the final scoring layer the effect of a weight change is exactly linear, so the solution comes from solving equations rather than from iterative training.

**What was edited**

| | Vertical 1 | Vertical 2 |
|---|---|---|
| Weights touched | Scoring layer, eight replaced units and an attention update in the last block | Scoring layer only (2,048 weights) |
| Compared with | Full fine-tuning; fine-tuning limited to the same weights | Fine-tuning of the same layer |
| Selection rule | Retrospective evaluation | 140 settings per method, screened on four panels of general queries |

**The metric.** Positive-to-negative ratio (PNR): correctly ordered document pairs divided by wrongly ordered ones.

## 3. Impact — potential & realized

**Realized: Vertical 1** (PNR, higher is better)

| Benchmark | Base | Direct edit | Full fine-tuning |
|---|---|---|---|
| Target topic, random queries | 3.307 | **3.469** | 3.287 |
| Target topic, hard queries | 4.735 | **4.841** | 4.712 |
| General, random queries | **4.398** | 4.382 | 4.368 |
| General, hard queries | 5.081 | **5.118** | 5.002 |

- Only the first gain over the base is statistically clear (+0.162, 95% interval 0.027 to 0.300).
- Compute was an estimated 1.90 GPU-hours against 15.23 for one earlier full fine-tuning run, which used a larger data pool.

**Realized: Vertical 2.** The direct edit raised target PNR by 1.62% and general PNR by 0.19%. For both methods, the setting with the biggest target gain failed the check on general queries. Only 7 of 140 edit settings and 2 of 140 fine-tuning settings passed all criteria.

**Realized: online.** In a two-week A/B test with 5% of traffic per arm, expert-rated preference (GSB) rose 14.4% and the bad-case rate fell 18.2%, both relative to control.

**Limits stated by the authors.** Private checkpoints and historical queries. Results guided some design choices. A model graded the target-topic benchmarks. Repeated edits on one checkpoint remain untested.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a regression with two penalties doing a job usually given to fine-tuning

**What is new.** Editing model weights directly is not new, and neither is penalizing change. Writing both the improvement and the protection in the same unit, score gaps, makes the trade-off visible and solvable in one step.

**Where I would push back**

- *"Preserved" is a point estimate.* General PNR kept 99.64% of its value, above the 99.5% bar. But the interval runs down to a loss of 0.0645, about 1.5%. The data cannot rule out breaking the guardrail by a factor of three. This is a non-inferiority question and deserves a non-inferiority test.
- *The online result is thin.* There is no sample size, interval or absolute level, and the paper does not say which vertical's edit was tested. An 18.2% relative drop could be large or tiny in practice.
- *The cost comparison is uneven.* One historical run on more data is a weak benchmark for an 87.5% saving.

**The transferable lesson.** In both methods, the setting that looked best on the target failed the guardrail. If you select on the target metric first and check the guardrail once, you will often pick a loser. Screen on both together, as they did here.

**What to do on Monday.** Before your next fine-tune, try refitting only the last layer with a ridge regression that penalizes changes on a sample of normal traffic. It is cheap, and it gives you a baseline that fine-tuning has to beat.

### Similar / related work

- [**Weight Coding: Evolving Web-Scale Recommenders through Direct Weight Edits with LLM Agents**](2026-11-24-pinterest-weight-coding-llm-agent-weight-edits.md) (in this bank) — also edits weights directly, but an AI agent proposes the edits instead of a regression
- [**From Relevance to Utility: Rubric Alignment in Yuanbao Search**](2026-11-18-tencent-yuanbao-rubric-aligned-search.md) (in this bank) — earlier work on the same product, changing what the ranker is trained to value
- [**Locating and Editing Factual Associations in GPT**](https://arxiv.org/abs/2202.05262) — ROME, a well-known weight-editing method, for facts rather than rankings

### Jargon buster

- **Ranker** — The model that scores each document for a query so results can be sorted.
- **Fine-tuning** — Further training of an existing model on new examples.
- **PNR** — Correctly ordered pairs divided by wrongly ordered pairs; 3.0 means three right for every one wrong.
- **GSB (Good/Same/Bad)** — Experts compare two result lists and say which is better, or that they are equal.
- **Regularized least squares (ridge)** — Regression with a penalty that keeps the coefficients, here the weight changes, small.
- **Non-inferiority test** — A test that something is *not worse* by more than an agreed margin.
