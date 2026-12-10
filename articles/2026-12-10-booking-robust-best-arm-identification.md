---
id: booking-robust-best-arm-identification
title: "Robust Best Arm Identification"
source: "Booking.com ML & DS Blog"
url: "https://booking.ai/robust-best-arm-identification-c1ba4a33c0a0"
published: "2026-12-10"
added: "2026-12-10"
category: experimentation-causal
tags: [best-arm-identification, adaptive-experimentation, multi-armed-bandits, ab-n-testing, non-stationarity, e-processes, anytime-valid-inference, importance-weighting, track-and-stop, seasonality]
novelty: 4
sourced_via: "full-text fetch"
---

# Robust Best Arm Identification

**Source:** [Booking.com ML & DS Blog](https://booking.ai/robust-best-arm-identification-c1ba4a33c0a0) · Published 2026-12-10 · Added 2026-12-10
**Category:** Experimentation & Causal Inference · **Tags:** `best-arm-identification`, `adaptive-experimentation`, `multi-armed-bandits`, `ab-n-testing`, `non-stationarity`, `e-processes`, `anytime-valid-inference`, `importance-weighting`, `track-and-stop`, `seasonality`

## TL;DR

Christina Katsimerou and Lukas Zierahn (Booking.com) explain why adaptive A/B/n tests can name the wrong winner with confidence when the site-wide booking rate moves during the test. Standard best-arm identification (BAI) methods such as Track-and-Stop assume each variant's rate stays fixed. The post summarises their paper, *Best Arm Identification for Bandits with Shifting Means* ([arXiv:2610.10488](https://arxiv.org/abs/2610.10488)), and its algorithm **ISM**. ISM randomises every visitor with known probabilities, keeps one importance-weighted e-process per pair of variants, and stays valid however the shared background moves, provided it moves all variants together. The price is sample size: in the paper's 4-arm simulation it needed about 7× as many samples as Track-and-Stop needs when nothing shifts, and it named the right winner in every run.

## 1. Business context

- **The setting.** Booking.com teams rarely test one idea against control. They test several ranking policies, banner versions or model candidates at once. A plain A/B/n split needs "at least n times more sample size (plus multiple-testing corrections)". It also sends equal traffic to good and potentially harmful variants.
- **The promise of BAI.** Best arm identification moves traffic towards promising options and stops once the evidence is strong enough. The authors say that, done well, it "reaches the same confident answer as a classic A/B/n test with far fewer visitors".
- **The hidden assumption.** Most BAI methods treat a visitor at 07:00 on a Monday as interchangeable with one at 18:00 on a Saturday. For a site with global traffic this is false: both traffic volume and booking rates change through the day.
- **The failure story ("Don't look back in anger").** Four search-page variants are being tested; D is truly best and B is a close runner-up. While the differences are still buried in noise, B and C happen to lead. Then an Oasis tour is announced, and high-intent fans flood in. A deterministic allocator sends almost all of them to B and C, so those two variants' booking rates jump. D, seen mostly by ordinary visitors, falls behind and gets even less traffic. Because the algorithm assumes fixed rates, it settles the B-vs-C duel "with great confidence" and names B. An even-split A/B/n test would not make this mistake, because the rush lifts all four averages equally. But an even split gives up early stopping.
- **The bet.** Get both: adaptive allocation and early stopping, with guarantees that hold under arbitrary, even adversarial, shifts in the background rate.

## 2. Technical details

**Why standard adaptive methods fail (three ways, per the post and paper Section 3).**
- **Deterministic allocation.** If the background rises while one option is shown more, that option gains an unfair advantage. A background that dips exactly when the better option is shown can erase the difference entirely. The paper formalises this: if shifts can exceed the gaps, an adversary can set the shift equal to the gap of whichever arm is deterministically chosen, so every reward is zero-mean and "any deterministic sampling rule is powerless".
- **Ignoring the shifts makes the test overconfident.** Even with randomised allocation, a moving background adds variance the test does not account for. The generalized likelihood-ratio test (GLRT) stopping rule used by Track-and-Stop then stops too early, and the true error rate can be well above nominal. The paper shows Track-and-Stop "fails" in this setting (Lemma 9).
- **Modelling every shift makes the test powerless.** Giving the GLRT a free background parameter at every moment lets it explain any data. The paper says the statistic "overfits the latent shifts" each round, stays at its starting value, and never stops.

**The model (paper).** "Shifting Means": the mean of arm *a* at round *t* is B_t − Δ_a. The common shift B_t is latent, never observed, and may be chosen adversarially or at random each round; only the gaps Δ between arms are fixed. Assumptions are bounded means (|μ| ≤ U), σ²-sub-Gaussian noise given the shift, and time-invariant gaps.

**Stopping rule.**
- Evidence is compared **pairwise**, because the assumption is that the overall rate moves but the differences between options do not. There is one evidence score per ordered pair (A vs B, A vs C, B vs D, …).
- In the blog's words: a booking from a user randomly assigned to A raises the evidence that A beats B; a non-booking on A, or a booking on B, lowers it.
- Paper detail: each increment is importance-weighted by the known assignment probability, roughly (1[A_t=a]/w_a)(λX_t − α) + (1[A_t=b]/w_b)(−λX_t − β). Parameters are tuned so that exp(evidence) is a supermartingale whenever b is actually better than a. Each score is therefore an **e-process**, which gives anytime validity: the threshold can be checked every timestep.
- The experiment stops as soon as one option has enough evidence against every other option. The paper's threshold is ln((K−1)/δ). The chance of naming the wrong winner is then below the chosen level, e.g. 5%.
- Paper note: the correctness proof is round-by-round, so it would also go through if only the best arm stays fixed while the gaps drift, "although potentially suffering from a worse sample complexity".

**Sampling rule.**
- Traffic is spread so that **all evidence scores grow at the same pace**. Evidence against a bad page piles up quickly per visitor but it sees few visitors. A good page sees many visitors, but evidence against it builds slowly.
- Worked example from the post. Per visitor, the D/B comparison gains 1 unit, D/A 5 units and D/C 6 units. Allocating about 73% / 15% / 12% equalises growth at about 0.73 units per visitor. With a 5%-error threshold of 10,000 units, all three scores cross after about 13,700 visitors. An even three-way split would grow D/B at only ⅓ unit per visitor and need about 30,000 visitors.
- **Randomisation is essential.** Estimating differences, which is what cancels exogenous effects like the concert rush, "is only possible if the users are assigned at random". Visitors who could not have seen B say nothing about D vs B, so even bad pages keep "a small, slowly shrinking share" of traffic until the end.
- Paper detail: weights are plug-in estimates that maximise the minimum drift under the current gap estimates. They are mixed with forced exploration: w_t = (1 − 1/√t)·w̃_t + 1/(K√t).

**Theory (paper).** ISM is δ-correct. Its sample complexity is of order K(σ² + U²)Δ_min⁻² ln(1/δ), asymptotically as δ → 0. A matching worst-case lower bound, built by drawing shifts from a raised-cosine distribution, shows no method can do fundamentally better up to a constant factor. The paper puts that factor at most 2π² ≈ 20 for gaps small relative to U. Note the U² term: robustness cost grows with how far the background can range, not just with noise.

**Remaining assumptions (post).** The background must move all options together, so the differences stay fixed. The method needs rough bounds on the noise and on how far the background can range. Drifting differences between arms are an open question.

## 3. Impact — potential & realized

**Realized (simulations only; no Booking.com production results reported).**
- Paper setup: K = 4 Bernoulli arms with gaps [0, 0.05, 0.07, 0.1], the gaps of Garivier & Kaufmann's stationary instance. Per-round shifts are drawn uniformly from [0.1, 1], with U = 1 and σ² = 1/4. Optimal weights are [0.4168, 0.3896, 0.1363, 0.0572], "to first order the same" as in the stationary case.
- **Cost.** At δ = 0.1, ISM's empirical mean stopping time was [28,085, 29,470] (95% CI over 1,000 runs). Track-and-Stop needs 3,968 or 4,052 in the same setup *without* shifts. This is the post's "roughly seven times as many samples". The overhead over the theoretical prediction shrinks from about 146–158% at δ = 10⁻¹ to about 5% at δ = 10⁻¹⁰⁰.
- **Reliability.** The right winner was named in every run. When the background bound U was deliberately misspecified (U = 1, ½, ¼ at δ = 0.1), only 4 of 1,000 runs with U = ¼ were wrong; all other runs were perfect.
- The paper lists its limitations: additive common shift, known bounds, an asymptotic upper bound, constants that match only up to universal factors, and synthetic-only evaluation.

**Potential.** One guarantee covers hourly seasonality, weekday/weekend effects, holidays, marketing campaigns and news events, without needing to observe or model any of them. This generalises the team's earlier work (Russac et al., NeurIPS 2021), which handled a known, fixed mix of subpopulations. For an experimentation platform, it offers a safe middle ground between a slow even split and fast-but-fragile adaptive allocation.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Names a real failure mode of production bandit tests and fixes it with an anytime-valid, design-based recipe

The core idea will look familiar to causal-inference people. Randomise with known propensities, importance-weight outcomes, and compare arms within the same randomisation, so that time-varying shocks cancel. That is design-based inference (Horvitz–Thompson style) brought into best-arm identification. The new part is making it work with an e-process stopping rule, plus near-optimal allocation and a matching lower bound. The diagnosis is also valuable on its own: GLRT/Track-and-Stop is either overconfident or never stops once the background moves. Many "bandit A/B" tools in industry run deterministic or near-deterministic allocation with stationary stopping rules, so this is a concrete warning.

The honest caveat is the price. Roughly 7× Track-and-Stop's samples is a comparison against TAS in a world with no shifts. The more relevant question for a practitioner is how ISM compares with an even-split sequential A/B/n test under the same drift, and the post does not give that number. The U² term also means a loose bound on background range directly inflates sample size. Expect experimentation-platform teams that already run multi-arm tests (Booking, and the teams behind Statsig- and Eppo-style bandits) to adopt the "always randomise, keep exploration floors, use pairwise e-processes" pattern, even if they do not adopt ISM wholesale.

### Similar / related work

- [**A General Framework for E-process Stopping Rules in Best-Arm Identification**](2026-12-03-arxiv-e-process-stopping-rules-best-arm-identification.md) (in this bank) — a theory paper that recasts the stationary Chernoff/GLRT stopping rule as an e-process. ISM shows why the GLRT form breaks under shifting means and builds a different, importance-weighted e-process.
- [**Optimal Best Arm Identification with Fixed Confidence**](https://arxiv.org/abs/1602.04589) — Garivier & Kaufmann's Track-and-Stop. It is the asymptotically optimal baseline under stationarity, whose simulation instance ISM reuses.
- [**A/B/n Testing with Control in the Presence of Subpopulations**](https://arxiv.org/abs/2110.15573) — Russac et al. (NeurIPS 2021), the authors' earlier work. It handles a known, fixed mix of subpopulations; ISM drops that assumption.
- [**Adaptive Experimentation Can Hide Model Error: Detection Limits and Falsification Budgets**](2026-11-13-arxiv-adaptive-experimentation-hides-model-error.md) (in this bank) — another warning that adaptive allocation can mislead, and another argument for keeping budget away from the greedy choice.

### Jargon buster

- **Best arm identification (fixed confidence)** — Find the best of K options with error probability at most δ, while using as few samples as possible.
- **Track-and-Stop** — A classic BAI algorithm. It tracks the theoretically optimal traffic proportions and stops via a generalized likelihood-ratio test. It is optimal when each arm's rate is stationary.
- **E-process / anytime validity** — An evidence score whose error guarantee holds no matter when or how often you check it. Peeking every visitor is fine.
- **Importance weighting** — Dividing an observed outcome by the probability that the visitor was assigned to that arm. Averages stay unbiased under adaptive, randomised allocation.
- **Shifting Means** — The paper's model in which every arm's mean moves by the same unobserved amount each round while the gaps between arms stay fixed.
