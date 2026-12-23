---
id: arxiv-tipping-fractions-regression-conclusions
title: "Tipping Fractions for Regression Conclusions"
source: "arXiv (econ.EM / stat.ME) — Konrad & Kuschnig (WU Vienna; Monash)"
url: "https://arxiv.org/abs/2612.31775"
published: "2026-12"
added: "2026-12-23"
category: statistical-modeling
tags: [robustness, sensitivity-analysis, attrition, influential-observations, breakdown-point, regression, selective-loss, confidence-intervals, randomized-experiments, reporting-standards]
novelty: 4
sourced_via: "full-text fetch"
---

# Tipping Fractions for Regression Conclusions

**Source:** [arXiv (econ.EM / stat.ME) — Konrad & Kuschnig (WU Vienna; Monash)](https://arxiv.org/abs/2612.31775) · Published 2026-12 · Added 2026-12-23
**Category:** Statistical Modeling · **Tags:** `robustness`, `sensitivity-analysis`, `attrition`, `influential-observations`, `breakdown-point`, `regression`, `selective-loss`, `confidence-intervals`, `randomized-experiments`, `reporting-standards`

## TL;DR

A regression estimate can be precise and still rest on a small part of the data. The tipping fraction is the smallest share of the population whose selective loss would overturn a stated conclusion, with the control adjustments held fixed. This paper gives an exact way to count it in a sample (one sort) and, as its main contribution, a confidence interval for the population share. In the Mindspark education experiment, dropping 31 of 535 students at worst would halve the estimated math gain. The 95% interval for that share, 3.4% to 8.6%, lies entirely below the 13.6% of participants who lack scores.

## 1. Business context

- **The question decision-makers ask.** "How fragile is this result?" A standard error answers for random sampling noise. It says nothing about data lost *selectively*: attrition, non-response, or a filter that removed the wrong people.
- **What is offered.** A "third number" beside the estimate and its standard error. If the share that could plausibly be missing is below the tipping fraction, no pattern of loss of that size can overturn the conclusion.
- **Why it differs from a standard error.** Standard errors shrink as samples grow. The tipping fraction converges to a fixed property of the population, so more data will not make a thinly supported result robust.
- **The conclusion is yours to state.** "The effect is positive", "it exceeds a policy threshold", or "it keeps at least half its size".

## 2. Technical details

**Support scores.** After adjusting outcome and treatment for controls once, each observation gets a signed score: how much it supports the slope staying above the chosen floor. The scores sum to the net support for the conclusion.

**Counting in a sample**

1. Compute the scores with the full-sample adjustments.
2. Sort them from most to least supportive.
3. Remove from the top until net support is exhausted. That count is the exact minimum. Interpolating within the last deletion estimates the population share.

**Why keep the adjustments fixed?** It leaves every remaining point where it was, which makes the problem exact and easy to solve. The authors then refit the full regression without the selected observations as a check.

**Inference, the main contribution.** The scores are themselves estimated, and deleting the most supportive observations breaks the usual orthogonality to the controls, so that estimation error matters at first order. The paper derives the correction and builds an interval by testing, at each candidate share, whether support remains. There is no need to estimate the density of the scores.

**Compared with AMIP.** The well-known approximation of Giordano, Meager and Broderick ranks observations by influence alone. This method also counts the identifying variation lost with each deletion.

**Simulations.** 38 combinations of design, sample size and conclusion, 12,000 replications each. Coverage of nominal 95% intervals ranged from 94.3% to 97.3%.

## 3. Impact — potential & realized

**Realized: three re-analyses**

| Study | Conclusion | Observations to tip it |
|---|---|---|
| Mindspark, math | Gain at least half its size | 31 of 535 (5.8%); population 95% CI 3.4–8.6% |
| Mindspark, math | Gain is positive | 77 of 535 (14.4%); interval starts at 8.4% |
| Mindspark, Hindi | Gain at least half its size | 17 of 537 (3.2%); population 95% CI 1.1–5.4% |
| STAR college experiment | Combined-offer effect at least half its size | 8 of 729 women |
| Ruggedness and income | Sign of the Africa differential | 10 of 170 countries |

- **Against real attrition.** 13.6% of Mindspark participants lack usable scores. A worst-case loss of that size would halve the population gain. Whether it could erase the gain is left open, because that interval includes 13.6%.
- **Who tips it matters.** All eight STAR women selected had received the combined offer, a group of only 62. That is 1.1% of the sample but 12.9% of the arm.
- **Approximation can mislead.** In the ruggedness case, AMIP's first-order approximation needs 31 deletions where the exact count is ten. Those ten countries hold 53% of the identifying variation.

**Limits stated.** Coverage is pointwise, for independent observations; clustered data need a separate argument. Intervals for loss confined to one arm are an open question.

**Potential.** A four-step reporting routine: state the conclusion and a loss benchmark, report the count and interval, describe who is in the tipping set, and refit without them.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns "how many rows would I have to drop?" into an estimate with a confidence interval

**What is new.** Asking how few observations overturn a result is not new; AMIP made it popular. What was missing was a *population* quantity with an interval, so the answer can be set against an attrition rate. The exact one-sort calculation under fixed adjustments is a bonus.

**Read it as worst case, not as probability.** A small tipping fraction does not say the result is wrong, or that outliers drive it. The paper's own example makes this vivid: with an identical effect of 0.2 standard deviations for everyone, adversarially losing 4.5% of the population makes the comparison vanish. Small effects in noisy data will always tip easily. So compare the number with a plausible *selective* loss, and look at who is in the set.

**For product experiments.** This fits three familiar worries: users missing from logging, bot or outlier filters, and survivorship in retention analyses. If a filter removes 2% of users and the tipping fraction for "positive" is 1%, the filter deserves a careful look before the launch decision.

**Caveats**
- *Pooled shares can flatter.* In STAR, 1% of the sample was 13% of the arm that mattered. Always report the share by arm.
- *Independence is assumed.* Session-level or multi-event data need aggregation to the randomization unit first.
- *No interval appears when the estimate is not above the floor*, so it is a tool for positive findings, not for nulls.

### Similar / related work

- [**Sensitivity Analysis for Treatment Effect Varieties with Application to Difference-in-Differences**](2026-12-21-arxiv-sensitivity-analysis-treatment-effect-varieties-did.md) (in this bank) — another way to ask how far an assumption can bend before a conclusion fails
- [**Diagnosing Included Variable Bias from Mismeasured Confounders**](2026-12-21-arxiv-included-variable-bias-mismeasured-confounders.md) (in this bank) — fragility from a badly measured control rather than from lost data
- [**An Automatic Finite-Sample Robustness Metric (AMIP)**](https://arxiv.org/abs/2011.14999) — the approximation this paper sharpens and extends to population inference

### Jargon buster

- **Tipping fraction** — The smallest share of the population whose selective removal overturns a stated conclusion.
- **Selective loss** — Missing data that depends on the outcome or on who people are, not on chance.
- **Attrition** — Participants who drop out before the outcome is measured.
- **Identifying variation** — The part of the treatment variable not explained by the controls; the slope is estimated from it.
- **Support score** — How much a single observation props up, or works against, the conclusion.
- **Breakdown point** — How much contamination an estimate can take before it can be made meaningless.
- **Pointwise coverage** — The interval is correct for each fixed population, with no guarantee that holds equally well across all of them.
