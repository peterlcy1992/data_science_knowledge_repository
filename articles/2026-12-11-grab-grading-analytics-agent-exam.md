---
id: grab-grading-analytics-agent-exam
title: "Part 1: Grading an analytics agent like an exam"
source: "Grab Engineering Blog"
url: "https://engineering.grab.com/part-1-grading-an-analytics-agent"
published: "2026-12"
added: "2026-12-11"
category: llm-genai
tags: [analytics-agent, llm-evaluation, golden-dataset, offline-evals, pass-at-1, failure-triage, overfitting, ab-test, context-engineering, analytics-practice]
novelty: 3
sourced_via: "full-text fetch"
---

# Part 1: Grading an analytics agent like an exam

**Source:** [Grab Engineering Blog](https://engineering.grab.com/part-1-grading-an-analytics-agent) · Published 2026-12 · Added 2026-12-11
**Category:** LLMs & Generative AI · **Tags:** `analytics-agent`, `llm-evaluation`, `golden-dataset`, `offline-evals`, `pass-at-1`, `failure-triage`, `overfitting`, `ab-test`, `context-engineering`, `analytics-practice`

## TL;DR

Grab's Fulfilment Analytics team evaluates its internal analytics agent (built on the BriX agent platform) with an "exam" of questions written by the analysts who own each topic. Every question has an answer contract (source, table, filters, value); every failure is routed to the owner who can fix it; and analysts approve every change so the agent can't "fit its own exam". The correctness score went from 15.1% (18 of 119) on the first run to 91.4% four months later — though the exam and model changed in between, so the team explicitly says it is "not a controlled before-and-after". A paired A/B test of document structure cut median tokens 28% with the same pass count.

## 1. Business context

- **The agent.** Teams across Grab's delivery and mobility marketplace ask fulfilment-metric questions in Slack, BriX or other agent tools. The agent finds the right context document, queries certified metrics or tables, and replies with sources.
- **The risk.** "An answer built on the wrong table reads just as confidently as one built on the right source." Reading answers isn't enough; reliability has to be measured.
- **Before this work,** domain context "lived in analysts' heads and scattered threads". The team wrote reviewed context documents per domain, each with a stable identifier so an eval case can name the exact document its answer must come from.

## 2. Technical details

**Golden dataset.** Each golden case has a name, user input, context and expected output. A case must meet four rules: a fixed date ("as of 2026-05", never "last week"); a named source; a pass contract stating metric, filters and grain; and visible working (show the query, not just the number). Cases cover conceptual questions, data questions, clarification cases and out-of-scope requests where the correct answer is a refusal.

**First exam.** 119 analyst-written questions; 18 passed (15.1%). Failures clustered: the agent didn't find the domain folder, picked a neighbouring document, or answered with an adjacent metric.

**Failure triage.** A classification sends each failed case to where the fix belongs, with a named owner. The case itself is checked first, "so nobody fixes the agent for a bad test".

**Anti-overfitting loop.** Agent skills can edit both the golden dataset and context documents, so they only *propose* diffs; an analyst approves every change. Without that, the agent could copy an expected answer into a context document and "recite the answer rather than derive it". Context documents hold definitions, formulas, tables and routing cues — never an answer, hardcoded value or grading tolerance.

**Performance radar.** Five 0–100 scores per run: correctness, tool efficiency, speed, token economy, and dataset health (share of cases passing the validation gate). The radar is diagnostic and never changes the correctness score.

**Scoring and reading.** pass@1 (one attempt per case), target 90%, rerun on a schedule and after changes. "We read a gain from one run as a direction, and look for it to hold on the next periodic run." pass@k and pass^k (from τ-bench) are acknowledged; repeated attempts multiply cost.

## 3. Impact — potential & realized

**Realized.**
- Correctness 15.1% → 91.4% over four months (exam and model both changed; not a controlled comparison).
- **A/B test of document structure** on a pinned model, same cases: version A kept 13 documents in one flat folder (seven variants of one metric family competing in a 12-row routing table); version B split into two product folders with their own routers under a 5-row topic router. Median case tokens −28%, tool calls −9%, speed score 84 → 87; 11 of 12 paired cases used fewer tokens; pass count unchanged. One case fell from 18 tool calls to 6. One run per version, read "as a direction". A second topic restructured the same way saw 12% fewer tool calls and 15% fewer tokens.
- Across Grab, data-agent golden datasets now hold more than 5,000 questions, with a target of at least 200 per team.

**Stated limits and next steps.** An offline exam tests only written-down, single-turn questions; replaying a fixed history can't test a whole conversation. Real sessions carry an unused signal — users writing "no, I meant X". Part 2 will cover an online, intent-aware score for production sessions, calibrated against human labels.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Solid, transferable eval hygiene for analytics agents, honestly reported

The pieces (golden sets, LLM-agent evals, owner routing) are familiar; what stands out is how *analytics-native* the design is. Answer contracts that pin source table, filters and grain are exactly how a senior analyst would grade a junior's work, and the "never put answers in context docs" rule is a clean guard against eval leakage. The team is also refreshingly careful about inference: they call the 15% → 91% curve non-causal and read single runs as directions.

That caution is warranted — the A/B test is n = 12 paired cases on one run each, and pass@1 on a ~100-question set has a standard error of several points, so run-to-run noise could easily mask or mimic changes in correctness. The paired token/tool-call result is more robust than any correctness claim would be. Data teams building text-to-SQL or metrics agents can copy the answer-contract template directly.

### Similar / related work

- [**How AI is Transforming Analytics at Grab**](2026-09-11-grab-agentic-analytics-autonomy-ladder.md) (in this bank) — the autonomy ladder this exam is meant to support.
- [**How Pinterest Improved Analytics Agent Compliance with Loop Engineering**](2026-11-23-pinterest-analytics-agent-loop-engineering.md) (in this bank) — another analytics agent improved through an eval-driven loop.
- [**Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation**](2026-12-11-arxiv-accept-rules-autonomous-experimentation-noise.md) (in this bank) — why single-run score changes need replicate-aware reading.
- [**τ-bench**](https://arxiv.org/abs/2406.12045) — the tool-agent benchmark whose pass^k metric Grab cites.

### Jargon buster

- **Golden dataset / golden case** — A fixed set of questions with known-correct answers used to grade an AI system repeatedly.
- **Answer contract** — The checkable spec of a correct answer: which source, table, filters, grain and value.
- **pass@1 / pass@k / pass^k** — Share of cases solved in one try; solved in at least one of k tries; solved in all k tries.
- **Eval overfitting** — Improving the score by leaking expected answers into the system rather than making it genuinely better.
