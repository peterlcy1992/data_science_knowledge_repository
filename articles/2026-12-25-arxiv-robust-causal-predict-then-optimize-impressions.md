---
id: arxiv-robust-causal-predict-then-optimize-impressions
title: "Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation"
source: "arXiv (cs.LG) — Gopalakrishnan et al."
url: "https://arxiv.org/abs/2612.38114"
published: "2026-12"
added: "2026-12-25"
category: experimentation-causal
tags: [dose-response, long-term-effects, budget-allocation, doubly-robust, cvar, linear-programming, predict-then-optimize, optimizers-curse, membership]
novelty: 3
sourced_via: "full-text fetch"
---

# Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation

**Source:** [arXiv (cs.LG) — Gopalakrishnan et al.](https://arxiv.org/abs/2612.38114) · Published 2026-12 · Added 2026-12-25
**Category:** Experimentation & Causal Inference · **Tags:** `dose-response`, `long-term-effects`, `budget-allocation`, `doubly-robust`, `cvar`, `linear-programming`, `predict-then-optimize`, `optimizers-curse`, `membership`

## TL;DR

A membership programme must decide how often to promote each benefit to each customer segment. This paper estimates how long-term spend responds to more use of each benefit, then allocates a budget with a linear program that also guards against bad outcomes. In a simulated benchmark, using causal estimates raised long-term uplift by 54% over maximizing engagement and by 39% over using plain correlations. The safety layer left the average unchanged and softened the worst cases. There is no production test: the authors say the absolute numbers should not be read as production estimates.

## 1. Business context

- **The decision.** Home-page slots, emails and notifications are limited. Each impression has a cost, and some benefits, such as free shipping, cost money when used.
- **Three traps**
  - *Diminishing or negative returns.* More reminders help, then annoy.
  - *Confounding.* Engaged members use more benefits and also spend more, so correlation overstates the effect.
  - *Thin data on new benefits*, whose early effects may not last.

## 2. Technical details

**Step 1: estimate full response curves.** For each benefit and segment, estimate long-term spend at every level of usage, not just an average effect. The estimator is doubly robust: it stays consistent if either the outcome model or the usage model is right.

**Step 2: allocate.** Cut each curve into usage levels and let a linear program choose the mix within budget. Splitting a segment's traffic between two levels is allowed, which makes the linear program exact rather than an approximation.

**Step 3: plan for being wrong.** Generate many plausible versions of the curves. Maximize a blend of the average result and the average of the worst 10% of cases (CVaR). Shocks to a benefit are shared across segments, because a fading novelty effect would hit them all.

**Serving.** The program also yields a price for budget, which turns the plan into a real-time score: predicted use × long-term value − cost.

**Test bed.** Synthetic logs for 8 benefits × 4 segments, with known true curves and deliberate confounding. There are 40 data sets, each evaluated under 200 random shocks.

## 3. Impact — potential & realized

**Realized (simulation only)**

| Policy | Long-term uplift ($ per member per quarter) | Share of best possible | Worst-10% average |
|---|---|---|---|
| Maximize engagement | 9.85 | 54.2% | 5.17 |
| Correlational curves | 10.90 | 60.0% | 6.88 |
| Causal, slope only | 11.16 | 61.4% | 7.54 |
| Causal, full curve | 15.17 | 83.5% | 10.97 |
| Causal, full curve + safety layer | **15.20** | **83.6%** | **11.41** |

- **The full curve matters.** Using only the local slope loses most of the benefit, because it cannot see saturation or fatigue.
- **Safety pays when budgets are tight.** It improved the worst-10% average by 34% at the smallest budget. At large budgets it cost 1.5–2.3% of the average for no gain in the tail.
- **Plans overpromise.** The causal plan expected 33.4 and delivered 15.2.

**Assumptions stated by the authors.** No unmeasured confounding, impressions work only through usage, and effects of different benefits add up. They recommend checking slopes against randomized exposure tests and running a holdout A/B test next.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — known parts assembled well, and an unusually clear demonstration of what each part buys

**What is new.** Response curves, knapsack budgets and CVaR are all standard. The value is in the ablation: causal adjustment and the full curve do the heavy lifting, and robustness is a modest finishing touch.

**Two numbers the paper passes over**

- *The marginal dollar loses money.* The program's price for budget is about 0.89: one more dollar buys $0.89 of long-term sales. And that is sales, not profit. Overall, a spend of 15.15 per member buys 15.20 of sales, though part of that cost is opportunity cost rather than cash. In this simulation the sensible advice may be to spend less, and the framework is set up to answer that question.
- *The overpromise barely shrinks.* The safety layer reduces the gap between plan and outcome from 18.5 to 17.8. Do not present its forecast to finance as if it were corrected.

**Other caveats**

- The simulated world satisfies the method's assumptions, and by default the planner is told the true size of the shocks.
- The text still contains an unfinished citation marked "TODO". Treat it as an early draft.

**What to do on Monday.** Do not start with the optimizer. For your two largest promotions, randomize *how much* exposure people get at three or four levels, and plot the long-term response. If the curve flattens or turns down before today's level, you have found savings without any optimization.

### Similar / related work

- [**LCM-Promo: An LLM-Based Uplift Model for Promotion Allocation**](2026-10-28-arxiv-lcm-promo-llm-uplift-promotion-allocation.md) (in this bank) — a promotion-response curve that did reach a production A/B test
- [**Causal Effect Estimation Under Uncertain Statistical Surrogacy**](2026-11-20-arxiv-saces-causal-effects-uncertain-statistical-surrogacy.md) (in this bank) — what goes wrong when a short-term metric is trusted too much as a stand-in
- [**Nonparametric methods for doubly robust estimation of continuous treatment effects**](https://arxiv.org/abs/1507.00747) — the basis for the response-curve estimator
- [**Uplift modeling with continuous treatments: a predict-then-optimize approach**](https://arxiv.org/abs/2412.09232) — the framework this paper extends

### Jargon buster

- **Dose-response curve** — How the outcome changes as the amount of treatment goes up.
- **Confounding** — When a third factor, such as loyalty, drives both the treatment and the outcome.
- **Doubly robust** — An estimator with two chances to be right: either of its two models can be wrong, but not both.
- **Optimizer's curse** — Picking the option with the best estimate means picking one that is probably overestimated.
- **CVaR** — The average result across the worst cases, for example the worst 10%.
- **Shadow price (dual)** — How much the best achievable result would improve with one more unit of budget.
