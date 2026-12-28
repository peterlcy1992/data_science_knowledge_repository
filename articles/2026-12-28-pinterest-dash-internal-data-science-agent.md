---
id: pinterest-dash-internal-data-science-agent
title: "Building an internal data science agent at Pinterest"
source: "Pinterest Engineering — Rahul Chaudhary"
url: "https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4"
published: "2026-12-11"
added: "2026-12-28"
category: llm-genai
tags: [analytics-agent, data-science-workflow, text-to-sql, context-engineering, self-serve-analytics, metric-definitions, agent-evaluation, mcp]
novelty: 3
sourced_via: "full-text fetch"
---

# Building an internal data science agent at Pinterest

**Source:** [Pinterest Engineering — Rahul Chaudhary](https://medium.com/pinterest-engineering/building-an-internal-data-science-agent-at-pinterest-fa90771b8dd4) · Published 2026-12-11 · Added 2026-12-28
**Category:** LLMs & Generative AI · **Tags:** `analytics-agent`, `data-science-workflow`, `text-to-sql`, `context-engineering`, `self-serve-analytics`, `metric-definitions`, `agent-evaluation`, `mcp`

> Fetching note: the full post text was read from the Pinterest Engineering RSS feed because the Medium page returned 403. Images, and possibly one embedded list, did not come through. The post is from 11 December, outside the usual seven days.

## TL;DR

Pinterest's Core Data Science team built Dash, an agent that works through an analysis step by step: gather context, state assumptions, run small SQL steps, interpret, and write up. It began as a personal project and is now used by more than 350 employees. The post's main lesson is that the model matters less than the working process around it. It reports 88% first-pass accuracy in benchmark evaluations, but does not describe the benchmark.

## 1. Business context

- **The bottleneck.** Getting a trustworthy answer often meant having a data science partner or knowing SQL and the warehouse well.
- **Why it is hard.** There are thousands of tables, and the knowledge of how to use them is spread across catalogs, dashboards, wikis and people.
- **Status.** Dash is being moved into production as Pinterest's official data science agent.

## 2. Technical details

**Six layers**

| Layer | What it does |
|---|---|
| Execution | Runs warehouse SQL and a persistent Python session, one step at a time |
| Context | Looks up existing knowledge before the first expensive query |
| Personalization | Remembers durable lessons and, with opt-in, a profile built from query history |
| Places to use it | Web, Slack, other agents, scheduled jobs, long research runs |
| Finished documents | Turns analyses into reports, spreadsheets and self-updating docs |
| Trust | Shows every query and stated assumption, and logs every request |

**Rules on queries.** Every query must filter its date partition. Results are capped. A failed query must be followed by a change of approach, not a retry. That rule came from logs: blind retries followed schema errors 94% of the time.

**How experts add knowledge.** *Skills* are shareable packages such as an experiment-analysis method. *Projects* store a domain's setup. *Repos* point to team documents on GitHub, read when needed so they do not go stale.

**Assumptions first.** For any non-trivial metric question, the agent states unit, denominator, window, region and filters before the first expensive query. It asks when reasonable readings differ materially.

## 3. Impact — potential & realized

**Realized**

- More than 350 employees have used the tool, across multiple teams.
- 88% first-pass accuracy on end-to-end data tasks in benchmark evaluations, rising to 100% on specific task suites with customized context.
- Weekly metric reviews that took hours now arrive as finished documents, according to the post.

**Not reported.** The size and make-up of the benchmark, how correctness was judged, how often users found errors, and time saved.

**Lessons the author draws.** Context accumulates and helps later users. Trust follows from being able to read every query. Rules that matter must be enforced in code, because prompt instructions "get ignored under pressure".

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a solid blueprint; the accuracy claims need more detail

**What to copy.** Stating the unit, denominator, window and filters before running anything. It is cheap, it prevents the most common metric arguments, and it works just as well for human analysts.

**Where I would be careful**

- *88% means roughly one in eight is wrong first time.* The people a self-serve tool is built for are the least able to spot which one.
- *100% on "specific task suites" with custom context* may partly measure how well the context was fitted to those tasks.
- *Saved lessons can be wrong.* A mistaken metric definition stored once will repeat in every later session. The post does not say how bad ones are found and removed.
- *Usage is not value.* 350 users says nothing about whether decisions improved.

**What to do on Monday.** Write ten questions your team has already answered correctly, including two with an ambiguous denominator. Run them through whatever agent you use, and score the stated assumptions separately from the final number.

### Similar / related work

- [**How Pinterest Improved Analytics Agent Compliance with Loop Engineering**](2026-11-23-pinterest-analytics-agent-loop-engineering.md) (in this bank) — a Pinterest analytics agent, and how its rule-following was tested
- [**Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented Analytics Framework at Production Scale**](2026-12-25-expedia-hybrid-enterprise-data-llm-analytics-framework.md) (in this bank) — conversational analytics at Expedia Group
- [**Chat-First Data Analytics**](https://arxiv.org/abs/2612.11415) — a different design, where the model only picks from pre-validated statistical methods

### Jargon buster

- **Agent** — A language model that can take actions, such as running a query, and use the results.
- **Date partition** — A slice of a table for one day; filtering on it avoids scanning everything.
- **Schema** — The list of a table's columns and their types.
- **Denominator** — What you divide by in a rate, for example all users or only active ones.
- **MCP** — A standard way for AI systems to connect to tools and data.
