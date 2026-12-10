---
id: databricks-unity-gateway-smart-router-coding-agents
title: "How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router"
source: "Databricks Blog"
url: "https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router"
published: "2026-12"
added: "2026-12-10"
category: llm-genai
tags: [model-routing, llm-router, coding-agents, cost-quality-tradeoff, pareto-frontier, crossover-design, online-experimentation, agent-evaluation, llm-cost, multi-model]
novelty: 3
sourced_via: "full-text fetch"
---

# How we cut our coding agent costs by 50% in production with Unity Gateway Smart Router

**Source:** [Databricks Blog](https://www.databricks.com/blog/how-we-cut-our-coding-agent-costs-50-production-unity-gateway-smart-router) · Published 2026-12 · Added 2026-12-10
**Category:** LLM & GenAI · **Tags:** `model-routing`, `llm-router`, `coding-agents`, `cost-quality-tradeoff`, `pareto-frontier`, `crossover-design`, `online-experimentation`, `agent-evaluation`, `llm-cost`, `multi-model`

## TL;DR

Databricks describes Unity Gateway Smart Router, a model router for coding agents such as Claude Code and Codex. It routes each piece of work across many approved models instead of sending everything to one frontier model. Databricks reports that internally it cut coding-agent costs "by up to 50%" with "no drop in code quality or developer productivity". The evidence is a two-week randomized crossover study with nearly 800 engineers. Offline, Databricks says the router matched or beat every frontier model on its internal benchmark at 94% lower cost per task than Opus 5.5. The routing strategy is kept current by an agent research loop that re-optimises it as new models ship. This is a vendor product post: all numbers below are Databricks' own claims, and the post gives few evaluation details.

## 1. Business context

- **Spend is growing fast.** Databricks says that across thousands of enterprises in its Databricks AI Index, the median user's AI spend has grown 10x since July. Customers want to widen coding-agent access and run "software factories" that work on projects for days, and cost is what holds them back.
- **Over-provisioning is the stated cause.** Most teams use the most capable frontier model for every task. In Databricks' own usage, **82% of sessions ran on a frontier model**, even though Databricks says **only 12% of sessions demand the most capable model**. The post does not say how that 12% was determined.
- **Why existing routers disappoint, per Databricks.** Routers "promise 50 to 80% savings", but in production most teams don't see real savings, and engineers see quality drop. The frontier also shifts with model releases "every week", so a router built a month ago soon feels outdated, and engineers who want the latest model drop it.
- **The bet.** There are three design choices:
  1. A continuous improvement loop that re-evaluates models and routing strategies.
  2. Tuning on real internal engineering tasks rather than public benchmarks.
  3. "Multi-AI by design": it runs inside existing harnesses and routes across any approved model from any provider.

## 2. Technical details

**Routing scope**
- The router sits in Unity Gateway, in front of coding harnesses (Claude Code and Codex are named). It routes across frontier models, open-weight models and a customer's own models. Admins choose which models are approved.
- The post's worked example shows routing *within* a session. In one production-incident investigation, **Opus 5.5** "led the session". It sent **GPT-6.1 Terra** through metrics and dashboards while **GLM-5.3 Flash** queried logs in parallel. Opus then weighed both findings, and GLM-5.3 Flash took the next round of exploration. Frontier judgment is kept for the high-stakes steps, and cheaper models do "most of the legwork".
- The post does **not** describe the router's decision mechanism: what features it uses, whether it decides per turn, per sub-task or per session, or what model makes the decision. It refers to versioned routing **"recipes"**, and teams can write their own.

**Continuous improvement loop**
- Databricks says new frontier models launch "roughly every five days".
- Offline headroom claim: routing across the **17 latest models**, instead of relying on the best single model, raised *achievable* task success from **72.6% to 87.6%**. Cost per task fell from **$3.61 to $0.35**. "Achievable" suggests an upper bound (something like oracle routing), but the post does not define it.
- A "self-improving research agent loop" proposes and screens router designs. In one run it ran for **40 hours**, proposed and screened **~1.3 million ideas**, and **10 candidates** cleared every qualification gate and beat the production router. The agents also "caught and fixed bugs in their own evaluation tooling". The qualification gates are not described.
- Winning ideas are reviewed by people and turned into the next routing recipe. Databricks says the recipe cadence runs faster than the model release cycle.

**Benchmark construction**
- Databricks argues public coding benchmarks are being saturated as models train on them. Its internal benchmark comes from real sessions: thousands of engineers run coding agents through Unity Gateway on a multi-million-line codebase. Those sessions are captured and turned into **replayable tasks with the tools and MCP calls each used**. The benchmark grows as new kinds of work arrive.
- The post does not disclose the task count, how "task success" is judged on replayed tasks, or how routing decisions are kept separate from the data used to tune them (train/test hygiene).

**Offline results (all as reported by Databricks)**
- *Internal benchmark:* matched or beat every frontier model tested on task success, at **94% lower cost per task than Opus 5.5**. It scored **>6 percentage points** above **OpenRouter Auto-Code** at **70% lower cost**.
- *Headline public claim:* on Terminal-Bench 4.1 and SWE Atlas Q&A, it "scores **30.2 points above the frontier** at **71% lower cost than Opus 5.5**". The post does not define "above the frontier" precisely.
- *Claude Code, combined:* **+22.4 pp** over **Gemini 4 Carbon** ("one of the highest-scoring fixed models") at **87% lower reported cost**.
- *Codex:* beat every frontier model tested and OpenRouter Auto-Code. It scored **+12 pp** over **GPT 6.2 Astra** at **85% lower cost**.
- *Traffic mix:* **43%** of tasks went to open-weight models in Claude Code and **38%** in Codex. Databricks says competing routers relied more heavily on proprietary models.
- No confidence intervals, run counts or per-benchmark breakdowns are given.

**Online evaluation**
- Design: a **two-week randomized crossover** across **nearly 800 engineers**. Each spent one week with routing on and one week without, "so every engineer served as their own control".
- Cost outcomes: "the longest sessions cost nearly half as much". "Typical interactive sessions cost more than a third less". The headline is "up to 50%".
- Quality outcomes: "neither developer feedback nor workflow metrics showed any measurable drop in code quality or productivity". The post does not name the workflow metrics, the feedback instrument, the effect sizes or intervals, or a non-inferiority margin. "No measurable drop" is a claim of no detected difference, not a shown equivalence.
- Engineers opted out of **fewer than 2% of sessions**, and "most engineers never noticed the router at all".

## 3. Impact — potential & realized

**Realized (Databricks-reported)**
- Internal coding-agent costs cut by up to 50%: longest sessions nearly halved, typical interactive sessions down by more than a third.
- No measurable quality or productivity drop on the (unspecified) feedback and workflow metrics; under 2% session opt-out.
- Offline: 94% lower cost per task than Opus 5.5 at matched or better success (internal benchmark). +22.4 pp vs Gemini 4 Carbon at 87% lower cost (Claude Code). +12 pp vs GPT 6.2 Astra at 85% lower cost (Codex).

**Potential**
- The product is offered through Unity Gateway. Admins set routing once for many teams. Developers and admins see which models did the work and how much was saved. Teams can tune their own recipes.
- Spreading traffic onto open-weight models (38–43% of tasks) gives buyers more choice across providers and price tiers.
- The bigger idea is a router that is re-tuned continuously against a benchmark built from replayed production sessions. If it works as described, it removes the "router goes stale" failure the post names.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — solid production engineering with a genuinely good online test, but the router itself is a black box

- **What's actually notable is the measurement, not the router.** Most router write-ups stop at offline benchmark curves. Databricks ran a **within-subject randomized crossover on ~800 engineers**. That is the right design for this question: developer-to-developer variance in session length and cost is huge, and using each person as their own control removes most of it. It is the main reason to take the 50% claim more seriously than a typical vendor number.
- **What's missing is what a DS reader would need to trust it.**
  - Period and carryover effects. Was the order randomized, and does week 1 change behaviour in week 2?
  - Whether "up to 50%" is a mean, a subgroup (the longest sessions) or a best case.
  - Intervals on cost.
  - Above all, how quality was operationalised. "No measurable drop" on unnamed workflow metrics over one week per arm is weak evidence. With ~800 people and noisy metrics such as PR throughput or revert rate, the test may simply have lacked power to see a few-percent quality drop. The right framing is a **pre-registered non-inferiority test** with a stated margin on named guardrails: revert or rollback rate, CI failure rate, review iterations, task completion. Low opt-out (<2%) is a nice revealed-preference signal, but it partly measures how noticeable the router is, not how good the code is.
- **How I'd measure a router (the DS lesson here).**
  1. **Plot the cost–quality Pareto frontier**, not single comparisons. "+22.4 pp over Gemini 4 Carbon at 87% lower cost" is one point. A frontier plot shows whether the router dominates every fixed model across budgets. Report the gap to an **oracle router** (the 87.6% "achievable" figure looks like one) so you know how much headroom is left.
  2. **Keep tuning and evaluation tasks strictly separate.** An agent loop that screens ~1.3M ideas against a benchmark is a large multiple-comparisons and overfitting risk. The 10 survivors need a fresh, held-out slice of sessions, ideally from a later time period, because the task mix drifts.
  3. **Measure online with variance reduction and guardrails.** The crossover is good; adding CUPED-style pre-period covariates and reporting cost *and* quality intervals would make it much better. Replayed-session benchmarks are a useful offline proxy, but whether offline gains carry over to online results should itself be tracked from recipe to recipe.
- **Who copies it.** Every platform running coding agents at scale (compare Uber's cost decomposition) will build some version of this. The reusable parts are replaying production sessions as a living benchmark and running a crossover rollout. The research-agent loop is interesting but too thinly described to judge.

### Similar / related work

- [**Running a Software Factory Efficiently at Uber Scale**](2026-09-01-uber-software-factory-efficient-agent-cost.md) (in this bank) — Uber's engineering write-up breaks coding-agent spend into users × sessions × turns × requests × tokens × price and names benchmark-driven model routing as one lever. It is the closest production peer to this post.
- [**Policy Learning via Active Preference Collection with Applications to AI Prompt Routing**](2026-11-30-arxiv-active-preference-collection-llm-prompt-routing.md) (in this bank) — a theory-plus-simulation paper, with benchmark experiments on MT-Bench and Chatbot Arena data. It covers how to spend a fixed comparison budget to learn a per-prompt routing policy with regret guarantees: the statistical side of the problem Databricks handles with an agent loop.
- [**Inference After Coding Agents**](2026-11-18-arxiv-inference-after-coding-agents-selective-replay.md) (in this bank) — a simulation study showing that agents searching over analyses inflate false positives, corrected by replaying the agent on subsamples. It is relevant to the risk of screening ~1.3M router ideas against one benchmark.
- [**How We Eliminated $1M/Year of Wasted AI Agent Spend in One Hour**](2026-09-02-databricks-agent-cost-tracing-mcp.md) (in this bank) — an earlier Databricks post using Unity Gateway traces of MCP tool calls to find wasted agent spend. It shows the same gateway telemetry that makes session capture and replay possible.

### Jargon buster

- **Model router** — a layer that intercepts each request (or sub-task) and decides which LLM should handle it, trading cost against expected quality.
- **Pareto frontier (cost–quality)** — the set of options where you can't get higher quality without paying more. A router "sets a new frontier" if it reaches quality/cost points no single model reaches.
- **Randomized crossover study** — each participant experiences both conditions (here, one week with routing and one without), so each person serves as their own control. This cuts between-person noise, but you have to watch for order and carryover effects.
- **Oracle routing / achievable success** — the score you'd get if you always picked the best model for each task with hindsight. It is an upper bound on what any real router can reach.
- **Non-inferiority test** — a test that shows a new option is "not worse than the old one by more than margin δ". It is the correct way to back a "no drop in quality" claim, rather than relying on a non-significant difference.
