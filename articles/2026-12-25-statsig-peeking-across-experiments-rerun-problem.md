---
id: statsig-peeking-across-experiments-rerun-problem
title: "Peeking across experiments: The rerun problem"
source: "Statsig Blog — Sunita Verma"
url: "https://www.statsig.com/blog/rerun-problem"
published: "2026-12-08"
added: "2026-12-25"
category: experimentation-causal
tags: [a-b-testing, false-positives, peeking, reruns, replication, winners-curse, statistical-power, multiple-comparisons, experimentation-culture]
novelty: 3
sourced_via: "full-text fetch"
---

# Peeking across experiments: The rerun problem

**Source:** [Statsig Blog — Sunita Verma](https://www.statsig.com/blog/rerun-problem) · Published 2026-12-08 · Added 2026-12-25
**Category:** Experimentation & Causal Inference · **Tags:** `a-b-testing`, `false-positives`, `peeking`, `reruns`, `replication`, `winners-curse`, `statistical-power`, `multiple-comparisons`, `experimentation-culture`

## TL;DR

A test comes back promising but not significant, so the team runs it again. Statsig's post shows that how the rerun is chosen and read decides whether it adds evidence or just another chance of a false win. Rerunning every non-winner up to twice and shipping the first success nearly triples the rate of false wins, from 2.5% to 7.3%. A single rerun of a near-miss, judged on the second run alone, barely moves it (2.7%). Adding the two runs together afterwards raises it to 3.4%.

## 1. Business context

- **The habit.** A test at p = 0.08 with a positive lift gets a second run. One at p = 0.08 with a negative lift rarely does.
- **Why it matters.** Each rerun looks harmless. Across dozens per quarter, the reported wins add up to gains that never appear in topline metrics.
- **The blind spot.** Teams know not to peek during a test. Fewer notice that rerunning because of the first result is the same thing, spread across tests.

## 2. Technical details

**The baseline.** With a two-sided test at the 5% level, a change with no effect has a 2.5% chance of a positive, significant result.

**What each policy does to false wins** (simulation of 4 million no-effect tests per policy; the last row is a direct calculation)

| Policy | False wins |
|---|---|
| One test, no rerun | 2.5% |
| Rerun near-misses, decide on run 2 alone | 2.7% |
| Rerun near-misses, decide on both runs combined | 3.4% |
| Rerun every non-winner up to twice, ship the first win | 7.3% |

A near-miss here is a positive lift with a p-value between 0.05 and 0.2.

**Why real wins shrink too.** A significant result from a small test overstates the effect, because luck helped it cross the bar.

| Power of the first test | Average overstatement | Real wins that repeat |
|---|---|---|
| 80% | About 1.13× | 80% |
| 60% | About 1.3× | 60% |
| 30% | About 1.8× | 30% |

So if run 2 is sized to detect run 1's lift, it is too small from the start.

**Noise is not the only cause.** Citing Nassiri and Shirani (2026), the post adds two others: different people in the test, and changed conditions. More data fixes only the noise.

## 3. Impact — potential & realized

**Recommended practice**

- **Rerun for reasons unrelated to the result:** a bug, a sample ratio mismatch, broken logging, a holiday or outage, or a first test too small for an effect that is still plausible.
- **Let run 2 decide alone,** with its metric and length fixed in advance.
- **Do not combine runs after the fact.** Combining is valid only if planned before run 1, with an adjusted threshold.
- **Assign users afresh.** Otherwise run 2 partly measures their run 1 experience.
- **Treat repeated tweaks as reruns.** Test versions side by side with a correction, or confirm the eventual winner once in a new test.

**Evidence cited.** In a study of more than 3,000 experiments on a large consumer platform, similar past tests confidently predicted about 10% of outcomes, with 84% accuracy. Almost all of those predictions were "not significant".

**Not reported.** The figures come from simulation and arithmetic, not from a company's own rerun history. How often teams actually rerun near-misses is not measured.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — familiar statistics applied to a habit that most review processes never look at

**What is new.** The statistics are textbook. The useful part is putting a number on each habit, which shows that the *decision rule* matters far more than the rerun itself.

**Where I would add nuance**

- *Reading run 2 alone is safe but wasteful.* It throws away run 1's data. If your team reruns often, plan for it: a two-stage design with an adjusted threshold uses both runs and keeps the error rate.
- *"Underpowered" is a slippery excuse.* Any near-miss can be called underpowered after the fact. Judge it against the smallest effect worth shipping that was written down before run 1.
- *Mind the other error.* The post is mostly about false wins. If your tests have low power, never rerunning also throws away real improvements.
- *Vendor context.* Statsig sells experimentation software. The advice here does not depend on it.

**What to do on Monday.** Pull last year's shipped wins and count how many had an earlier run of the same idea. For those, compare the reported lift with the lift in the deciding run alone. Then add one required field to your test template: "Is this a rerun, and why?"

### Similar / related work

- [**Adapting to effective multiplicity in the winner's curse problem**](2026-12-24-arxiv-cumulative-gap-winners-curse-effective-multiplicity.md) (in this bank) — a formal interval for the same inflation, when picking the best of many options
- [**Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests**](2026-12-22-arxiv-plan-locked-guard-llm-agents-ab-test-decisions.md) (in this bank) — locks the decision rule before the data arrive

### Jargon buster

- **p-value** — How often a result at least this extreme would appear if the change did nothing.
- **Peeking** — Checking results repeatedly and stopping when they look good.
- **Power** — The chance that a test detects a real effect of a given size.
- **Winner's curse (Type M error)** — Significant results from small tests tend to overstate the true effect.
- **Sample ratio mismatch** — The groups are not the size they should be, which signals a bug.
- **A/A test** — A test where both groups get the same thing, so any "win" is false.
