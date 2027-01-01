---
id: arxiv-power-limits-two-aggregate-scores-llm-evaluation
title: "Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores"
source: "arXiv (cs.AI) — Zhang, Wu & Meng (The Chinese University of Hong Kong)"
url: "https://arxiv.org/abs/2612.50984"
published: "2026-12"
added: "2027-01-01"
category: llm-genai
tags: [llm-evaluation, paired-comparison, mcnemar-test, statistical-power, benchmark-subsets, swe-bench, leaderboards, reporting-standards]
novelty: 4
sourced_via: "full-text fetch"
---

# Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate Scores

**Source:** [arXiv (cs.AI) — Zhang, Wu & Meng (The Chinese University of Hong Kong)](https://arxiv.org/abs/2612.50984) · Published 2026-12 · Added 2027-01-01
**Category:** LLMs & Generative AI · **Tags:** `llm-evaluation`, `paired-comparison`, `mcnemar-test`, `statistical-power`, `benchmark-subsets`, `swe-bench`, `leaderboards`, `reporting-standards`

## TL;DR

Model comparisons often report two scores, such as 67 against 58 out of 100 tasks. Those totals do not say on how many tasks exactly one model succeeded, and that number drives the uncertainty. This paper puts a ceiling on how well any valid test can do with the two totals alone. On SWE-bench Verified, the ceiling was 25% power at 160 tasks, while a paired test that also uses the disagreement count reached 48%. Reaching that power from the totals alone would take at least 287 tasks. The fix is to report one extra number per pair.

## 1. Business context

- **The practice.** Running a full benchmark is expensive, so teams evaluate on a subset and compare two scores.
- **The risk.** Close scores can swap order on a subset. In one published example, a model led by 0.12 points on the full benchmark and trailed by 1.47 on the subset.
- **What the scores hide.** Take two models that solve 67 and 58 of the same 100 tasks. They may disagree on 23 tasks or on 29. The lead is the same. The evidence is not.

## 2. Technical details

**The setup.** Two models, a fixed benchmark and one random subset of tasks run by both. A test can name a winner or defer. The chance of a false call must be at most 2.5% in each direction.

**The ceiling.** The authors derive an upper limit on power for *every* valid test that sees only the two totals. They also prove that the disadvantage can persist as the benchmark grows, when gaps are about as large as sampling noise.

**What you need to report.** Five numbers: benchmark size, sample size, both success counts and the number of tasks where exactly one model succeeded. From these, a reader can rebuild the full two-by-two table.

**The tests compared**

| Test | Sees the disagreement count? | Notes |
|---|---|---|
| Lead only | No | One common cutoff for the lead |
| McNemar | Yes | The standard paired test |
| Adjusted | Yes | A standardized lead with a calibrated cutoff |
| Mono (new) | Yes | A table computed in advance that uses the known benchmark size |

**The data.** Recorded results with known full scores: 13 agents on SWE-bench Verified, 55 models on LiveBench tasks and seven web agents. Each was tested at about 32% of tasks.

## 3. Impact — potential & realized

**Realized: average chance of naming the right winner at about 32% of tasks**

| What the test sees | SWE-bench | LiveBench | Web agents |
|---|---|---|---|
| Two totals: ceiling for any test | 25.2% | 42.9% | 22.0% |
| Plus disagreements: McNemar | 34.2% | 47.7% | 26.0% |
| Plus disagreements: Adjusted | 47.1% | 59.5% | 43.6% |
| Plus disagreements: Mono | 47.6% | 60.2% | 44.1% |

- **Tasks saved.** To match Mono at 160 SWE-bench tasks, Adjusted needed 164. Any test on the totals alone needed at least 287.
- **The extra number mattered more than the fancy test.** Mono beat the simpler Adjusted test by less than one point on all three archives.
- **More disagreement means more reversals.** Among LiveBench pairs with identical full scores, the pair that disagreed more swapped order more often in all 256 comparisons.
- **Small gaps need almost everything.** To guarantee 80% power for a three-point gap in a pool of 256 preference votes, 249 votes were needed.
- **Early calls on close pairs are risky.** For five model updates separated by only one or two tasks, 21% to 38% of the winners declared were wrong, although the test deferred more than 94% of the time.

**Potential.** A leaderboard with one reference model would need to publish only one extra count per challenger.

**Limits**

- The guarantees cover one comparison chosen in advance, yes/no outcomes and one random subset.
- They do not cover new tasks, or reruns of models whose answers vary.
- Looking repeatedly, or choosing the pair after seeing results, needs separate error control.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a familiar rule, with the cost of breaking it worked out

**Why it scores a 4.** "Use a paired test" is textbook advice. The new part is a limit that applies to every possible test, which closes the argument. No cleverness can recover what the report left out.

**This is the same lesson as pairing in A/B tests.** When two systems see the same items, most of the noise is shared. Publishing only the totals throws that away.

**Where I would be careful**

- *The test on a fixed benchmark answers a narrow question.* It asks who wins on these 500 tasks, not who is better on your work.
- *Averages hide the hard cases.* Even at 385 tasks, power averaged 43% on neighbouring models. Those are the pairs people argue about.
- *Random subsets only.* Hand-picked "representative" subsets break the guarantee.

**What to do on Monday.** Add one column to your model comparison table: tasks where exactly one model succeeded. Then run McNemar's test on it. It is one line in most statistics packages.

### Similar / related work

- [**Quantisation Preserves Accuracy, Not Resistance to Pressure: A Four-Check Audit of Quantised Language Models**](2026-12-31-arxiv-quantisation-preserves-accuracy-not-resistance-to-pressure.md) (in this bank) — another case where the net score hides flips in both directions
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — the same question for forecasting leaderboards
- [**Cross-validation Inference for Comparing Procedures with Similar Predictive Performance**](2026-12-17-arxiv-cross-validation-inference-similar-procedures.md) (in this bank) — inference when two candidates are close

### Jargon buster

- **Disagreement count** — The number of tasks that exactly one of the two models solved.
- **McNemar's test** — A test for paired yes/no outcomes that uses only the cases where the two disagree.
- **Statistical power** — The chance of naming the right winner when there is one.
- **Defer** — Decline to name a winner because the evidence is too weak.
- **Finite population** — A fixed set of items, here the benchmark. Sampling most of it leaves little uncertainty.
