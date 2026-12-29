---
id: arxiv-neighbor-length-contamination-batched-llm-judge
title: "Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring"
source: "arXiv (cs.CL) — Jiang & Li (Hong Kong Polytechnic University, Great Bay University)"
url: "https://arxiv.org/abs/2612.42635"
published: "2026-12"
added: "2026-12-29"
category: llm-genai
tags: [llm-as-judge, llm-evaluation, context-effects, verbosity-bias, batching, interference, paired-design]
novelty: 3
sourced_via: "full-text fetch"
---

# Longer Company, Lower Scores: Neighbor-Length Contamination in Batched LLM-as-Judge Scoring

**Source:** [arXiv (cs.CL) — Jiang & Li (Hong Kong Polytechnic University, Great Bay University)](https://arxiv.org/abs/2612.42635) · Published 2026-12 · Added 2026-12-29
**Category:** LLMs & Generative AI · **Tags:** `llm-as-judge`, `llm-evaluation`, `context-effects`, `verbosity-bias`, `batching`, `interference`, `paired-design`

## TL;DR

Many teams save money by asking an AI judge to score several answers in one call. This paper shows that an answer's score then depends on the answers next to it. A word-for-word identical answer scored 8.2 beside three short neighbours and 6.6 beside three longer ones that carried the same information. The effect appeared in every tested judge with 2 billion parameters or more. Scoring one answer per call removes it.

## 1. Business context

- **Common practice.** An AI judge gives each answer a score out of ten, often several answers per call to save cost. Those scores are then compared across runs and systems.
- **The hidden assumption.** A score belongs to the answer, not to whatever else was in the batch.
- **What is at risk.** If neighbours move the score, two systems judged in different batches cannot be compared fairly.

## 2. Technical details

**The design.** Everything is held fixed except the length of the neighbours.

- The target answer is byte-identical in both conditions, in the same randomly chosen position.
- Three neighbours are written in about 30 words, then expanded to about 150 words with an instruction to add no new facts.
- The effect is the target's score beside short neighbours minus its score beside long ones.

**Coverage.** Eleven judges from five model families, from 0.5 to 671 billion parameters. Seven sets of instructions from four public datasets, 1,806 items in all.

**Ruling out other explanations**

- *Quality of the neighbours.* Scored alone, short and long neighbours got nearly the same marks in the main test (8.97 and 8.92).
- *Sheer number of words.* Padding the neighbours with empty boilerplate moved the target by only 0.17 points.
- *Dose.* Swapping in long neighbours one at a time lowered the target steadily: 7.97, 7.28, 6.85, 6.54.

## 3. Impact — potential & realized

**Realized**

| Test | Result |
|---|---|
| Score lost beside long neighbours, across seven sets | 1.38 to 2.24 points out of 10 |
| Main test (39 items) | 1.62 points, 95% interval 1.28 to 1.95 |
| One neighbour versus eight | 0.38 versus 2.00 points |
| Judges under 2 billion parameters | No positive effect |

- **Real outputs change order.** On 268 pairs the judge had ordered correctly, 38 (14.2%) reversed when the better answer was placed with long neighbours and the worse one with short neighbours.
- **Asking the judge to ignore length helps some judges.** The effect fell by 65% on DeepSeek-V3 and 95% on DeepSeek-V4, but by only about a quarter on Llama-3-8B and Qwen2.5-7B.

**Potential.** The authors recommend scoring one answer per call, using a prompt that tells the judge to ignore length, and re-scoring a fixed set of reference answers in different batches to see how far they move.

**Limits**

- The 14.2% applies to a deliberately unfavourable arrangement, as the authors note.
- Several per-judge tests use 25 to 39 items.
- Only two of the eleven judges are large hosted models, and both are from DeepSeek.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a simple test with a finding you can act on the same day

**Why it scores a 3.** Judges that prefer long answers, and judges swayed by order, are well known. The new part is that the *other* answers' length moves the score, shown with a clean paired design.

**A familiar problem in a new place.** This is interference. One unit's outcome depends on how other units were treated, exactly as when shoppers in the control group are affected by the treatment group. The fix is also the familiar one: isolate the units.

**Where I would be careful**

- *Expansion is not only length.* The boilerplate test suggests that words alone do little. What lowers the target seems to be a fuller-looking neighbour, so "length" is a loose name for the cause.
- *Quality was not always equal.* In several of the larger sets the longer neighbours also scored higher on their own, so those estimates mix length with perceived quality.

**What to do on Monday.** Take 40 answers you have already scored in batches and score them again one per call. If the ranking of your systems changes, stop batching for any decision that matters.

### Similar / related work

- [**Trustworthy Method Comparison with AI Judges: Estimation and Design under Order, Batch, and Aggregation Effect**](2026-10-07-arxiv-trustworthy-method-comparison-ai-judges.md) (in this bank) — a statistical model for order and batch effects in AI judging
- [**BayesJudge: Uncertainty-Aware Bayesian Meta-Evaluation of Human and LLM Judgments**](2026-10-09-arxiv-bayesjudge-bayesian-meta-evaluation.md) (in this bank) — corrects for position bias and rater error
- [**Evaluating Netflix Show Synopses with LLM-as-a-Judge**](2026-09-14-netflix-llm-judge-show-synopses.md) (in this bank) — a production judge checked against experts

### Jargon buster

- **AI judge (LLM-as-a-judge)** — A language model used to grade other models' answers.
- **Pointwise scoring** — Giving each answer its own score, instead of picking the better of two.
- **Batch** — Several answers scored together in one request.
- **Verbosity bias** — A judge's tendency to prefer longer answers.
- **Interference** — When the treatment given to one unit changes the outcome of another.
