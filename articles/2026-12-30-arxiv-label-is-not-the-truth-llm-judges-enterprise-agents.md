---
id: arxiv-label-is-not-the-truth-llm-judges-enterprise-agents
title: "The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents"
source: "arXiv (cs.AI) — Ankur Tomar (Applied AI, Amazon)"
url: "https://arxiv.org/abs/2612.45506"
published: "2026-12"
added: "2026-12-30"
category: llm-genai
tags: [llm-as-judge, agent-evaluation, label-noise, benchmark-validity, standard-operating-procedures, few-shot-examples, planted-defects, balanced-accuracy]
novelty: 4
sourced_via: "full-text fetch"
---

# The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents

**Source:** [arXiv (cs.AI) — Ankur Tomar (Applied AI, Amazon)](https://arxiv.org/abs/2612.45506) · Published 2026-12 · Added 2026-12-30
**Category:** LLMs & Generative AI · **Tags:** `llm-as-judge`, `agent-evaluation`, `label-noise`, `benchmark-validity`, `standard-operating-procedures`, `few-shot-examples`, `planted-defects`, `balanced-accuracy`

## TL;DR

Companies use an AI judge to check whether an AI agent did its job, and they validate the judge by its agreement with benchmark labels. This paper had a person relabel every one of 2,039 sampled test runs from four public benchmarks. The benchmark label differed from the person's on 23% of them, often because the agent reached the right end state by breaking the procedure. Judges tuned on benchmark labels scored 81% against those labels but 76% against the person's. The best judge design depended on whether the instructions were a list of rules or a calculation to carry out.

## 1. Business context

- **The setting.** Agents rebook flights, classify shipments and approve accounts under a written operating procedure. A judge model reads the procedure and the run, then returns pass or fail.
- **Why the end state is not enough.** In one telecom run, the agent restored a line whose contract had expired. The policy forbids this. The benchmark passed the run because the final state matched.
- **Why it matters.** Judge verdicts can feed decisions about which agent version to release. If the labels approve rule-breaking, tuning against them may preserve it.

## 2. Technical details

**What counts as a pass.** The result must be right *and* the procedure must have been followed. A seven-rule checklist, the same for every domain, spells this out. One principle runs through it: the agent saying "I have updated your booking" is not evidence. Only tool calls and their results are.

**The benchmarks**

| Benchmark | Type of instructions | Test runs |
|---|---|---|
| τ²-bench | Policy: what the agent may and may not do | 600 |
| τ-bench | Policy | 400 |
| SOP-Bench (13 domains) | Decision procedure: steps, scores, thresholds | 613 |
| AgentRewardBench | A goal only, no procedure | 426 |

**The relabelling.** One reviewer, who could not see the benchmark labels or judge verdicts, labelled all 2,039 runs. That includes the runs where judge and benchmark agreed, which audits of disagreements alone would skip.

**The judges.** Designs range from reading only the run, to adding the procedure, short guidance, the checklist, or worked examples from the same domain. Six published judges were also tested. The main results use Claude Opus 5.5.

**A second check.** The author planted known mistakes in copies of clean runs, such as a failed action the agent reports as done. Harmless edits served as controls.

## 3. Impact — potential & realized

Scores are balanced accuracy: the average of the share of bad runs failed and good runs passed.

**Realized: the labels**

- The label differed on 472 of 2,039 runs (23%).
- Where the author's main judge and the benchmark agreed, both were wrong on 13% of runs.
- On the two policy benchmarks, most differences were broken rules or skipped confirmations. On SOP-Bench it was usually the reverse: the reviewer accepted runs the benchmark had failed.

**Realized: the ranking changed (average of the three procedure benchmarks)**

| | Against benchmark labels | Against the reviewer |
|---|---|---|
| Judges tuned on benchmark labels (two designs) | 0.81 | 0.76 |
| Checklist, procedure and worked examples | 0.78 | 0.82 |

**Realized: match the judge to the instructions**

- *Rules (τ²-bench):* the procedure plus short guidance was best, at 0.90. Worked examples tended to hurt.
- *Calculations (SOP-Bench):* the procedure alone reached 0.71. Adding worked examples brought it to 0.84.
- *Example labels matter:* with checked labels on the examples, SOP-Bench accuracy was 0.89, against 0.87 with benchmark labels.
- *Smaller models:* without examples, designs lost 0.05 to 0.12 on Haiku 5.5. With examples they lost at most 0.03.

**Realized: planted mistakes.** The main judge failed 89% of the faulty copies and passed 88% of the harmless ones. The plain judge caught only 10% of wrong numbers told to the customer. The strictest design caught 96% of faults but passed only 61% of the clean controls.

**Limits**

- There was one reviewer and no second annotation, so agreement between people was not measured.
- The gap between the main judge and two simpler designs was not significant on average.
- The runs were sampled by domain, agent and label. The 23% describes the sample, not each full benchmark.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — audit the answer key before you grade the grader

**Why it scores a 4.** Label errors and "right answer, wrong process" are known problems. Relabelling every run, and showing that the choice of judge flips, turns them into a measured cost.

**A useful split.** "Did it reach the goal?" and "did it follow the rules?" are two metrics. Many scorecards blend them, and then nobody can explain a disagreement.

**Where I would be careful**

- *The reviewer used the same checklist as the author's judges.* That may favour judges built on it. A second, independent reviewer is the missing piece.
- *The comparison changes the definition as well as the noise.* Some benchmark labels are correct for what they measure. The 23% is not an error rate.
- *One model family did the judging.* The recipe may differ elsewhere.

**What to do on Monday.** Take 50 agent runs that your judge and your labels both pass. Read them against the written procedure. That is the cell nobody audits, and here it held 183 of the errors.

### Similar / related work

- [**The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains**](2026-12-24-arxiv-goodhart-mirage-agent-benchmark-verifiers.md) (in this bank) — faults in agent benchmarks' automatic checks
- [**Clean Runs, Wrong Scores: How We Validate Eval Runs at Scale**](2026-12-29-meta-clean-runs-wrong-scores-eval-validation-agent.md) (in this bank) — checking whether an evaluation score can be used at all
- [**Agreement Where It Counts: LLM Judge Validity at the Decision Boundary**](https://arxiv.org/abs/2612.43286) — agreement drops on the close calls

### Jargon buster

- **LLM judge** — A language model used to grade another model's output.
- **Standard operating procedure (SOP)** — The written steps and rules for doing a task.
- **Balanced accuracy** — Accuracy averaged over the two classes, so a judge cannot score well by always saying "pass".
- **Planted defect** — A known mistake added on purpose to see whether a checker finds it.
