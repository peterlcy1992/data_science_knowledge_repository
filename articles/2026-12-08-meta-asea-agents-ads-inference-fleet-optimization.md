---
id: meta-asea-agents-ads-inference-fleet-optimization
title: "From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta"
source: "Meta Engineering"
url: "https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/"
published: "2026-12"
added: "2026-12-08"
category: ml-infra-serving
tags: [ai-agents, agentic-ops, capacity-optimization, autoscaling, load-balancing, inference-serving, human-in-the-loop, canary, staged-rollout, domain-skills, ads-ranking, meta]
novelty: 4
sourced_via: "full-text fetch"
---

# From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta

**Source:** [Meta Engineering](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/) · Published 2026-12 · Added 2026-12-08
**Category:** ML Infrastructure & Serving · **Tags:** `ai-agents`, `agentic-ops`, `capacity-optimization`, `autoscaling`, `load-balancing`, `inference-serving`, `human-in-the-loop`, `canary`, `staged-rollout`, `domain-skills`, `ads-ranking`, `meta`

## TL;DR

Meta's Ads Serving Efficiency Agent (ASEA) is an orchestration agent with sub-agents for autoscaling, load balancing, deployment retirement and regression detection. It investigates the ads inference fleet and drafts capacity changes. Engineers approve every change, and each rolls out through monitored canaries. In its first four months ASEA "contributed to about two-thirds" of the ads inference service's capacity efficiency target. It also helped one team launch a ranking model with about 2x compute per request on roughly its predecessor's footprint. Meta's main lesson: "Agents find efficiencies faster than we can prove them safe." Validation, not discovery, is now the bottleneck.

## 1. Business context

- **Why efficiency drifts.** Fleets need headroom, but the boundary between necessary headroom and stranded capacity moves as models, hardware and traffic change. An architecture change can turn an accelerator-bound deployment into a CPU-bound one, leaving its scaling policy tracking the wrong metric. Long scale-down windows, uneven routing and idle deployments add up.
- **Conservative defaults** sized for the most demanding models "quietly strand capacity", and hand-tuned values go stale quickly.
- **Why agents fit.** The work is *read-intensive* (evidence from many systems), *pattern-driven and parallel* (encodable as domain skills, run across the fleet) and *verifiable* (deployment size, health and reclaimed capacity). "If a result can't be checked, the task can't be safely delegated."

## 2. Technical details

- **Layer 1, unified data substrate.** One view of capacity allocations, latency, routing, load tests, autoscaling behaviour, utilisation and serving configs.
- **Layer 2, encoded domain skills.** Each skill specifies which signals to query, how to evaluate them, what to output, and *when not to recommend a change*. Example: low compute utilisation doesn't justify cutting capacity if memory bandwidth limits throughput.
- **Layer 3, orchestration under bounded authority.** ASEA prioritises deployments by potential impact and calls sub-agents. No agent can change production. Engineers approve, and approved changes roll out through canaries that engineers monitor and can roll back.
- **Autoscaling workflow.** Tunes the load metric (CPU, memory bandwidth, accelerator, power, network, latency target), the scale-up and scale-down thresholds (from load tests that saturate hosts) and the scale-down window (from historical traffic). It traces the configuration layers that actually control capacity and declines to propose a change if saturation risk exists.
- **Load balancing.** Picks a per-workload balancing signal. Outstanding work normalised by machine capacity can beat average CPU. Illustratively, removing the hot tail cuts p95 utilisation from 80% to 60%.
- **Retirement.** Missing traffic is "a signal, not proof". Retiring a deployment requires near-zero utilisation across nearly all samples over a multi-week window, zero traffic on two independent telemetry streams, and allocated replicas still held. New deployments are excluded, and the owner approves.
- **Regression detection.** Maps each production config change to its deployment and compares demand before and after, accounting for ordinary traffic variation.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **Capacity target.** About two-thirds of the ads inference service's capacity efficiency target in the first four months.
- **Case study.** A ranking model needing about 2x compute per request was found to use under 25% of its latency budget. Two changes followed: coalescing concurrent requests into larger batches, and a model-specific autoscaling policy that shortened the scale-down window from 6 hours to 1 hour. Together they cut required serving capacity by about 50% versus a naive deployment, so the model launched on roughly its predecessor's footprint.
- **Other effects.** Retirement reclaimed stranded accelerator and CPU capacity (no figure given). Several figures in the post are labelled illustrative.

**Potential.** Meta is building a deterministic, staged production validation system. An agent or engineer submits a narrowly scoped patch with its *expected outcome*. Independent systems estimate exposure, build staged tests that expand only after predefined health and performance criteria pass, prevent conflicting tests and cap aggregate fleet exposure. The proposing agent never defines its own safeguards or judges its own success. Validation outcomes will then feed back into the domain skills.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Agentic ops with a lesson about measurement: the bottleneck is proving the change works

The agent architecture (data layer, skills, sub-agents, human approval) is now a familiar pattern. What stands out is the honesty of the conclusion: once proposals are cheap, the scarce resource is *validated causal evidence that a change is safe*. That is a data-science problem. The planned validation system is in effect an experimentation platform for config changes, with pre-registered expected outcomes, staged exposure, stopping rules and independence between proposer and judge. The skill design is also good practice for any LLM-assisted analysis: encode the conditions under which *not* to act, and how to derive values rather than the values themselves. Caveats: the efficiency claims are relative to an internal target and a "naive" baseline, so there are no absolute capacity numbers, and several figures are illustrative.

### Similar / related work

- [**Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models**](2026-11-20-meta-cost-aware-agentic-feature-optimization-fleet-ranking.md) (in this bank) — Meta's agents optimising features under a cost budget; same fleet, the modelling side instead of serving.
- [**RecSys Factory: Bounding LLM Agent Autonomy to Decision Points in the Industrial Recommender Lifecycle**](2026-10-01-arxiv-recsys-factory-bounded-llm-agent-autonomy.md) (in this bank) — the same "bounded authority, human at decision points" principle applied across the recsys lifecycle.
- [**Automating Risk Model Retrain Loop with Agentic Skills**](2026-09-17-coinbase-agentic-risk-model-retrain-loop.md) (in this bank) — Coinbase encodes ML-ops expertise as agent skills, with human sign-off.

### Jargon buster

- **Autoscaling policy** — Rules for adding or releasing replicas: which load metric to watch, the thresholds, and how long to wait before scaling down.
- **Scale-down window** — How long recent peak demand keeps capacity in place. Too long and capacity stays elevated after the peak.
- **Canary** — Rolling a change to a small slice of production first and watching health metrics before expanding.
- **Domain skill** — A packaged instruction set telling an agent which data to read, how to interpret it and when not to act.
- **p95 utilisation** — The 95th-percentile load across replicas. Capacity must cover the busiest replicas, not the average one.
