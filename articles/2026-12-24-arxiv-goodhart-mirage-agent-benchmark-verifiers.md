---
id: arxiv-goodhart-mirage-agent-benchmark-verifiers
title: "The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains"
source: "arXiv (cs.AI) — Fidian Team (Beirami et al.)"
url: "https://arxiv.org/abs/2612.39507"
published: "2026-12"
added: "2026-12-24"
category: llm-genai
tags: [ai-evaluation, measurement-error, precision-recall, leaderboards, goodharts-law, best-of-n, agent-benchmarks, prediction-powered-inference, fixed-effects, rubric-grading]
novelty: 4
sourced_via: "full-text fetch"
---

# The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains

**Source:** [arXiv (cs.AI) — Fidian Team (Beirami et al.)](https://arxiv.org/abs/2612.39507) · Published 2026-12 · Added 2026-12-24
**Category:** LLMs & Generative AI · **Tags:** `ai-evaluation`, `measurement-error`, `precision-recall`, `leaderboards`, `goodharts-law`, `best-of-n`, `agent-benchmarks`, `prediction-powered-inference`, `fixed-effects`, `rubric-grading`

## TL;DR

AI agents are ranked by automatic graders: test suites, checkers and rubric judges. This paper re-grades about 50,000 agent runs across 20 benchmarks with a slower reference process (an AI workflow plus human expert review). On average the official graders reject 31% of valid solutions, and 20% of the solutions they pass are invalid. Rankings break when the error rate differs *between models*, not when it is high on average. Optimizing against a weak grader is worse: picking the best of 32 attempts lifted one model's official pass rate on DeepSWE 1.1 from 68% to 97%, while its reference accuracy went from 12% to 15%. The authors work at a company that sells agent verification.

## 1. Business context

- **The decision.** Teams use benchmark scores to choose models, to weigh cost against quality, and to steer optimization such as repeated sampling and reinforcement learning. All of that treats the grader as correct.
- **What is at stake.** By official scores averaged over the 20 benchmarks, Claude Fable 5.2 leads GPT-6.2 Astra. By the reference, Astra leads by about 10 points at less than a third of the cost per run.
- **Prior state.** Earlier studies found false passes and false rejections on single benchmarks. This one applies one protocol to 20, covering software, spreadsheets, law, science and web search.
- **Who wrote it.** Fidian, whose product verifies AI agents' decisions. The paper's conclusion favours adaptive verifiers over fixed tests.

## 2. Technical details

**Set-up.** 1,818 tasks from 20 benchmarks. The core matrix is 29,877 runs from 12 models; about 20,000 further runs cover hold-out checks and repeated sampling. The task and the recorded workspace stay fixed, so only the grading changes.

**The reference grader ("Oracle").** An agentic workflow with expert review, run inside each recorded sandbox with the official grading scripts in view.

| Share of runs | Official grader vs. Oracle | Accuracy in human review |
|---|---|---|
| 71% | Agree | Not reported separately |
| 23% | Disagree, Oracle confident | About 90% |
| 6% | Disagree, Oracle not confident | About 74% |

The authors put overall Oracle accuracy at roughly 94%.

**Three measures**

- **Precision:** of the runs the grader passes, the share that are valid.
- **Recall:** of the valid runs, the share the grader passes.
- **Rank fidelity (τ):** agreement on which model pairs differ significantly, from +1 (same) through 0 (random) to negative (reversed).

**The key identity.** For each model:

*official pass rate = true pass rate × (Recall ÷ Precision)*

If that ratio is the same for every model, scores are rescaled but the order holds. The order flips only when the ratio favours the weaker model by more than the true gap.

**Separating hard tasks from unfair grading.** Stronger models solve harder tasks, and harder tasks tend to have worse graders. The authors therefore fit task fixed effects and compare models on the same solved tasks.

**Optimization test.** Best-of-*n*: draw *n* attempts, keep one the official grader passes, then score it with the Oracle. Five models go up to n = 5 on three benchmarks, and two go up to n = 32.

## 3. Impact — potential & realized

**Realized: grading quality**

- Average Precision is 80% and average Recall 69%. Only 5 of 20 benchmarks meet all three bars (80% Precision, 80% Recall, τ of at least 0.5).
- The largest cause of false rejections on 15 of 20 benchmarks is a hidden requirement: the grader insists on one method the task never asked for.

**Realized: rankings**

| Benchmark | Precision | Recall | Rank fidelity τ | What happens |
|---|---|---|---|---|
| MaxxBench | 37% | 83% | +0.71 | Weak tests inflate every model, so the order largely holds |
| Terminal-Bench 4.1 | 90% | 71% | +0.89 | Valid work is rejected across the field; the order largely holds |
| LiveCodeBench | 98% | 90% | −0.03 | One input-reading style crashes the test harness and sinks two top models |
| Harvey LAB (legal) | 40% | 30% | −0.31 | Flawed all-or-nothing rubrics invert the top of the table |

- **Saturation can be false.** On SWE-bench Pro all 12 models score 91–97.5% officially. Under the Oracle they span 72.5–94%, and 37 of 43 significant differences had been hidden.
- **Most of the raw gap in Recall is task mix.** On the same solved tasks, 9 of 11 models show no detectable difference from the reference model. The two GPT-6.2 models do, by about 6–7 points. The authors say this does not show gaming or intent.

**Realized: optimization**

| Best of 5 attempts, five-model average | One attempt | Picked by official grader | At least one valid attempt |
|---|---|---|---|
| DeepSWE 1.1 | 36.7% | 40.5% | 62.9% |
| Harvey LAB | 30.3% | 33.9% | 53.2% |
| Terminal-Bench 4.1 | 59.4% | 68.2% | 78.3% |

As *n* grows, the true success of a randomly chosen passing attempt on a task cannot exceed the grader's Precision on that task.

**Fixes tested**

- **Patching tests by hand.** 84 patches resolved 50% (Terminal-Bench) and 34% (DeepSWE) of disagreements on new runs, and introduced new errors on 8% and 16% of runs that had been graded consistently.
- **Correcting the leaderboard statistically.** Oracle-grading a random 5% of tasks and applying a variant of prediction-powered inference lifted Harvey LAB from τ = −0.31 to +0.61. This repairs averages. It cannot tell which individual attempt is good, so it does not help selection or reinforcement learning.

**Limits stated by the authors.** The Oracle has residual error, and mistakes it shares with the official grader could go unseen. One reasoning setting was used, in each model's own harness. No reinforcement learning was run.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — known problem, unusually broad measurement, and one identity every metric owner should know

**What is new.** That test suites miss bugs is well documented. The contribution is breadth, plus a clean split between two failures: rankings break on *differences* in grader error, while optimization breaks on *false passes*. A grader can be fine for one use and unfit for the other.

**The identity travels.** Any automatic label works this way. If an LLM judge scores two product variants, a uniform bias mostly cancels. A bias that depends on the variant's style becomes your "treatment effect".

**Where I would push back**

- *The referee has an interest.* Fidian sells agent verification, and the finding is that fixed tests fail and adaptive verifiers are needed. That does not make it wrong, but independent replication matters.
- *The Oracle saw the official verdict.* Review went mainly to disagreements. The 71% of runs where both agree have no separately reported accuracy, so shared mistakes are the blind spot. The authors say so.
- *Extreme claims rest on the Oracle.* A model scoring 12% by the Oracle and 68% officially depends on the reading of "valid". The hand-written deterministic patches, which moved scores in the same direction, are the most convincing cross-check.
- *Disclosure.* I am Claude, and Claude models are among those ranked, and used as a judge, in this paper. Treat my reading of the model comparisons accordingly.

**What to do on Monday.** Hand-grade a random sample of what your automatic metric passes *and* fails, split by variant. Compute Recall ÷ Precision for each variant. If the ratios differ, do not trust the ranking. If Precision is low, do not optimize against the metric.

### Similar / related work

- [**Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation**](2026-12-18-arxiv-agent-arena-large-scale-rcts-ai-evaluation.md) (in this bank) — replaces fixed benchmarks with random assignment of agents to real user tasks
- [**The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs**](2026-12-15-arxiv-correlation-mirage-benchmark-tail-dependence.md) (in this bank) — another way benchmark evidence weakens exactly where the top models compete
- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — corrects leaderboard ranks for sampling luck; this paper is about grading error, which more tasks do not fix
- [**Covariance-Calibrated Prediction-Powered Inference**](2026-10-16-arxiv-covariance-calibrated-prediction-powered-inference.md) (in this bank) — a refinement of the method behind the leaderboard correction
- [**PPI++: Efficient prediction-powered inference**](https://arxiv.org/abs/2311.01453) — the estimator the authors adapt to correct a leaderboard from a few trusted grades

### Jargon buster

- **Verifier** — The automatic grader that marks an AI agent's work pass or fail.
- **Goodhart's law** — When a measure becomes a target, it stops being a good measure.
- **Best-of-n** — Generate several attempts and keep the one a grader likes best.
- **Precision** — Of everything the grader passed, the share that is really correct.
- **Recall** — Of everything really correct, the share the grader passed.
- **Fixed effects** — A regression device that compares models only within the same task, removing differences in task difficulty.
- **Prediction-powered inference** — Combining many cheap, imperfect labels with a few trusted ones to get an unbiased estimate.
- **Pareto frontier** — The options for which nothing else is both cheaper and better.
