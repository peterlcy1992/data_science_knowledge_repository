---
id: arxiv-regression-vs-leave-one-out-adjustment-paired-experiments
title: "On regression and leave-one-out adjustment in paired experiments"
source: "arXiv (stat.ME) — Chen & Feng (Mississippi State University, Fudan University)"
url: "https://arxiv.org/abs/2612.50458"
published: "2026-12"
added: "2027-01-01"
category: experimentation-causal
tags: [matched-pairs, regression-adjustment, leverage, bias-variance, design-based-inference, covariate-adjustment, geo-experiments, confidence-intervals]
novelty: 3
sourced_via: "full-text fetch"
---

# On regression and leave-one-out adjustment in paired experiments

**Source:** [arXiv (stat.ME) — Chen & Feng (Mississippi State University, Fudan University)](https://arxiv.org/abs/2612.50458) · Published 2026-12 · Added 2027-01-01
**Category:** Experimentation & Causal Inference · **Tags:** `matched-pairs`, `regression-adjustment`, `leverage`, `bias-variance`, `design-based-inference`, `covariate-adjustment`, `geo-experiments`, `confidence-intervals`

## TL;DR

In a paired experiment, similar units are matched and one of each pair is treated. Adjusting for remaining differences with ordinary regression is slightly biased, and a leave-one-out version removes that bias. This paper shows that the unbiased version is usually not better. In large samples its error is at least as large under mild conditions, and its interval is never shorter. The exception is when the effect in some pair is extremely far from the average. For that case the authors give a rule that can be applied before the experiment starts.

## 1. Business context

- **The design.** Matched pairs are common when there are few units or when units differ a lot. The paper names development economics, education, public health and online advertising.
- **The choice.** Matching is never perfect, so analysts adjust for what is left. Recent work offers an unbiased alternative to plain regression, which looks like the safer option.
- **The question.** Is removing the bias worth the extra noise?

## 2. Technical details

**The two estimators**

- *Regression:* fit one slope for the covariates on all pairs, and adjust every pair with it.
- *Leave-one-out:* adjust each pair with a slope fitted on all the other pairs.

**Where they differ.** Mostly in pairs with high *leverage*, meaning pairs that have a large influence on the slope.

**Good matching creates the problem.** When most pairs are matched closely, the few poorly matched pairs determine the slope almost alone. The authors prove that this does not go away with more pairs when units are sorted on a normally distributed covariate and neighbours are paired. In their simulations with 200 pairs, the highest leverage was typically about 0.5.

**The trade**

- Regression gives a high-leverage pair less weight. This causes bias if the effect in that pair is unusual.
- Leave-one-out must predict that pair from all the others, which can add a lot of variance.

**The data cannot tell you which case you are in.** Each pair is seen under only one assignment. The authors prove that an unusual effect and an equally large prediction error cannot be told apart from the outcomes.

**The rule.** Compute a number, Γ, from the covariates alone. If Γ is at most 1, use regression. Otherwise use leave-one-out. With one high-leverage pair, this means switching at a leverage of about one half. Γ is known before treatment, so the rule can go into the analysis plan.

## 3. Impact — potential & realized

**Realized: simulations with 200 pairs**

| Setting | Highest leverage | Error of leave-one-out relative to regression | Coverage: regression | Coverage: leave-one-out |
|---|---|---|---|---|
| Normal covariate, bounded effects | 0.50 | 1.02× | 96.5% | 96.6% |
| Heavy-tailed covariate, bounded effects | 0.93 | 1.57× | 95.7% | 97.6% |
| Heavy-tailed covariate, effects grow with it | 0.93 | 1.63× | **88.5%** | 96.2% |
| One pair with an extreme effect | 0.70 | 0.70× | **86.8%** | 99.9% |

Error is root mean squared error. Target coverage is 95%.

- **Regression usually had the smaller error.**
- **It can fail.** With very large effect differences, its interval was too narrow. The rule mostly switched to leave-one-out in those cases.
- **The price of the rule.** With heavy-tailed covariates it often chose the longer interval even when it was not needed.

**Realized: a real experiment.** In about 1,400 pairs of small Egyptian firms offered insurance, the rule chose regression for all three outcomes studied. Both methods gave nearly the same answers. For revenue, regression gave −714 pounds a month (−1,275 to −154) and leave-one-out gave −700 (−1,267 to −133).

**Potential.** The authors recommend regression when outcomes are bounded or extreme effects are implausible, and the rule otherwise.

**Limits**

- The results are for large numbers of pairs and a fixed number of covariates.
- When several pairs have high leverage, the rule's guarantee needs extra conditions that rule out extreme effects.
- In a supplementary simulation, all three intervals could fall below the target coverage.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a useful correction to "unbiased is better"

**Why it scores a 3.** The bias–variance trade is old. The new parts are the proof that close matching itself creates the risky pairs, and a switching rule that looks only at covariates.

**Where this applies.** Geo tests with matched markets are the obvious case. There, one giant market often has no good match. That pair has high leverage, and it may also respond differently from the rest.

**Where I would be careful**

- *Small tests.* Geo experiments often have 10 to 30 pairs. The theory and simulations here use far more.
- *Heavy tails are the norm in revenue data.* That is exactly the setting where regression fell to 88.5% coverage when effects scaled with size. Capping the outcome helps.
- *Do not choose after seeing the results.* The value of the rule is that it is fixed in advance.

**What to do on Monday.** For your next matched-pair test, compute the leverage of each pair before launch. If one pair is above 0.5, consider re-matching it, capping the metric or leaving it out of the test.

### Similar / related work

- [**Ensuring Trustworthy Online A/B Testing: Addressing Five Key Questions on CUPED**](2026-10-02-arxiv-cuped-five-questions-bytedance.md) (in this bank) — practical questions on covariate adjustment
- [**Regression Adjustment for Ratios of Treatment Effects in Randomized Experiments**](2026-10-27-arxiv-regression-adjustment-ratios-treatment-effects.md) (in this bank) — adjustment for a different kind of target
- [**Harnessing the Power of Geo-Experimentation: GeoLift at Mercado Libre**](2026-09-13-mercadolibre-geo-experimentation-geolift.md) (in this bank) — experiments with few, very unequal units

### Jargon buster

- **Paired experiment** — Units are matched in twos, and a coin flip decides which one is treated.
- **Leverage** — How strongly one observation can pull a fitted line towards itself, from 0 to 1.
- **Leave-one-out** — Fitting a model on all observations except the one being adjusted.
- **Coverage** — How often a confidence interval contains the true value. A 95% interval should do so 95% of the time.
- **Design-based inference** — Treating only the random assignment as the source of uncertainty.
