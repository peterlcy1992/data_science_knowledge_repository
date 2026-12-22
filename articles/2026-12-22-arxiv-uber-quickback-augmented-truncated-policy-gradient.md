---
id: arxiv-uber-quickback-augmented-truncated-policy-gradient
title: "Augmented Truncated Policy Gradients for Quickback Experiments"
source: "arXiv (stat.AP) — McCloskey, Xing, Badanidiyuru, Becker, Harris, Wager & Johari (Uber; Stanford)"
url: "https://arxiv.org/abs/2612.32477"
published: "2026-12"
added: "2026-12-22"
category: experimentation-causal
tags: [switchback-experiments, quickback, temporal-interference, carryover, policy-gradient, variance-reduction, control-variates, newey-west, marketplace-experiments, transformer-baseline, uber-eats]
novelty: 4
sourced_via: "full-text fetch"
---

# Augmented Truncated Policy Gradients for Quickback Experiments

**Source:** [arXiv (stat.AP) — McCloskey, Xing, Badanidiyuru, Becker, Harris, Wager & Johari (Uber; Stanford)](https://arxiv.org/abs/2612.32477) · Published 2026-12 · Added 2026-12-22
**Category:** Experimentation & Causal Inference · **Tags:** `switchback-experiments`, `quickback`, `temporal-interference`, `carryover`, `policy-gradient`, `variance-reduction`, `control-variates`, `newey-west`, `marketplace-experiments`, `transformer-baseline`, `uber-eats`

## TL;DR

Switchback tests flip a whole marketplace between treatment and control in multi-hour blocks, and the block length is an awkward compromise between carryover bias and variance. Quickback experiments instead re-randomize every few minutes and handle carryover in the estimator. This Uber/Stanford paper adds a control variate to the truncated policy gradient (TPG) estimator: predictions of near-term outcomes made from pre-assignment history. In two-week Uber Eats experiments covering 48 metric–intervention pairs, confidence intervals were a median 5.3 times narrower than without augmentation. The 95% intervals overlapped those of matched production switchbacks in 47 of 48 pairs. Formal coverage is for a local approximation of the global effect, not the global effect itself.

## 1. Business context

- **Interference.** In ride-hailing and delivery, treating one order changes driver availability for others, so unit-level A/B tests can mislead. Switchbacks expose the entire market to one arm at a time.
- **The tuning problem.** Long blocks leave less carryover but give fewer switches and more variance, and they concentrate exposure on whoever is active in a block. Short blocks do the reverse. The authors say switchbacks remain "more operationally complex than 'simple' unit-level randomization", especially when several interventions share a market.
- **The alternative.** Quickback designs randomize at intervals "too short for the marketplace to stabilize", every five minutes here, and account for interference at the estimation stage.
- **What blocked it.** The earlier TPG estimator (Johari, Peng and Xing, 2025) sums outcomes over a window after each assignment. A window long enough to keep bias small "can still leave the variance of TPG prohibitively large".

## 2. Technical details

**Target.** The global average treatment effect (GATE): always-treatment minus always-control. The market is a time-varying Markov chain whose state is only partly observed, with a uniform mixing condition so the effects of past states fade geometrically.

**Local approximation.** Let J(p) be the average outcome when each interval is treated with probability p. The GATE is J(1) − J(0), and the estimator targets the slope J′(1/2). The two agree only to first order, so nonlinearity between 0% and 100% treatment is a source of bias.

**The ATPG estimator**
- Each interval t gets W_t ~ Bernoulli(1/2) and weight Z_t = 2(2W_t − 1).
- G_t is the sum of outcomes in a window around t, and f_t is a prediction of G_t from information available before W_t is drawn.
- The estimate is the average of Z_t·(G_t − f_t). Because assignment is a fair coin given the history, the augmentation leaves the expectation unchanged "regardless of prediction accuracy".

**Two-sided windows.** An order accepted at 12:00 may be batched because of a treatment at 12:05, so later assignments affect outcomes timestamped earlier. The window therefore looks backward as well as forward: [−15, +25) minutes. Attributing outcomes to acceptance time instead of request time concentrates the effects inside that window.

**Theory**
- Bias has a term for the local approximation and one for omitted carryover that shrinks geometrically with the forward window; longer windows raise the variance bound.
- Variance reduction depends on prediction accuracy *and* on covariance between scores at different times. The best predictor of G_t need not be the variance-minimizing baseline.
- A central limit theorem holds, with a Newey–West variance. The *uncentred* version is asymptotically conservative and avoids estimating score means that drift over time.

**The baseline model.** A marketplace transformer shared across cities, trained on pre-experiment data. Its tokens are orders and drivers, with rotary embeddings of location relative to the city centre. One-way attention keeps future orders out of the baseline predictions.

**The comparison.** Four production switchbacks at Uber Eats were each followed by a quickback with the same intervention, cities and two-week duration. Quickback standard errors were computed per city with bandwidth 10.

## 3. Impact — potential & realized

**Realized**

| 48 metric–intervention pairs, vs the production switchback | ATPG | 5-minute difference in means |
|---|---|---|
| 95% CIs overlap | 47 | 26 |
| Significant in both, same direction | 12 | 6 |
| Significant in both, opposite direction | 0 | 7 |
| Significant in quickback only | 1 | 20 |
| Significant in switchback only | 3 | 2 |
| Neither significant | 32 | 13 |

- **Augmentation.** Intervals were a median 5.3 times narrower than TPG without augmentation.
- **Transformer versus a simple baseline.** The transformer gave intervals a median 2.2 times narrower than a historical time-of-week average.
- **Ignoring carryover is costly.** The five-minute difference in means also used predictive augmentation, yet it was significant in the *opposite* direction to the switchback for 7 pairs.
- **Calibration.** Under re-randomized null effects, 95% intervals covered 95.2% of the time over 200 re-randomizations.

**Caveats the authors state**
- The coverage guarantee is for the truncated-gradient target. Extending it to the GATE "additionally requires controlling the approximation bias".
- The production switchbacks alternate deterministically, which may make their intervals optimistic as a comparison.
- The result is described as "comparable" to production switchbacks, not better.

**Potential.** Faster randomization spreads each intervention more evenly across participants and removes the block-length decision. The authors suggest wider sets of interventions and baselines that account for temporal covariance as next steps.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — re-randomize every five minutes, model the carryover at analysis time, and let a transformer pay for the variance

**What is new.** TPG and the AIPW-style augmentation both exist already, and the authors say the augmentation is algorithmically a special case of Lai and Wager (2026). The contribution is making the design usable: two-sided windows for outcomes that resolve late, a conservative variance recipe that needs no mean model, and a head-to-head with switchbacks on real interventions. That last part is rare and is why I score it 4.

**The most useful finding for practitioners** is the difference-in-means column. Rapid randomization with a naive analysis gave a significant wrong-signed answer, relative to the switchback, in 7 of 48 pairs. The design only works together with the estimator.

**Reasons for caution**
- *Overlap is a weak test of agreement.* Two wide intervals overlap easily, and 32 of the 48 pairs were null under both. The 12-to-0 sign agreement is stronger evidence.
- *Only four interventions.* The 48 pairs are metrics nested in four experiments, so they are far from 48 independent checks.
- *Sequential, not concurrent.* Each quickback ran after its switchback, so market drift is mixed into any difference.
- *The first-order target.* A policy whose effect appears only near full rollout, such as a supply repositioning rule, could be misjudged by the slope at 50%.

**Adoption barrier.** You need to be able to flip the treatment every five minutes safely, and a decent predictor. The time-of-week baseline is a cheap place to start; the transformer is what bought the last factor of 2.2.

### Similar / related work

- [**Power-Optimal Covariate Adjustment for Switchback Experiments**](2026-11-09-doordash-power-optimal-cupac-switchback-experiments.md) (in this bank) — covariate adjustment for conventional switchbacks, the same variance problem on a different design
- [**CUPED on Steroids: Multivariate Covariate Adjustment for Switchback Experiments**](2026-09-29-arxiv-cuped-on-steroids-switchback.md) (in this bank) — multivariate pre-period adjustment for switchbacks
- [**Sequential-Halving Switchback**](2026-12-14-amazon-sequential-halving-switchback.md) (in this bank) — changes the switchback design itself to compare more arms
- [**Using Marketplace Marginal Values to Address Interference Bias**](2026-09-11-lyft-marketplace-marginal-values-interference-bias.md) (in this bank) — another marketplace answer to interference, using marginal values
- [**Under the Hood of Uber's Experimentation Platform**](2026-09-29-uber-under-the-hood-experimentation-platform-xp.md) (in this bank) — the platform context at Uber

### Jargon buster

- **Switchback experiment** — The whole market alternates between treatment and control over time, instead of splitting users.
- **Quickback experiment** — A switchback that re-randomizes every few minutes, too fast for the market to settle.
- **Carryover** — An effect of earlier treatment that shows up in later periods.
- **Global average treatment effect (GATE)** — The difference between treating everyone all the time and treating no one.
- **Policy gradient** — The slope of average outcome with respect to the probability of treating; here it stands in for the full effect.
- **Control variate** — A predictable quantity subtracted from an estimate to cut noise without changing its average.
- **Newey–West estimator** — A variance formula that allows nearby time periods to be correlated.
