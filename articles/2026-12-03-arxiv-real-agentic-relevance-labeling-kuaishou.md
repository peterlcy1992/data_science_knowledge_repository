---
id: arxiv-real-agentic-relevance-labeling-kuaishou
title: "REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance"
source: "Kuaishou (arXiv cs.IR)"
url: "https://arxiv.org/abs/2612.03806"
published: "2026-12"
added: "2026-12-03"
category: search-ranking
tags: [relevance-annotation, llm-as-judge, multi-agent, rubric-evolution, search-advertising, weak-supervision, distillation, a-b-testing, kuaishou]
novelty: 3
sourced_via: "full-text fetch"
---

# REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance

**Source:** [Kuaishou (arXiv cs.IR)](https://arxiv.org/abs/2612.03806) · Published 2026-12 · Added 2026-12-03
**Category:** Search & Ranking · **Tags:** `relevance-annotation`, `llm-as-judge`, `multi-agent`, `rubric-evolution`, `search-advertising`, `weak-supervision`, `distillation`, `a-b-testing`, `kuaishou`

## TL;DR

Kuaishou built REAL, a multi-agent LLM pipeline that copies the human relevance-annotation workflow for short-video search ads. It gathers evidence about the query and the video, judges relevance against an industry rubric, re-reviews low-confidence calls, and between batches rewrites the rubric itself from clustered errors. REAL beats 12 LLM-labeling baselines on four datasets, by up to 10.7 accuracy points. It produces about 10× the human team's daily labels. Adding its labels to relevance-model training gave a 1.11% ad-revenue lift and a 3-point drop in the human-rated top-8 bad-case rate in an 11-day online A/B test.

## 1. Business context

Relevance models in search advertising need large, fresh, consistent training labels. Human labels are slow, because annotators often watch the full video and look up search results to work out intent. They are also inconsistent near grade boundaries. LLM labelers scale, but the authors argue existing methods each fix one stage (direct prompting, staged judgment, retrieved examples, ensembles) without modelling the whole workflow. They name three gaps: **insufficient evidence** (short queries, sampled frames that miss details), **no targeted review of borderline cases**, and **static guidelines** written for humans, which an LLM does not apply well.

## 2. Technical details

**Pipeline (three stages).**
- **Evidence gathering and judgment.** *Analyzers* clarify query intent and recover details about the candidate video. The *Judge Agent* combines that evidence with the applicable rubric (a common rubric plus the industry-specific rules) to assign a grade. The default Judge is Qwen3.5-9B.
- **Selective counterfactual verification (SCV).** For low-confidence judgments only (about 8% of pairs), a *Review Agent* checks the evidence and rubric rules supporting each *alternative* label, and a *Final Judge* keeps or revises the initial label.
- **Error-feedback rubric evolution.** Between batches, a *Feedback Agent* groups errors by industry and by confusion cell (e.g. grade 2 judged as 3), clusters them into patterns, and passes up to three patterns per industry to a *Rubric Agent*. That agent proposes one patch per pattern, either **modifying** an existing rule's conditions or **adding** a rule. Patches are tested one at a time on an industry validation set with the Judge fixed. Any patch that lowers accuracy is dropped. REAL then compares keeping the rubric, single patches and combinations, and keeps the option with the largest gain, breaking ties toward fewer changes. The authors frame this as the first treatment of rubric updating for search-relevance annotation as an iterative optimisation problem.

**Evaluation.** Four datasets: proprietary KVAS (6,000 query–short-video-ad pairs, four grades, double-labelled with a quality reviewer, visual input), and public MSRD (video, binary), ESCI and WANDS (product search), each subsampled to 1,000 class-balanced pairs. Metrics are accuracy, macro-F1 and Cohen's κ. Significance uses an exact paired McNemar test for accuracy and a query-clustered paired bootstrap for F1/κ, Bonferroni-corrected across baselines.

## 3. Impact — potential & realized

**Offline (measured).**
- REAL is best on every metric and dataset, and all baseline gaps are significant. Accuracy: KVAS 0.754 (vs 0.658 for HIERA), MSRD 0.861 (vs 0.754 for LLM-Blender, +10.7 pts), ESCI 0.581 (vs 0.521), WANDS 0.707 (vs 0.664).
- **Rubric evolution (KVAS, SCV off).** The human-written rubric gives no gain over no rubric (0.665 vs 0.666). Restructuring it as explicit rules gives 0.670. Four rounds of error-feedback evolution reach 0.745 (κ 0.484 → 0.592), and about three quarters of the gain comes in round 1. Removing error clustering cuts the one-round gain from +5.6 to +0.8 pts. Giving the Judge only the common + industry rules beats the full rubric (0.745 vs 0.731) and uses less context.
- **SCV.** On reviewed pairs accuracy rises from 50.3% to 60.9% (KVAS) and from 47.4% to 84.6% (MSRD).
- **Judge model.** Larger judges (Qwen3.6-27B, Claude Opus 5) add only 1.3–1.7 pts on a 2,000-pair KVAS subset. Adding evidence analysis and rubric guidance added 7.4 and 7.9 pts. The authors conclude that architecture matters more than the choice of LLM.

**Industrial (measured).**
- **Throughput:** about 50,000 labels/day on two 8×V100 servers, against about 5,000/day from the human team.
- **Downstream:** for human budgets H from 5,000 to 50,000, training on H human labels plus 10H REAL labels raised a fine-tuned Qwen3.5-9B relevance model's accuracy by 3.18–5.18 pts. The gain is largest at small budgets. Note that total training-set size also grows in this comparison.
- **Online A/B (11 days):** the 9B teacher was further trained with REAL labels and distilled into the online BERT student. The student got 13.46% of traffic against 26.92% for production. Core ad revenue rose **1.11%**. On 1,000 sampled top-8 query–ad pairs per arm, the human-rated bad-case rate (grades 0–1) fell **3 points**.

**Limits stated by the authors.** Rubric gains are measured on a fixed evaluation set, and adaptation to temporal distribution shift is not evaluated. They expect periodic re-assessment with recent human-reviewed examples to be needed in production.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Well-executed agentic labeling; the transferable idea is treating the rubric as a tuned parameter

Most of the pipeline (evidence agents, low-confidence review, ensembles) has precedents. What stands out is the rubric-evolution loop: error clusters → candidate patches → accept only if validation accuracy does not fall. It is essentially greedy hill-climbing on the guideline text, and the ablation showing human rubrics add nothing for an LLM judge is a useful warning for anyone handing annotation guides to a model. The DS caveats: rubric patches are selected and evaluated on human labels from the same distribution, so there is some risk of overfitting to the validation set. The online test has unequal arms with no confidence intervals reported. And "accuracy" is agreement with labels that are themselves noisy. Teams running LLM-judged offline metrics should borrow the patch-and-validate loop together with a held-out audit set.

### Similar / related work

- [**LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest**](2026-10-08-pinterest-llm-relevance-assessment-search-evaluation.md) (in this bank). LLM relevance labels used for offline search evaluation rather than training data.
- [**Can Programs Replace LLM Judges? Executable Program Judges for Scalable and Efficient Relevance Labeling**](2026-11-19-arxiv-execjudges-program-judges-relevance-labeling.md) (in this bank). Another route to cheap, scalable relevance labels: compile the judgment into code.
- [**The Impact of Backbone Evolution on LLM-Based Relevance Assessments**](2026-10-09-arxiv-backbone-evolution-llm-relevance-assessments.md) (in this bank). Shows that labels drift when the judge LLM changes, which matters for REAL's model-swap results.

### Jargon buster

- **Relevance annotation** — assigning a graded label to how well a result (here a video ad) satisfies a search query.
- **Rubric** — the written grading rules annotators follow; REAL edits it automatically.
- **Selective counterfactual verification** — re-examining a low-confidence label by asking what evidence would support each *other* label.
- **Confusion cell** — one off-diagonal entry of the confusion matrix, e.g. true grade 2 predicted as 3.
- **Cohen's κ** — agreement between two labelers corrected for agreement expected by chance.
- **Teacher–student distillation** — training a small serving model (BERT) to mimic a large model (9B LLM).
