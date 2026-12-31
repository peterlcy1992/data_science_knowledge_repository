---
id: arxiv-calibrating-regression-permutation-tests-network-spillovers
title: "Calibrating regression and permutation tests for network spillovers"
source: "arXiv (stat.ME) — Collin Free (University of Pennsylvania)"
url: "https://arxiv.org/abs/2612.48689"
published: "2026-12"
added: "2026-12-31"
category: experimentation-causal
tags: [network-interference, spillovers, permutation-test, robust-standard-errors, false-positive-rate, randomization-inference, placebo-replay, r-package]
novelty: 4
sourced_via: "full-text fetch"
---

# Calibrating regression and permutation tests for network spillovers

**Source:** [arXiv (stat.ME) — Collin Free (University of Pennsylvania)](https://arxiv.org/abs/2612.48689) · Published 2026-12 · Added 2026-12-31
**Category:** Experimentation & Causal Inference · **Tags:** `network-interference`, `spillovers`, `permutation-test`, `robust-standard-errors`, `false-positive-rate`, `randomization-inference`, `placebo-replay`, `r-package`

## TL;DR

To check whether a treatment leaks to untreated people, analysts often compare untreated people who have many treated neighbours with those who have few. This paper shows that two standard ways of testing that comparison, robust standard errors and shuffling exposures, make the same mistake. They ignore that neighbours share the same coin flips. Replaying a real experiment on an outcome that could not have been affected, the usual 5% regression test raised a false alarm 16% of the time. A closed-form correction brought it to 5%.

## 1. Business context

- **The question.** Does a program change the behaviour of people who did not receive it? If so, a simple treatment-versus-control comparison can mislead.
- **The common check.** Regress the outcome of control units on the share of their neighbours who were treated.
- **The trap.** Two different tests can agree on nearly every dataset and both be wrong. Agreement between them is not reassurance.
- **The example.** Before a debate on Vietnam's 2019 Labor Code, legislators were randomly sent a briefing on the views of citizens or of firms. Did a colleague's briefing affect whether a legislator spoke for labour interests?

## 2. Technical details

**Where the shared randomness comes from**

- Two controls with a common neighbour both have an exposure that depends on that neighbour's coin flip.
- For two connected people, each one's assignment decides whether their own outcome is used and also enters the other's exposure.

**What goes wrong.** Robust standard errors treat each person's contribution separately. Shuffling creates combinations of exposures that no real assignment could produce. If connected people have similar outcomes, both tests reject too often. If they have opposite outcomes, both reject too rarely.

**The correction.** With independent assignments of known probability, the missing covariance terms can be written down exactly. They are then estimated from the pairs of controls actually observed. The result can be used in two ways:

- a corrected standard error for the regression, which the author recommends
- a rescaled shuffle

**When many people are treated,** few connected pairs of controls remain and the correction becomes unstable. A second, normalized version handles this.

**The theory.** The error in the false-alarm rate is bounded, and the bound shrinks as variation is spread over more people. It does not cover networks where a few hubs touch everyone.

**Software.** An R package called `spilloverTest`.

## 3. Impact — potential & realized

**Realized: replaying the Vietnam experiment.** The outcome was each legislator's 2016 vote share, fixed three years before the briefings. Any rejection is therefore a false alarm. 309 legislators, 10,000 simulated assignments.

| Test at a nominal 5% | Usual version | Corrected |
|---|---|---|
| Regression with robust standard errors | 16.01% | 4.98% |
| Shuffled exposures | 13.04% | 5.10% |

Clustering standard errors by province, a common fix, still gave 9.02%.

**Realized: the same data arranged differently (600-person networks, half treated)**

| Network and outcome pattern | Robust standard errors | Corrected |
|---|---|---|
| Groups of six, outcomes scattered at random | 5.10% | 5.07% |
| Groups of six, similar outcomes clustered | 32.30% | 5.24% |
| Four neighbours each, similar outcomes clustered | 14.79% | 4.97% |

**Realized: the actual question.** With the corrected test there was no significant sign that colleagues' briefings changed whether a legislator spoke (p = 0.855). The author notes that a real effect would have had to be fairly large to be detected.

**Limits stated by the author**

- The method covers independent coin-flip assignment with one known probability. Fixed totals, cluster assignment or unequal probabilities need new formulas.
- A few highly connected people can break the approximation even in a big network. In one example, four hubs gave a 12.5% false-alarm rate.
- A non-significant result does not justify ignoring spillovers in later analysis.
- The corrected standard error is calibrated for the test of no spillover. Using it for a confidence interval needs more justification.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — it explains why two "independent" checks can share one flaw

**What is new.** The variance formula builds on earlier work, which the paper credits. New here is the proof that the two popular tests fail together, and a correction that uses every observed control.

**A permutation test is only as good as its permutations.** Many of us reach for shuffling because it feels free of assumptions. It is valid when the shuffles match how treatment was assigned. Shuffling exposures does not.

**The replay is the idea to copy.** Take an outcome measured before the experiment, redraw the assignment thousands of times, and count rejections. It is an A/A test for your spillover analysis, and it needs no theory.

**Where I would be careful**

- *A replay checks one outcome.* The author says so. Vote shares may cluster more than speeches do.
- *Real social graphs have hubs.* That is the case the guarantee leaves out.
- *Product assignment is often by cluster or market,* which the formulas do not cover. The replay still works there.

**What to do on Monday.** Find your last "no spillover detected" or "spillover detected" slide. Re-run its exact code on a pre-period metric with 1,000 re-randomized assignments. If it rejects much more or much less than 5% of the time, the slide needs a correction.

### Similar / related work

- [**Selective Randomization Inference for Interference**](2026-11-04-arxiv-selective-randomization-inference-interference-pretest.md) (in this bank) — what happens when you test for interference first and analyse later
- [**Measuring the Difference in Interference Level between Two Online Experiment Randomization Strategies**](2026-12-24-booking-comparing-interference-randomization-units-pricing.md) (in this bank) — measuring interference between two ways of randomizing
- [**Fold Design for Cross-Fitting on Networks and Panels**](2026-12-02-arxiv-fold-design-cross-fitting-networks-panels.md) (in this bank) — shared neighbours causing trouble in cross-fitting

### Jargon buster

- **Spillover (interference)** — One person's treatment affecting another person's outcome.
- **Exposure** — Here, the share of a person's neighbours who were treated.
- **Permutation test** — Shuffling the data many times to see how large a pattern arises by chance.
- **HC0** — A basic robust standard error that allows unequal variance but assumes units do not share randomness.
- **False-alarm rate** — How often a test finds an effect when there is none. A 5% test should do so 5% of the time.
