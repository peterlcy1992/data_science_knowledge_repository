---
id: arxiv-within-task-hazards-ai-agents-repeated-runs
title: "Within-task hazards of AI agents: what time-horizon curves, repeated runs and step-level outcomes can identify"
source: "arXiv (stat.ME) — Ruiqi Zhao (CUHK-Shenzhen)"
url: "https://arxiv.org/abs/2611.32415"
published: "2026-11"
added: "2026-12-22"
category: statistical-modeling
tags: [survival-analysis, frailty-models, identification, ai-agent-evaluation, time-horizon, metr, repeated-runs, paired-test, preregistration, unobserved-heterogeneity]
novelty: 4
sourced_via: "full-text fetch"
---

# Within-task hazards of AI agents: what time-horizon curves, repeated runs and step-level outcomes can identify

**Source:** [arXiv (stat.ME) — Ruiqi Zhao (CUHK-Shenzhen)](https://arxiv.org/abs/2611.32415) · Published 2026-11 · Added 2026-12-22
**Category:** Statistical Modeling · **Tags:** `survival-analysis`, `frailty-models`, `identification`, `ai-agent-evaluation`, `time-horizon`, `metr`, `repeated-runs`, `paired-test`, `preregistration`, `unobserved-heterogeneity`

## TL;DR

METR-style "time horizon" curves plot an AI agent's success rate against how long a task takes a human. Some analysts read the curve's shape as showing that agents' failure hazard *declines* as a task goes on. This paper shows the curve cannot support that: a mix of easy and hard tasks with constant, or even rising, hazards gives the same curve. Running each task more than once restores identification within a frailty model, but reading the answer as a within-task hazard needs a further assumption: the first steps of a long task are as hard as when they are the whole task. Four preregistered experiments on two open models found that assumption violated every time. Asking for twice as many steps cut accuracy on the *same* first steps by 9.5 to 31.5 percentage points.

## 1. Business context

- **The metric.** Kwa et al. (2025) summarize an agent by its 50% time horizon: the human task length at which predicted success is one half.
- **The tempting reading.** Because success falls with length, people fit survival curves. Earlier work found Weibull shapes below one, and Ord (2026) concluded that agents' "hazard rates systematically decline as the task goes on".
- **Why it matters.** Whether failures compound, stay constant or fade over a long job affects how you would deploy, checkpoint and supervise an agent.
- **The confound.** The curve mixes two things: how hazard evolves within a task, and how tasks differ. As the hard tasks fail, the ones left look easier. This is classical in demography and duration analysis.

## 2. Technical details

**What the curve can and cannot show**
- *Proposition 2.* A log-logistic horizon curve with slope β ≤ 1 is exactly a mixture of constant-hazard curves.
- *Proposition 3.* In a proportional-hazards frailty model, any within-task Weibull shape k ≥ β produces the same curve. The curve bounds k from below only, so it cannot rule out a hazard that rises within a task.

**What repeated runs add.** If runs are independent given the task, the probability that two runs *both* succeed equals the single-run curve shifted by 1/k on the log₂ time axis. That shift identifies k. An interval for 1/k entirely below one is evidence against a non-increasing average hazard, even without assuming a Weibull form.

**The catch: the prefix assumption.** To read k as a *within-task* shape, the early steps of a long task must be as hard as when they are the whole task. Theorem 9 and its extensions show that end-of-task data cannot detect a violation whenever the data are compatible with the assumption, whatever the estimator.

**How to test it.** Record whether each run is still correct at a fixed checkpoint, on tasks whose prefixes match by design. Running the same instance at two lengths gives an exact paired sign-flip test.

**Experiments.** Four preregistered, each on 100 fresh instances with 8 runs per instance and length. The task is a chain of linear updates in which every step can be checked, and a 24-step task is literally the first 24 steps of a 48-step one. The models are Qwen3-8B (three experiments) and gpt-oss-20b (one, at 48 vs 96 steps).

**Reanalysis.** METR's two public run-level releases (170 and 228 tasks), under assumptions listed next to the results.

## 3. Impact — potential & realized

**The prefix assumption failed in every experiment**

| Experiment | Drop in accuracy on the common first steps when the task is doubled |
|---|---|
| Pilot (Qwen3-8B) | 15.5 points [10.7, 20.1] |
| Replication, temperature 1 | 14.0 points [9.8, 18.4] |
| Replication, recommended decoding | 12.8 points [8.3, 17.6] |
| Decomposition study | 9.5 points [5.1, 14.1] |
| gpt-oss-20b, 48 vs 96 steps | 31.5 points [26.0, 36.7] |

*(95% bootstrap intervals; the replication experiment contributes two rows.)*

- **Mostly input length.** On Qwen3-8B, longer coefficient lists in the prompt (144 more tokens) accounted for 11.5 points of the drop; an added output instruction offset part of that, leaving the 9.5-point total. On gpt-oss-20b list length was about half of the effect, and asking for more steps also hurt.
- **Re-asking helps.** Posing steps 25–48 as a new task from the true intermediate value restored the short-task error rate. In practice this "needs a verified intermediate value".

**METR data, conditional on the stated assumptions**
- In none of the formal specifications does an interval for 1/k lie entirely above one, so there is no evidence of declining hazard. The author stresses this is "a failure to detect k < 1, not evidence against it".
- For frontier models, intervals lay entirely below one for 5 of 5 in the older release and 3 of 5 in the newer one, using pairs of runs from different batches. With baseline-timed tasks only, none of 10 did in the newer release.

**Limits.** Two open models and one synthetic, non-agentic task family. Independence of runs is not verified, and the test for correlation has low power. Intervals are not corrected for multiplicity.

**Potential.** Benchmarks that already repeat runs could test the assumption cheaply by logging correctness at fixed checkpoints and generating tasks with matching prefixes.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a textbook survival-analysis confound, found in one of AI's most-quoted charts, with a design that fixes it

**What is new.** Frailty making a pooled hazard look like it declines is a standard result (Vaupel et al., 1979), and the author says so. The new parts are the two-run shift identity applied to agent benchmarks, the proof that no end-of-task estimator can check the key assumption, and a preregistered experiment that checks it directly. Going from "this is not identified" to "here is the cheap extra column to log" is what earns the 4.

**The transferable lesson is about product data.** Retention curves have the same shape and the same trap. "Users who survive month one churn less" may mean that loyalty grows or only that flighty users left first. A single survival curve cannot say which. Repeated spells per user, or observed differences between users, are what separate them.

**For anyone running agent evaluations**
- Keep per-run outcomes, not just pass rates.
- Add at least one checkpoint inside each long task.
- Do not assume that a step your agent gets right alone will hold up inside a longer job. A prompt only 144 tokens longer was enough to hurt here.

**Cautions.** The controlled task is arithmetic over indexed lists, where longer lists plausibly cause lookup errors. Whether real agent tasks behave this way is open, as the paper says. It is a single-author preprint, and the author discloses that AI assistants did much of the derivation, code and drafting.

### Similar / related work

- [**Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation**](2026-12-18-arxiv-agent-arena-large-scale-rcts-ai-evaluation.md) (in this bank) — evaluates agents through randomized trials rather than benchmark curves
- [**The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs**](2026-12-15-arxiv-correlation-mirage-benchmark-tail-dependence.md) (in this bank) — another statistical warning about what AI benchmark numbers can support
- [**Measuring AI Ability to Complete Long Software Tasks**](https://arxiv.org/abs/2503.14499) — Kwa et al. (2025), the time-horizon metric being re-examined
- Vaupel, Manton & Stallard (1979) — the classic demography paper on how heterogeneity in frailty distorts population hazards

### Jargon buster

- **Hazard** — The instantaneous rate of failure at a point, given no failure so far.
- **Frailty** — An unobserved trait that makes some units (here, tasks) fail faster than others.
- **Time horizon** — The human task length at which an AI agent is predicted to succeed half the time.
- **Weibull shape (k)** — Above one the hazard rises over time, at one it is constant, below one it falls.
- **Identification** — Whether the data could pin down the answer even with unlimited sample size.
- **Prefix assumption** — That the first steps of a long task are as hard as when they are the whole task.
- **Sign-flip test** — An exact test that randomly flips the signs of paired differences, valid if there is truly no difference.
