---
id: arxiv-arl-control-meaningless-sequential-change-detection
title: "Why ARL control (alone) can be meaningless in sequential change detection, and a fix"
source: "arXiv (stat.ME) — Aaditya Ramdas (Stanford University)"
url: "https://arxiv.org/abs/2612.19498"
published: "2026-12"
added: "2026-12-16"
category: forecasting-timeseries
tags: [change-detection, average-run-length, false-alarms, cusum, shiryaev-roberts, e-detectors, e-processes, monitoring, alerting, control-charts]
novelty: 4
sourced_via: "full-text fetch"
discovered_via: "daily refresh backlog (catalog.json)"
---

# Why ARL control (alone) can be meaningless in sequential change detection, and a fix

**Source:** [arXiv (stat.ME) — Aaditya Ramdas (Stanford)](https://arxiv.org/abs/2612.19498) · Published 2026-12 · Added 2026-12-16
**Category:** Forecasting & Time Series · **Tags:** `change-detection`, `average-run-length`, `false-alarms`, `cusum`, `shiryaev-roberts`, `e-detectors`, `e-processes`, `monitoring`, `alerting`, `control-charts`

## TL;DR

Change detectors are routinely calibrated only by their average run length to false alarm (ARL). Ramdas builds a counterexample:
- **The problem:** a pre-change class and a post-change law that *no* test can tell apart (power never exceeds size).
- **The detector:** for any b ≥ 2, it has ARL exactly b *and* worst-case expected detection delay of just two observations. It achieves this by mixing many very early false alarms with rare very late ones.

The fix, following Yakir, is to also require a fixed-horizon inequality, P(T ≤ n) ≤ n/b for every n. Classical CUSUM, Shiryaev–Roberts and e-detectors already satisfy it. The alarms meeting both conditions are exactly the threshold crossings of a new class the paper calls *moderate e-detectors*.

## 1. Business context

- **Where this shows up.** Sequential change detection underlies metric monitoring, anomaly alerting, model-drift detection and statistical process control. The standard false-alarm budget is the ARL, the expected number of observations before a false alarm when nothing has changed. A team might, for example, set a chart for "ARL 370" or "ARL 1,000".
- **The problem.** An average says nothing about *when* false alarms happen. Barnard, Mei, Tartakovsky, Yakir and others warned about this decades ago, yet the paper documents that new methods "continue to be calibrated solely by their ARL". It cites recent charts tuned by simulating run lengths to an ARL target (Li 2021; Wang et al. 2024; Adämmer et al. 2026).
- **Published charts with early-alarm problems.**
  - **Precedence chart (Chakraborti et al. 2004):** ARL 510.8, with a 7.3% chance of a false alarm by subgroup 10. Yakir's bound would allow 2.0%.
  - **Savage rank chart (Mukherjee & Sen 2015):** ARL 502.5, with 56.4% of runs signalling within 25 subgroups, against a 5% bound.
  - **Signed-rank chart (Pawar et al. 2018):** exact ARL 1,024, but it signals on the very first subgroup with probability 1/32, which is 32× Yakir's allowance.

## 2. Technical details

**The counterexample (Theorem 2.1).**
- **The data:** each observation is a row of bits plus two uniforms. Under the post-change law Q all bits are fair coins. Under pre-change law P_k, bit k is always one.
- **Why testing is impossible:** the coordinate k is unknown, and mixtures over k approximate Qᵐ in total variation at every sample size m. So every batch or sequential level-α test has power at most α, even if the change is known to happen at time zero.
- **The detector:** pick a coordinate J at random with Pr(J = j) = 2⁻ʲ. At each step, alarm with probability r_J if the inspected bit is 1, or 1 − r_J if it is 0, where r_j = w_j / (b − 2 + 2w_j).
  - **Under the pre-change laws:** the ARL is exactly b under every P_k, and P(T = 1) ≥ 1/4.
  - **After the change:** the run length is Geometric(1/2), so Lorden's worst-case delay is 2.
- **How the average hides it:** at b = 1,000, under P₄ a branch taken with probability 15/16 has mean run length 2, while the rare branch has mean 15,970. By observation 10, P₁ has already false-alarmed with probability 0.502 and P₄ with probability 0.937.
- **Optimality:** min(b, 2) is the optimal worst-case delay among *all* ARL-valid alarms in this problem.
- **Why delay looks good:** alarms before the change count as zero delay in Lorden's criterion, so early false alarms are invisible to it.

**The fix: the fixed-horizon inequality (FHI).**
- **The condition:** require ARL ≥ b *and* sup_P P^∞(T ≤ n) ≤ n/b for every integer n.
  - A geometric clock with mean b satisfies it.
  - At b = 1,000 it caps the chance of a false alarm within 10 observations at 1%.
  - FHI alone guarantees an ARL of at least b/2.
- **Effect on the counterexample:** imposing it raises the optimal delay from 2 to (b + 1)/2 for integer b ≥ 3, for example 500.5 at b = 1,000.
- **A stronger version:** the optional-horizon inequality (OHI, from Ramdas 2026) handles data-dependent monitoring horizons. It holds exactly for crossings of strong e-detectors.

**Moderate e-detectors (Theorem 4.2).** A nonnegative adapted process M is a *moderate e-detector* if, at every threshold and deadline, its expected stopped value is at most min{deadline, mean time to crossing}.
- **Characterisation:** an alarm satisfies ARL ≥ b and FHI if and only if it is the level-b crossing of a moderate e-detector.
- **Nesting:** the classes weak ⊃ moderate ⊃ strong are strictly nested.
- **Martingale representations:** each class has one, via Snell envelopes.
- **Growth rate:** every class has the same attainable asymptotic log-growth.
- **Where moderate beats strong:** in a block-based example, a moderate e-detector detects an immediate change faster than any strong e-detector at the same threshold.

**Constructions (Section 5).**
- **Likelihood-ratio statistics:** Shiryaev–Roberts and CUSUM built from likelihood ratios, or any factors with conditional mean ≤ 1, are strong e-detectors. They give FHI and ARL at the raw threshold b.
- **Nonparametric settings:** restarted e-processes (Shin, Ramdas & Rinaldo 2024) transfer to change detection, including betting on a classifier or kernel score and conformal ranks.
- **A moderate-but-not-strong example:** a precedence-style running count.

**Reporting guidance (Section 6).**
- **State the setup:** the pre-change class and the scale b.
- **Plot the early-alarm curve:** P(T ≤ n) against n/b from the first observation, with simultaneous Monte Carlo bounds.
- **Simulation is not a guarantee:** simulating a few null laws gives only a *lower* bound on the worst case over a nonparametric class. Extending a favourable result to the whole class needs a proof, or a proof that some law is least favourable.

## 3. Impact — potential & realized

- **Type of paper.** This is a theory paper: a counterexample, characterisation theorems and worked examples. There is no empirical benchmark.
- **Realized.**
  - **The paradox is exact:** for every b, ARL alone permits delay 2 where no test has any power.
  - **The cost of FHI is calculable:** in that example the optimal delay rises from 2 to 500.5 at b = 1,000, and from 50.5 to 500.5 when the target goes from 100 to 1,000.
  - **Published charts:** using their reported numbers, several published charts break Yakir's bound.
- **Potential.**
  - **For practitioners:** standard CUSUM and Shiryaev–Roberts at their nominal likelihood-ratio thresholds already meet FHI. The paper's point is aimed at ad-hoc, simulation-tuned, nonparametric charts calibrated only to an ARL target.
  - **Author's recommendation:** "every sequential changepoint paper that invokes the ARL should also address the probability of an early alarm".
- **Disclosure.** The paper states that its first draft was developed iteratively by GPT and the author, under the author's direction.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a sharp, memorable counterexample plus a clean characterisation that should change how alerting is calibrated

**What is new.** The critique of ARL is old. What is new is how decisive the counterexample is: delay two on a problem no test can solve. The second contribution is the exact characterisation of "ARL + FHI" alarms as crossings of moderate e-detectors. Together they give the community both a reason and a toolkit to move on.

**Relevance to monitoring practice.** Most production anomaly and alerting systems are tuned to "one false alert per N days on average". This paper says to also check how often an alert fires in the first few days after a deploy or a reset. A simulation-tuned chart can hit its average while front-loading false pages, so plotting empirical P(T ≤ n) against n/b is a cheap diagnostic any team can add.

**Caveat.** The counterexample is deliberately pathological: a countable composite null with an unknown coordinate. Classical charts with a known simple pre-change law are not threatened. The risk is concentrated in nonparametric or composite-null detectors calibrated by simulating a few null distributions.

### Similar / related work

- [**Which Loans, Not How Many: Exactly Level-Invariant, Anytime-Valid Monitoring of Deployed Risk Models**](2026-11-24-arxiv-level-invariant-anytime-valid-risk-model-monitoring.md) (in this bank) — anytime-valid, e-value-style monitoring of deployed models.
- [**Sequential monitoring of concept drift with neural networks**](2026-12-02-arxiv-sequential-monitoring-concept-drift-neural-networks.md) (in this bank) — sequential drift detection where false-alarm calibration is the central design choice.
- [**Anytime-Valid Inference in Linear Models with Clustered Outcomes: Exact Multivariate Tests and Cluster-Robust Confidence Sequences**](2026-10-20-arxiv-anytime-valid-clustered-linear-models.md) (in this bank) — the same e-process / test-martingale machinery applied to inference.
- [**Universality of e-detectors for ARL control**](https://arxiv.org/abs/2608.12660) — Ramdas (2026), the companion paper that introduces the optional-horizon inequality and strong/weak e-detectors.
- **E-detectors: a nonparametric framework for sequential change detection** — Shin, Ramdas & Rinaldo (NEJSDS 2024), the restart construction the paper builds on.

### Jargon buster

- **ARL (average run length)** — The expected number of observations before a detector raises an alarm when nothing has changed; the traditional false-alarm budget.
- **Lorden's worst-case delay** — The expected number of post-change observations until the alarm, maximised over change times and the least favourable pre-change history.
- **Fixed-horizon inequality (FHI)** — Requiring P(false alarm by time n) ≤ n/b for every n, so false alarms cannot be front-loaded while still hitting ARL b.
- **E-detector** — A nonnegative statistic whose expected value under no change grows at most like elapsed time; an alarm fires when it crosses a threshold b.
- **CUSUM / Shiryaev–Roberts** — Classical change detectors that accumulate likelihood ratios (taking a max-and-restart, or a sum, respectively).
