---
id: statsig-running-faster-tests-part-3-shift-your-targets
title: "Running faster tests: Shift your targets (Part 3)"
source: "Statsig Blog"
url: "https://www.statsig.com/blog/running-faster-tests-part-3"
published: "2026-10-21"
added: "2026-12-29"
category: experimentation-causal
tags: [ab-testing, statistical-power, targeting, exposure-logging, randomization-unit, variance-reduction, delta-method, statsig]
novelty: 2
sourced_via: "full-text fetch"
---

# Running faster tests: Shift your targets (Part 3)

**Source:** [Statsig Blog](https://www.statsig.com/blog/running-faster-tests-part-3) · Published 2026-10-21 · Added 2026-12-29
**Category:** Experimentation & Causal Inference · **Tags:** `ab-testing`, `statistical-power`, `targeting`, `exposure-logging`, `randomization-unit`, `variance-reduction`, `delta-method`, `statsig`

## TL;DR

A sample-size calculator says three months, and the team cannot wait. This Statsig post covers one way out: change who is in the test. You can include more people, include fewer but more relevant people, choose a steadier segment, or randomize on a different unit. Each option has a cost, and several change the question the test answers.

## 1. Business context

- **The request.** Statsig's customers often ask how to shorten an experiment.
- **The author's position.** It can be done, but every method brings trade-offs and assumptions. If neither the timing nor the trade-offs work, skipping the test may be right.
- **The series.** Part 1 covers sample-size inputs and Part 2 covers metrics. This is Part 3, on targeting. Part 4, on other experiment types, was still to come.

## 2. Technical details

**Include more people**

- Raise a cautious 2% rollout to 20% after one full business cycle without harm.
- Check whether you really need to exclude users who are in a colleague's test.
- Drop weaker variants, which also eases the multiple-comparisons problem.
- Record people as exposed at the first moment the two versions differ. For a search test, waiting for a click loses everyone who saw the results and did not click.

**Include fewer, more relevant people**

- Leave out people the feature cannot affect, such as free users in a subscriber-only test.
- Do not record exposure too early either. Counting homepage visitors in a checkout test adds people who never saw the change.
- A large effect on few people can be easier to detect than a small effect on many.

**Choose a steadier segment.** The post gives an example with 30 users in a steady segment (standard deviation 1) and 30 in a noisy one (standard deviation 3).

| Control users included | Standard error |
|---|---|
| Steady segment only (30) | 0.183 |
| Both segments (60) | 0.289 |

Half the users gives the more precise estimate. The post notes this does not always work: with a standard deviation of 1.5, combining the two wins about half the time.

**Change the unit**

- Randomizing by session gives more units, but sessions from one person are not independent and the experience becomes inconsistent.
- Business products often randomize by company. If the metric is per user, the delta method corrects for the mismatch.

## 3. Impact — potential & realized

**Realized.** None reported. The post gives a worked example and simulation code, not results from customer experiments.

**Potential.** Better exposure logging and targeting can shorten tests. The author warns against tuning the audience just to reach significance, and against removing users after the test has run without a very good reason.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 2/5 — standard advice, clearly explained

**Why it scores a 2.** Experienced teams know all of this. It is still a good checklist to send to a product manager who asks for a faster answer.

**The most useful point is about logging.** Fixing *when* exposure is recorded costs nothing in interpretation, unlike most other shortcuts. I would check it before anything else.

**What the post underplays**

- *Narrowing the audience changes the answer.* A win among heavy spenders is a result about heavy spenders. The effect on the whole product may be tiny.
- *You rarely need to drop the noisy segment.* Keep both, estimate the effect in each, and weight the steadier one more. That gains precision without excluding anyone, though the result is then a weighted average that may differ from the overall effect.
- *Using past behaviour to reduce noise* (CUPED) often helps more than retargeting and leaves the audience alone.

**What to do on Monday.** For your next test, write down the exact event that marks someone as exposed. Ask whether the two versions already differ at that moment. If they do not, move it.

### Similar / related work

- [**Peeking across experiments: The rerun problem**](2026-12-25-statsig-peeking-across-experiments-rerun-problem.md) (in this bank) — another shortcut and what it costs
- [**Beyond the A/B Test: Experiment Designs for Your Toughest Questions**](2026-09-25-statsig-beyond-ab-test-designs.md) (in this bank) — other designs for when a standard test does not fit
- [**Monte Carlo Power Analysis for Small-System A/B Trials: Detecting Differences in Newsletter Engagement**](2026-11-26-arxiv-monte-carlo-power-analysis-small-system-ab-newsletter.md) (in this bank) — working out power when users are few

### Jargon buster

- **Exposure event** — The logged moment when a user actually meets the version being tested.
- **Assignment** — The moment a user is allocated to a version, whether or not they see it.
- **Standard error** — How much an estimate would vary from sample to sample.
- **Delta method** — A formula for the uncertainty of a per-user metric when whole companies were randomized.
- **CUPED** — Using each user's behaviour before the test to remove noise from the result.
