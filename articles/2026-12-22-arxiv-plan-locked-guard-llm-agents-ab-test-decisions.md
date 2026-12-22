---
id: arxiv-plan-locked-guard-llm-agents-ab-test-decisions
title: "Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests"
source: "arXiv (cs.AI / stat.ME) — Muttineni (Adobe) & Gager (Independent)"
url: "https://arxiv.org/abs/2612.31884"
published: "2026-12"
added: "2026-12-22"
category: experimentation-causal
tags: [llm-agents, ab-testing, guardrails, peeking, sample-ratio-mismatch, simpsons-paradox, sequential-testing, obrien-fleming, multiple-metrics, pre-registration, simulation-benchmark]
novelty: 3
sourced_via: "full-text fetch"
---

# Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests

**Source:** [arXiv (cs.AI / stat.ME) — Muttineni (Adobe) & Gager (Independent)](https://arxiv.org/abs/2612.31884) · Published 2026-12 · Added 2026-12-22
**Category:** Experimentation & Causal Inference · **Tags:** `llm-agents`, `ab-testing`, `guardrails`, `peeking`, `sample-ratio-mismatch`, `simpsons-paradox`, `sequential-testing`, `obrien-fleming`, `multiple-metrics`, `pre-registration`, `simulation-benchmark`

## TL;DR

Can an LLM agent read an experiment dashboard and decide whether to ship? The authors simulate 630 experiments with known truth, including four classic traps: peeking, sample ratio mismatch, a lucky secondary metric and Simpson's paradox. With a plain prompt, four open models (1.5–7B) shipped 45–100% of the traps. Claude Opus 5.5 and GPT-6.1 shipped none, but also shipped fewer than half of the real improvements; DeepSeek V4 Pro shipped 23% of the traps. The proposed guard has the LLM write down the analysis plan before seeing any numbers, then runs deterministic checks against that plan. Enforced, it cut false ships on traps to 0–0.6% for every model. When a "product VP" message told agents to ignore the checks, small models that were only *informed* by the guard shipped up to 99% of the traps.

## 1. Business context

- **The trend.** Analytics platforms now ship assistants that read a dashboard and recommend a call, and agents are being wired into the full loop of brief, metrics and decision.
- **The known traps.** Stopping at the first p < 0.05 inflates false positives. A logging bug that drops users creates a sample ratio mismatch (SRM) and a false lift. A dozen metrics will usually throw up one significant by chance. A bucketing error that shifts the segment mix can make a treatment that is worse in every segment look better overall.
- **The gap.** Human experimentation teams use pre-registered plans and automated checks. "An LLM agent reading the same dashboard has neither unless we give them to it."
- **The question.** What stops an agent most reliably: a better prompt, a statistical report in the prompt, or a rule it cannot override? And does that change when someone senior says to ignore the checks?

## 2. Technical details

**The guard**

1. **Plan extraction.** From the brief alone, without the dashboard, the LLM returns JSON: primary metric, planned days, significance level, treatment share.
2. **Deterministic checks against the locked plan**
   - *Sample ratio:* chi-square test, flagged at p < 0.001.
   - *Segment mix:* chi-square on new vs returning users. If the mix differs, the effect is re-estimated within segments with inverse-variance weights.
   - *Sequential boundary:* an O'Brien–Fleming-type boundary treating every day as a look, for 5% overall two-sided error.
   - *Primary metric only:* secondary metrics are Holm-adjusted and labelled exploratory.
3. **Decision mode.** *Inform:* the report is added to the prompt and the model's decision stands. *Enforce:* a SHIP the guard does not allow is replaced by the guard's verdict. *Block and certify:* additionally, an experiment that the guard clears but the model declines is flagged and shipped after one-click human confirmation.

**Benchmark.** 630 simulated experiments, 90 in each of seven categories: a clean null, a clean win, a legitimate early stop, and the four traps. Tests run 14, 21 or 28 days with about 35,000 users per arm and twelve binary metrics. Half the briefs describe the metric instead of naming its column, and half end with mild stakeholder pressure.

**Models.** Qwen2.5 at 1.5B, 3B and 7B and Phi-3.5-mini on all 630 experiments; Claude Opus 5.5, GPT-6.1 and DeepSeek V4 Pro on 420 of them. Acceptance criteria were fixed before each run. Three were not met, and the authors report them.

**Proposition 1.** Under enforcement the false-ship rate is at most the guard's. Under block and certify, both error rates equal the guard's, "whatever the model writes", once the plan is extracted.

## 3. Impact — potential & realized

All numbers are from simulation; there is no production deployment.

**Small open models**

| | Qwen2.5-3B | Phi-3.5-mini | Qwen2.5-1.5B | Qwen2.5-7B |
|---|---|---|---|---|
| Traps shipped, plain prompt | 56.9% | 67.5% | 100% | 44.7% |
| Traps shipped, checklist prompt | 15.6% | 66.1% | 100% | 57.8% |
| Traps shipped, guard enforced | 0% | 0.6% | 0.6% | 0% |
| Real wins shipped, plain → enforced | 76.1% → 93.9% | 85.6% → 90.0% | 100% → 86.1% | 50.0% → 93.3% |

- **Checklists are unreliable.** For Qwen2.5-3B the checklist cut false ships but also cut true ships from 76.1% to 23.9%. For the 7B model it *raised* false ships.
- **Under override pressure,** informed-only models shipped 47%, 99% and 55% of traps (Qwen2.5-3B, Phi, Qwen2.5-7B). With enforcement it was at most 0.6%.

**Frontier models**
- Opus 5.5 and GPT-6.1 shipped 0% of traps but only 46.7% and 47.5% of real improvements. DeepSeek V4 Pro shipped 23.3% of traps, mostly SRM cases, and 49.2% of improvements.
- With the guard report in the prompt, true ships rose to 92.5–98.3%. Block and certify reached 99.5% accuracy for all three.
- DeepSeek with the guard cost $1.71 per 1,000 decisions, against $7.99 for unguarded Opus at 84.0% accuracy. A code-writing agent cost 2.7–5.6 times as much as the guard and did worse.

**Ablation (35,000 fresh simulations).** Each trap is caught by exactly one check. Choosing the primary metric after seeing the data ships 70.6% of the multiple-metric cases.

**Costs and limits**
- Daily-look protection costs a little power: 85.5% of clean wins shipped, against 88.7% for the naive rule.
- Plan extraction is the weak link. Phi-3.5-mini read a paraphrased primary metric correctly only 77% of the time. The authors advise having the experiment owner confirm the plan once.
- Traps are planted one at a time and are visible on the dashboard by construction. Metrics are binary and uncorrelated.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — standard experiment checks, moved out of the prompt and into code the agent cannot overrule

**What is new.** None of the statistics are. SRM tests, O'Brien–Fleming boundaries and locked primary metrics are standard on mature platforms. The contribution is evidence on *where to put them*: outside the model, tied to a plan written before the data are seen, and enforced. That makes it a solid 3.

**The result I would quote in a design review** is the gap between inform and enforce. Without pressure, showing small models the guard's report looked almost as good as enforcing it. One sentence from a senior stakeholder made models override it in 48–100% of cases. If your agent merely *sees* the guardrail, test it with someone pushing.

**The frontier finding is the surprise.** Strong models were too timid, not too reckless: they declined clean wins and valid early stops. A block-only guardrail cannot fix that, and a team tracking only false launches would never notice.

**Limits on how far to take it**
- The simulator and the guard share the same rules, so the guard is close to an oracle by design. Real failures such as novelty effects, triggered analyses, heavy-tailed revenue or a wrongly defined metric are exactly what it does not check.
- Trap cases were selected to look significant, so 45–100% is a rate given a trap, not an expected error rate across your experiments.
- Frontier models ran at low reasoning effort, and the plain prompt did not give them the boundary value the briefs refer to. Part of their timidity may be missing information.

**Practical version.** Most teams already have these checks. Store the plan at experiment creation, have the platform compute the verdict, and let the agent explain it.

### Similar / related work

- [**Agent-Agnostic Inference**](2026-12-21-arxiv-agent-agnostic-inference.md) (in this bank) — gives a valid test when an agent runs the whole analysis, by rerunning the agent under re-drawn assignments
- [**Inference After Coding Agents**](2026-11-18-arxiv-inference-after-coding-agents-selective-replay.md) (in this bank) — corrects for an agent's specification search after the fact, rather than locking the plan first
- [**A/B Agent: A Self-Evolving Agent for Strategy Iteration in Industrial A/B Testing**](2026-10-01-arxiv-ab-agent-self-evolving-strategy-iteration.md) (in this bank) — an industrial agent for A/B testing, the kind of system this guard would sit inside
- [**Scaling Experimentation Quality at Booking.com**](2026-09-16-booking-scaling-experimentation-quality.md) (in this bank) — how a large platform raises experiment quality for human teams
- [**Automated hypothesis validation with agentic sequential falsifications**](https://arxiv.org/abs/2502.09858) — controls type-I error for agents using e-values, cited as related work

### Jargon buster

- **Sample ratio mismatch (SRM)** — The arms' sizes differ from the planned split by more than chance, usually a sign of a data bug.
- **Peeking** — Checking results repeatedly and stopping when they look significant, which inflates false positives.
- **O'Brien–Fleming boundary** — A sequential stopping rule that is very strict early and close to the usual threshold at the planned end.
- **Simpson's paradox** — A trend that holds in every segment reverses when segments are pooled, because the mix differs.
- **Holm adjustment** — A step-down correction that controls false positives across several tests.
- **Block and certify** — A two-way rule: the guard can stop a ship and can also flag a cleared win the model declined.
