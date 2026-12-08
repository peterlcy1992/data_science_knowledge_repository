---
id: expedia-egen-agent-platform-evals
title: "How Expedia Group Builds, Ships and Operates AI Agents with Sira"
source: "Expedia Group Tech Blog"
url: "https://medium.com/expedia-group-tech/how-expedia-group-builds-ships-and-operates-ai-agents-with-sira-6dae2ee92067"
published: "2026-12"
added: "2026-12-08"
category: llm-genai
tags: [ai-agents, agent-platform, mcp, a2a, llm-proxy, llm-as-judge, judge-calibration, evals, responsible-ai, rag, expedia]
novelty: 3
sourced_via: "full-text fetch"
---

# How Expedia Group Builds, Ships and Operates AI Agents with Sira

**Source:** [Expedia Group Tech Blog](https://medium.com/expedia-group-tech/how-expedia-group-builds-ships-and-operates-ai-agents-with-sira-6dae2ee92067) · Published 2026-12 · Added 2026-12-08
**Category:** LLMs & Generative AI · **Tags:** `ai-agents`, `agent-platform`, `mcp`, `a2a`, `llm-proxy`, `llm-as-judge`, `judge-calibration`, `evals`, `responsible-ai`, `rag`, `expedia`

## TL;DR

Expedia describes its internal agent platform. The feed headline calls it Sira, while the body consistently calls it EGen. The platform is built around one bet: open source and open protocols, with every layer swappable. It has one governed LLM proxy, a GenBond SDK with adapters for LangChain, Strands and LlamaIndex, MCP and A2A behind an AI gateway, and an AI Registry that grades every MCP server A–F weekly. Its most DS-relevant rule is "evals are the spec": product managers define eval criteria first, and LLM judges count only once they match human labels closely enough. The Property Expert agent gets 41% more answers right on grounded Q&A evals than the RAG feature it replaced, and delivers the first answer 25% sooner.

## 1. Business context

- **Churn is the problem.** Expedia teams' preferred agent framework "has changed multiple times" in two years, as MCP became the de facto tool standard, A2A followed, and skills and filesystems reframed context management. A platform tied to one framework or provider "is out of date within months".
- **Governance first.** Every AI project, including every agent, goes through Responsible AI intake and gets a risk rating before code is written. The tier decides the controls, release checks and human review. Low-risk internal helpers are often auto-approved.
- **Agents in production.** Travellers ask about a hotel before booking, and partners and employees use agents inside their existing tools.

## 2. Technical details

- **Stack.** Models (frontier providers plus self-hosted, fine-tuned open models) sit under an **LLM Proxy**, the single path for every model call, which carries the baseline safety controls. Above that is the agent runtime (the **GenBond** Python SDK, moving toward Agent Sandbox runtimes), then an **AI gateway** brokering MCP and A2A, and an **AI Registry** catalogue.
- **Protocols over frameworks.** MCP for tools and data, A2A for agent-to-agent calls, AG-UI for streaming agent output to UIs, OpenTelemetry for tracing. "Protocols outlive frameworks."
- **Paved road.** A coding-assistant plugin scaffolds a GenBond agent, wires it to the proxy and starts Responsible AI registration "in minutes". Templates create the repo, Dockerfile, CI/CD and a draft agent card, and tracing is on from the first request.
- **Registry.** Every MCP server must be registered before anyone can call it. Each gets an automated A–F grade across eight dimensions, refreshed weekly, plus a security scan at registration and daily after that, with automatic disabling on critical findings. The registry exposes a read-only MCP server for coding assistants.
- **Evals.** Product managers define criteria (Q&A grounding, pricing accuracy, location relevance, safety) before optimisation. Heuristic and statistical scorers handle objective checks such as tool calls, errors and bounds. LLM judges handle groundedness, completeness and voice. A central annotation team labels production traces, and a judge counts only once it passes a calibration standard against those labels.
- **Release tollgates (risk-tiered).** RAI registration, eval suite, observability, cost and latency assessment, guardrails, circuit breaker and an online evaluation plan. Production traces flow back into eval datasets.
- **Property Expert.** A conversational agent on Hotels.com and Expedia property pages. It pulls reviews, images, nearby places and activities over MCP, with guardrailed web search as a fallback, and streams answers over AG-UI. It replaced a RAG-based Q&A feature.

## 3. Impact — potential & realized

**Realized (reported by the source).**

Property Expert versus the RAG feature it replaced: 41% more answers right on Expedia's grounded Q&A evals, and travellers see the first answer 25% sooner. The post also says teams can begin testing agents "in weeks rather than quarters". It gives no online A/B results or judge-agreement figures.

**Potential.** Swapping a model or framework becomes an hours-long change gated by calibrated evals. A graded registry encourages reuse over rebuilding. The recommended order for others: govern by risk, put every call behind one proxy, standardise interfaces not frameworks, make the registry the first stop, and calibrate judges against experts.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A sensible agent-platform reference architecture; the judge-calibration gate is the part that matters for DS

Most of this is platform engineering that many companies are converging on: a proxy, MCP and A2A, a registry, tollgates. The data-science content is the evaluation discipline. Evals are written before optimisation, objective checks are separated from judgment calls, and an LLM judge must agree with human labels before its scores count. That is the right instinct, but the post doesn't say what the calibration standard is (agreement rate? kappa? per-dimension?) or how drift is monitored. The 41% figure is on offline evals, not an online test. Note the naming inconsistency (Sira in the headline, EGen in the body). We kept the published title.

### Similar / related work

- [**Monitoring Production Agent Lifecycle with AWS DevOps Agent and AgentCore Evaluations**](2026-09-12-aws-devops-agent-agentcore-evaluations-monitoring.md) (in this bank) — production agent evaluation and monitoring from AWS's side.
- [**Announcing the Databricks Big Book of AgentOps**](2026-09-07-databricks-big-book-agentops.md) (in this bank) — a vendor playbook covering the same governance and evaluation lifecycle.
- [**Cart Assistant: Agentic Grocery Shopping on Uber Eats**](2026-10-12-uber-cart-assistant-agentic-grocery-shopping.md) (in this bank) — another consumer-facing commerce agent, with its own evaluation story.

### Jargon buster

- **MCP (Model Context Protocol)** — An open protocol for exposing tools and data to LLM agents in a standard way.
- **A2A (Agent2Agent)** — An open protocol for one agent to delegate tasks to another, regardless of framework.
- **LLM proxy** — A single gateway all model calls pass through, enforcing policy, safety controls and observability.
- **LLM-as-judge calibration** — Checking that an LLM grader's scores agree with human labels before using it to evaluate systems.
- **RAG** — Retrieval-augmented generation: answering from retrieved documents. Here, the older approach the agent replaced.
