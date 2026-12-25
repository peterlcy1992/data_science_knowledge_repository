---
id: expedia-hybrid-enterprise-data-llm-analytics-framework
title: "Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale"
source: "arXiv (cs.AI) — Anantharaman Janakiraman (Expedia Group)"
url: "https://arxiv.org/abs/2612.40372"
published: "2026-12"
added: "2026-12-25"
category: llm-genai
tags: [expedia, conversational-analytics, llm-extraction, text-to-sql, data-contracts, evaluation, grounding, batch-processing, annotation-quality]
novelty: 3
sourced_via: "full-text fetch"
---

# Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale

**Source:** [arXiv (cs.AI) — Anantharaman Janakiraman (Expedia Group)](https://arxiv.org/abs/2612.40372) · Published 2026-12 · Added 2026-12-25
**Category:** LLMs & Generative AI · **Tags:** `expedia`, `conversational-analytics`, `llm-extraction`, `text-to-sql`, `data-contracts`, `evaluation`, `grounding`, `batch-processing`, `annotation-quality`

## TL;DR

Analysts at an online travel company wanted to ask questions of 1.59 million recorded partner conversations. Instead of searching transcripts at question time, this system has a language model read every conversation once, offline, and store its findings as ordinary table columns. Later questions become filters and counts done by a data engine, and the model only writes the narrative. On 99 real questions it picked the right analysis 93.9% of the time, and 99.2% of the numbers in its answers traced back to computed statistics. Whether the stored labels are *correct* has not been measured, and the author says so plainly.

## 1. Business context

- **The question type.** "What are the main pricing objections from luxury properties in Asia-Pacific?" It needs text understanding, filtering and exact counting over every matching conversation.
- **Why common tools fall short.** SQL cannot see an objection inside a transcript. Search-based question answering reads a handful of passages, and a share estimated from excerpts is not a statistic.
- **The bet.** Pay for understanding once per conversation, then reuse it for every later question.

## 2. Technical details

**Offline: turn text into columns**

- Each conversation gets up to seventeen structured analyses, such as sentiment, objections, topics and support issues, stored beside region, segment and outcome fields.
- Jobs run through a batch interface at half the normal price, with checkpoints so that a multi-day run can resume.
- Conversations flagged for personal data are skipped and logged: 1,198 in one session.
- The result is published as a governed table that other teams can join without using the app.

**At question time: three separate roles**

1. A language model classifies the question into one of twelve types and extracts filters.
2. A data engine computes every count, average and percentage over the full data.
3. The model writes the answer around those numbers and is told not to recompute them.

Other questions go to generated SQL (read-only, capped at 10,000 rows) or to an email pipeline.

**How number tracing was tested.** Every number in an answer is looked up in the prompt that produced it. As a control, the same numbers are looked up in the prompts of *other* answers, to see how often a match happens by chance.

## 3. Impact — potential & realized

**Realized**

| Measure | Result | 95% interval |
|---|---|---|
| Right analysis chosen, 99 real questions | 93.9% | 87.4–97.2 |
| Same, before the author revised some labels | 88.9% | 81.2–93.7 |
| Numbers traced to the right prompt, 3,595 claims | 99.2% | 98.8–99.5 |
| Same numbers "traced" to other prompts (control) | 40.7% | Not reported |
| Control, stricter rule and 3+ digits only | 18.7% (own prompt: 98.9%) | Not reported |

- Median response time was 56 seconds, mostly model writing time.
- Usage from June to August 2026: 341 questions from 27 users, with 95.6% succeeding. Table-based analysis served 92.6% of the successful ones.

**Not measured, as the paper states**

- Whether the extracted labels are accurate.
- Whether answers are useful to readers.
- Whether the system beats a simpler option, such as generated SQL over the same enriched table.

**Other limits stated.** One reviewer set the reference labels, some after seeing results. The transcript-search layer was switched off during the evaluation.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a sound division of labour, unusually candid about the measurement it has not done

**What is new.** Precomputing structure from text is an established idea. The contribution is operational detail at scale, plus one evaluation idea worth copying: the mismatched-prompt control.

**That control is the best part.** "99.2% of numbers are grounded" sounds conclusive. Yet 40.7% of the same numbers also match prompts they never came from, because long prompts contain many numbers. Any grounding metric should come with its chance rate.

**The risk to keep in view.** Exact arithmetic on unverified labels looks more trustworthy than it is. If the model finds "pricing objections" more readily in one language or region, every chart inherits that bias with perfect precision. The corpus also spans several model generations, so a trend may partly be a change of labeller.

**Scale check.** Enriching 1.59 million conversations served 27 users asking 341 questions in a quarter. The case may rest on the reusable table more than on the chat interface.

**What to do on Monday.** If you have an AI-labelled column in a dashboard, take 200 rows stratified by segment and time, have two people label them, and publish the error rates next to the metric. Then correct the headline share for those errors.

### Similar / related work

- [**Inside Vera, DoorDash's Data Agent**](2026-09-18-doordash-vera-data-agent.md) (in this bank) — answers similar questions by querying at run time instead of precomputing
- [**Part 1: Grading an analytics agent like an exam**](2026-12-11-grab-grading-analytics-agent-exam.md) (in this bank) — a fuller recipe for checking whether answers are right
- [**Chat-First Data Analytics**](https://arxiv.org/abs/2612.11415) — the same split between model and computation, applied to econometrics tools

### Jargon buster

- **Structured extraction** — Having a model fill in fixed fields, such as sentiment = negative, instead of writing free text.
- **Text-to-SQL** — Turning a plain-language question into a database query.
- **Retrieval-augmented generation (RAG)** — Answering from a few passages found by search.
- **Grounding** — Whether a statement can be traced to supplied evidence. A grounded number can still be wrong.
- **Data contract** — A published promise about a table's fields, meaning and quality.
- **Control (in evaluation)** — A comparison that shows what score you would get by chance.
