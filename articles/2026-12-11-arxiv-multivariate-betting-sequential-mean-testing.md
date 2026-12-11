---
id: arxiv-multivariate-betting-sequential-mean-testing
title: "Multivariate Betting: Leveraging the Covariance for Sequential Mean Testing"
source: "arXiv (stat.ME) — Arnold (CWI Amsterdam), Masini & Ziegel (ETH Zürich)"
url: "https://arxiv.org/abs/2612.14533"
published: "2026-12"
added: "2026-12-11"
category: statistical-modeling
tags: [e-processes, testing-by-betting, anytime-valid-inference, sequential-testing, multiple-metrics, intersection-hypothesis, covariance, kelly-betting, oregon-health-insurance-experiment, ab-testing]
novelty: 4
sourced_via: "full-text fetch"
---

# Multivariate Betting: Leveraging the Covariance for Sequential Mean Testing

**Source:** [arXiv (stat.ME) — Arnold, Masini & Ziegel](https://arxiv.org/abs/2612.14533) · Published 2026-12 · Added 2026-12-11
**Category:** Statistical Modeling · **Tags:** `e-processes`, `testing-by-betting`, `anytime-valid-inference`, `sequential-testing`, `multiple-metrics`, `intersection-hypothesis`, `covariance`, `kelly-betting`, `oregon-health-insurance-experiment`, `ab-testing`

## TL;DR

Sebastian Arnold, Pietro Masini and Johanna Ziegel study anytime-valid tests of "the treatment improves *none* of p metrics" — e.g. an online A/B test that should flag design B if it beats A on at least one of dwell time, CTR or conversion. The standard approach averages per-metric e-processes; the authors show that a single bettor staking on all metrics jointly, with bets chosen by a quadratic programme that uses the covariance between metrics, accumulates evidence faster — super-additively when metrics are negatively correlated. Re-analysing the Oregon Health Insurance Experiment on 8 endpoints, the joint bet reached a final log-wealth of 148 versus 38 for averaging.

## 1. Business context

- **The problem.** Sequential, one-sided, multivariate mean testing arises "whenever several one-sided claims must hold simultaneously". Two of the paper's own motivating examples: (1) is a candidate forecasting model at least as good as all p competitors (losses under a proper scoring rule)? (2) online A/B testing across several metrics, where the experimenter continuously monitors whether B beats A on any of them.
- **The standard tool and its costs.** E-processes give anytime validity (peek as often as you like). For an intersection null, the standard route is to average per-coordinate e-processes, and the arithmetic mean is "essentially the only admissible" symmetric merge. But averaging has a **dilution cost** — if only one metric is truly better, its e-process must reach about p/α instead of 1/α — and a **pooling cost**: it's like p separate bettors who never share winnings, so the average grows only as fast as its fastest component.

## 2. Technical details

**Testing by betting.** For bounded coordinates (‖X_t‖∞ ≤ 1), Clerico (2026) showed every e-process for this null is dominated by one of the form E_t = ∏(1 + λ_s'X_s) with λ_s in the simplex-like set Λ (non-negative, summing to ≤ 1). So the problem reduces to choosing a **multivariate bet** λ each round. Optimality criterion: expected log-growth ("e-power"), à la Kelly.

**Growth-optimal bet.** The authors characterise optimal bets as constrained maximisers of a **quadratic functional** (a second-order expansion of log-growth, essentially a mean-variance portfolio problem). The solution's *active set* identifies which metrics are worth betting on. Sign of correlation matters: with positive correlation the gain over the best single coordinate is at most additive; with negative correlation, bets hedge each other, allowing larger stakes at the same risk, and the gain can be **super-additive**. Lower bounds on expected rejection time split the advantage into a dilution term and a covariance term. In general: optimal joint growth ≥ best single-coordinate growth ≥ averaging's growth.

**Gaussian case.** When the covariance is unknown it enters validity. The naive plug-in of the sample covariance does *not* give an e-process. Their fix is an **epoch construction**: refit on a geometric grid of times and inflate the sample covariance by quantiles of a Wishart pivot, restoring time-uniform error control at a slightly increased level α + δ.

**Strategies compared.** Avg (averaging, aGRAPA per coordinate), MV (plug-in of the quadratic-surrogate bet), UP (universal-portfolio mixture over constant bets), and oracle versions.

**Simulations (selected).** Bounded p = 3, μ = (0.10, 0.10, 0.10): mean rejection time Avg 97.9 vs MV 51.8 vs UP 44.2 at ρ = −0.4; 112.1 / 76.2 / 58.6 at ρ = 0; at ρ = 0.8 Avg and MV are similar (150.8 vs 152.7). With one isolated violation, gains are small (101.1 vs 96.4). In Gaussian settings with unknown covariance, the naive plug-in had type-I error up to 0.181 (p = 9) versus ≤ 0.007 for the corrected strategies; in a few Gaussian configurations averaging beat the joint bet (e.g. p = 9 single isolated violation: Avg 353 vs MV 420).

## 3. Impact — potential & realized

**Realized (case study: Oregon Health Insurance Experiment, run retrospectively as a sequential test).** 16,702 single-member-household lottery respondents; 8 endpoints oriented so larger = better for the selected group (outpatient visit, out-of-pocket expense, borrowing/skipping bills for medical costs, PHQ-2, poor-mental-health days, fair/poor self-rated health, happiness, ED visit); 6,609 selected/non-selected pairs ordered by survey return date; stakes capped at ω = 0.7.
- Final log-wealth: **MV 148, UP 143, Avg 38**.
- MV puts almost two-thirds of its budget on (visits, expenses): both have the strongest signals (d = 0.15) and are negatively correlated (ρ = −0.42) — "more visits generate more medical bills". On that pair alone the growth rate is 0.0186 per pair, 2.9× the better single rate and 1.7× their sum: the super-additive case.
- The best constant bet in hindsight would have reached 162; regrets of 14 (MV) and 19 (UP) are well below the theoretical bound p·log(T + 1) ≈ 70.
- Results were qualitatively similar across random pairings (appendix).

**Trade-off (authors' discussion).** The joint bet must learn p(p + 3)/2 parameters versus 2p for averaging, so at practical sample sizes averaging can sometimes win — the finance analogue is mean-variance portfolios losing to naive 1/p diversification. They suggest hybrid strategies (data-driven interpolation, or betting jointly only on an online-selected subset).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A clear, practical answer to "how do I monitor several metrics with one anytime-valid test?"

Experimentation platforms routinely face multi-metric decisions and increasingly use e-values for continuous monitoring, but the default "average the per-metric e-processes" quietly throws away power. This paper explains exactly where the loss comes from (dilution vs pooling), gives a solvable QP for the better bet, and — importantly for practitioners — flags that the naive covariance plug-in breaks validity in the Gaussian case. The negatively-correlated-metrics result is directly relevant to product experiments: engagement vs cost, revenue vs refunds, and visits vs bills all move in opposite "good" directions.

Caveats: the hypothesis is "B is better on *at least one* metric" — a screening question, not a launch decision that needs guardrails to hold. The case study is a retrospective pairing of a completed survey, not a live sequential experiment. Still, expect sequential-testing libraries to add a joint-bet option.

### Similar / related work

- [**Anytime-Valid Inference in Linear Models with Clustered Outcomes**](2026-10-20-arxiv-anytime-valid-clustered-linear-models.md) (in this bank) — anytime-valid multivariate tests in the regression setting.
- [**Robust Best Arm Identification**](2026-12-10-booking-robust-best-arm-identification.md) (in this bank) — Booking.com's pairwise importance-weighted e-processes for multi-arm tests.
- [**Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation**](2026-12-11-arxiv-accept-rules-autonomous-experimentation-noise.md) (in this bank) — shows the power cost of anytime-valid gates at short horizons, the other side of this paper's efficiency argument.
- [**Estimating means of bounded random variables by betting**](https://arxiv.org/abs/2010.09686) — Waudby-Smith & Ramdas; the univariate betting machinery this generalises.

### Jargon buster

- **E-process** — A running evidence score that, under the null, behaves like a fair bettor's wealth; rejecting when it exceeds 1/α keeps the error rate ≤ α at any stopping time.
- **Testing by betting** — Framing a test as a gambler betting against the null; if the null is true the gambler can't systematically get rich.
- **Intersection hypothesis** — "All p sub-hypotheses are true", e.g. "B improves none of the metrics".
- **Dilution vs pooling cost** — Averaging p e-processes needs ~p times more evidence when only one metric matters (dilution) and can't combine winnings across metrics (pooling).
- **Kelly / log-growth** — Choosing stakes to maximise expected log-wealth, which minimises expected time to reach a target.
