---
id: arxiv-deterministic-by-design-production-travel-agent
title: "Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent"
source: "arXiv (cs.AI) — Anantharaman Janakiraman"
url: "https://arxiv.org/abs/2612.40356"
published: "2026-12"
added: "2026-12-28"
category: llm-genai
tags: [llm-agents, agent-evaluation, llm-as-judge, simulated-users, guardrails, tool-use, measurement-error, production, travel]
novelty: 4
sourced_via: "full-text fetch"
---

# Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent

**Source:** [arXiv (cs.AI) — Anantharaman Janakiraman](https://arxiv.org/abs/2612.40356) · Published 2026-12 · Added 2026-12-28
**Category:** LLMs & Generative AI · **Tags:** `llm-agents`, `agent-evaluation`, `llm-as-judge`, `simulated-users`, `guardrails`, `tool-use`, `measurement-error`, `production`, `travel`

## TL;DR

This is a candid field report on a travel-planning chat agent, live as an internal pilot inside a large online travel platform that the paper does not name. The rule it was rebuilt around: the language model interprets and writes, while code decides everything that must be right, such as currency, totals and filters. In eight days, simulated travelers held 696 conversations and an AI judge raised 223 problems. On review, 121 were real. The most useful section lists the times the team's own measurements were wrong.

## 1. Business context

- **The gap.** A chat agent will plan a believable trip on the first try. Staying correct for months against live inventory is much harder.
- **Failures that did not look like failures**
  - For three weeks, travelers asking for flights to London or Rome were told flight search was unavailable. The model had sent a city code where the supplier expected an airport code.
  - In one week, more than a quarter of car searches came back in pounds or euros, because the model had filled in an optional currency field.
- **First attempt.** The team added sentences to the prompt. The fixes did not hold, and in the flight case an instruction made things worse.

## 2. Technical details

**The system.** One tool-calling agent built on LangChain's Deep Agents and LangGraph, with 50 tools. It never charges a card or holds inventory.

**What code now owns**

- *Arguments with a knowable right answer.* Currency comes from configuration. City codes are swapped for airports. Filters are checked against the supplier's own list.
- *Shared data.* Results are cleaned once, before either the model or the screen sees them, so text and cards cannot disagree.
- *Lasting records.* Trip totals are computed. Memory is written by code from tags the model proposes.

**A limit they learned by breaking it.** Code must not interpret the traveler's words. Three keyword-style rules were removed or rejected. One would not accept "let's pick the first one" as a choice.

**Four layers of evaluation**

| Layer | Who plays the traveler | Who decides | Size |
|---|---|---|---|
| Offline tests | Recorded data | Fixed checks | 6,123 tests |
| Golden cases | Scripted requests | Code (84), AI judge (52) | 136 cases |
| Simulated travelers | A model with a persona | AI judge, then review | 696 conversations in 8 days |
| Real conversations | Pilot users | Automatic rules; AI judge, then review | A sample of turns |

## 3. Impact — potential & realized

**Realized: where fixes land.** Of 308 merged fixes to the agent's behaviour, 80% changed only code and 2% changed only instruction text. The code-only share was 91% in December.

**Realized: simulated travelers**

- 223 findings, 121 confirmed as real defects, 65 of those fixed.
- Repeating did not mean real. Of 118 findings that showed up again on a second run, 52 were not defects. More than half of the 97 that did not repeat were real.

**Realized: when the measurement was wrong**

| What the dashboard said | What had happened |
|---|---|
| Every judged score was 0.00 | The judge's model name was refused, and errors were scored as zero |
| The agent was inventing facts (0.69 and 0.25) | The judge saw only 3,000 characters of each result; the agent had seen more. Scores rose to 0.87 and 0.75 |
| Tool selection fell from 0.89 to 0.56 | Test cases named September dates, which had passed by November |
| Groundedness fell to 0.41 | Health checks were being scored too; real turns scored 0.83 or better |

- **Unused tools change behaviour.** Adding one tool that was never called cut direct checkouts from 43 of 48 runs to 26 of 48. An unrelated placebo tool showed a similar direction.
- **Judges wobble.** Between two test runs, close to one in four judged cases changed score with the same or nearly the same reply.

**Limits stated by the author.** One system, with one main author who also wrote the rules and made the measurements. A small internal pilot. No controlled comparison with a prompt-first design. Coding agents did much of the review behind the "real defect" count, and about a quarter of its labels were marked as arguable or had changed. The latest golden-case run still fails a gate.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — the design rule is sensible; the honest error log is rare

**Why it scores a 4.** "Put guarantees in code" is good advice that others have given. Few teams publish a table of the times their own dashboards misled them, and that is the part a data scientist can use today.

**The pattern in that table.** Nearly every failure is a missing or mismatched input quietly recorded as a bad score. A refused call, an empty reply and a truncated page are missing data, not zeros.

**Caveats**

- *"80% of fixes changed only code" is not proof the rule works.* A team that believes in code fixes will write code fixes. The author says as much about the lack of a comparison.
- *Missed defects are unknown.* Review measured how often the judge was wrong when it failed a conversation, not how often it passed a bad one.

**What to do on Monday.** Check three things in your own AI evaluation. Does the judge see everything the model saw? Are failed judge calls dropped instead of scored zero? Do any test cases contain fixed dates? Then hand-review a sample of the *passes*.

### Similar / related work

- [**A Simulation and Evaluation Flywheel to Develop LLM Chatbots**](2026-09-18-doordash-simulation-evaluation-flywheel-llm-chatbots.md) (in this bank) — simulated customers used to test a support chatbot
- [**How Expedia Group Builds, Ships and Operates AI Agents with Sira**](2026-12-08-expedia-egen-agent-platform-evals.md) (in this bank) — evaluation-first agent development at a travel company
- [**Lessons from 12 Evals: Where They Break and What to Measure Instead**](2026-11-27-eugeneyan-lessons-from-12-evals-public-evals.md) (in this bank) — common ways evaluations mislead

### Jargon buster

- **Tool call** — The model asking a program to do something, such as search flights.
- **AI judge (LLM-as-a-judge)** — A second model that grades the first one's output.
- **Golden cases** — A fixed set of test requests with known expectations.
- **Groundedness** — Whether a reply is supported by the information the model was given.
- **Placebo tool** — An irrelevant tool added only to see whether adding *anything* changes behaviour.
