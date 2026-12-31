---
id: arxiv-how-much-trust-power-analysis-sampling-uncertainty
title: "How Much Should You Trust Your Power Analysis? The Pitfalls of Ignoring Sampling Uncertainty"
source: "arXiv (stat.ME) — Liu & Yamamoto (Peking University, Waseda University)"
url: "https://arxiv.org/abs/2612.47730"
published: "2026-12"
added: "2026-12-31"
category: experimentation-causal
tags: [power-analysis, sample-size, pilot-studies, minimum-detectable-effect, experimental-design, plug-in-estimators, monte-carlo, effect-sizes]
novelty: 3
sourced_via: "full-text fetch"
---

# How Much Should You Trust Your Power Analysis? The Pitfalls of Ignoring Sampling Uncertainty

**Source:** [arXiv (stat.ME) — Liu & Yamamoto (Peking University, Waseda University)](https://arxiv.org/abs/2612.47730) · Published 2026-12 · Added 2026-12-31
**Category:** Experimentation & Causal Inference · **Tags:** `power-analysis`, `sample-size`, `pilot-studies`, `minimum-detectable-effect`, `experimental-design`, `plug-in-estimators`, `monte-carlo`, `effect-sizes`

## TL;DR

A common way to size an experiment is to plug in the effect found in a pilot or an earlier study. This paper treats the resulting sample size as an estimate and asks how noisy it is. With a true answer of 503 people and a pilot of 100, the middle 90% of calculated sample sizes ran from 93 to 26,012. The average is infinite in theory, because pilots that land near zero call for enormous samples. The authors advise choosing the effect on substantive grounds and reporting the smallest effect the design can detect.

## 1. Business context

- **The habit.** Reviewers, funders and pre-registration forms ask for a power analysis. It needs an effect size, which is what the experiment is meant to find out.
- **How common it is.** Of 580 political-science pre-registrations from 2024 that explained their sample size, 14.5% used an effect from a pilot or earlier study.
- **The cost.** An unlucky pilot can lead to an experiment that is far too small, or to a good idea being dropped.

## 2. Technical details

**The setting.** A two-arm randomized experiment with equal groups and a standard two-sided test. A pilot from the same population supplies the effect and the variance.

**Two calculations, two problems**

- *Power for a fixed sample size.* The formula is curved, so even an unbiased pilot gives a biased answer. The bias can go either way, depending on the true effect, which you do not know.
- *Sample size for a target power.* It is proportional to one over the squared effect. A pilot effect close to zero produces a gigantic number. If the pilot can land near zero, the expected value is infinite.

**Can it be corrected?** The authors tried bootstrap, jackknife and two versions of an analytical correction. None reduced the bias reliably.

**The checks**

- Simulations with 1,000 pilots per design. Results were similar with yes/no outcomes, one-sided tests and covariate adjustment.
- 410 standardized effects from experiments in four leading political-science journals, 2015 to 2024, to see which effect sizes are realistic.

## 3. Impact — potential & realized

**Realized: calculated sample size when the truth is 503** (true effect of 0.25 standard deviations, 80% power)

| Pilot size | Median | Middle 90% of pilots | Average |
|---|---|---|---|
| 100 | 516 | 93 to 26,012 | 1.30 million |
| 2,000 | 500 | 304 to 1,035 | 567 |

- **Even a pilot four times larger than the needed study** gave answers that differed by a factor of three.
- **When the calculation is stable, it is rarely needed.** By then the pilot is generally large enough to detect the effect itself.
- **Power is noisy too.** With a pilot of 50 and a study of 100, the calculated power varied by more than 10 points (one standard deviation) at every effect size tested.
- **The effect estimate is to blame.** When only the variance was estimated from the pilot, the bias nearly disappeared.

**Realized: waiting for a "promising" pilot does not help.** Suppose you go ahead only if a pilot of 100 has a t-statistic between 1 and 2.

- The calculated sample size must then fall between 197 and 785, whatever the truth is.
- With a true effect of 0.25, 40.1% of pilots fall below the threshold and the study is abandoned.

**Realized: typical effects are in the danger zone.** The median published effect was 0.18 standard deviations. Published effects probably overstate the truth, the authors note.

**The authors' advice**

- Choose the effect size for substantive reasons and show results for a range of values.
- If a pilot does inform it, report an interval around the calculated power or sample size.
- Use the pilot for the variance, and report the minimum detectable effect. With 1,000 people it is 0.177 standard deviations, and no effect-size guess is needed.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — an old warning with a sharper reason

**Why it scores a 3.** Statisticians have warned against sizing studies from pilots for 20 years. The infinite average and the "promising pilot" arithmetic make the case easier to win in a meeting.

**Product teams do the same thing under another name.** "The last test showed +1.2%, so size the next one for +1.2%" is a pilot-based power analysis. It is often worse, because the last test was picked for being a winner, so its lift is probably inflated.

**Product teams also have an advantage.** The variance of a metric is well known from logs. The paper shows this is the harmless input. So the minimum detectable effect is cheap to get right.

**Where I would be careful**

- *The infinite average is a warning, not a typical outcome.* The median was close to the truth. The wide interval is the practical problem.
- *Pilots are still useful* for testing logging, uptake and variance.
- *The paper does not cover pooling many past experiments.* A distribution of past effects is a much better guide than one of them.

**What to do on Monday.** Open your sample-size template. Replace the "expected lift" field with "smallest lift that would change our decision". Then add a line that shows the minimum detectable effect for one, two and four weeks of traffic.

### Similar / related work

- [**Unlocking 66% Faster Experiments with Covariate Adjustment: Power Analysis for Clustered Data, Ratio Metrics, and OLS Regression**](2026-10-12-instacart-covariate-adjustment-power-analysis-clustered-data.md) (in this bank) — power analysis on production experiment data
- [**Monte Carlo Power Analysis for Small-System A/B Trials: Detecting Differences in Newsletter Engagement**](2026-11-26-arxiv-monte-carlo-power-analysis-small-system-ab-newsletter.md) (in this bank) — simulated power for small A/B tests
- [**Adapting to effective multiplicity in the winner's curse problem**](2026-12-24-arxiv-cumulative-gap-winners-curse-effective-multiplicity.md) (in this bank) — why the lift of a past winner is inflated

### Jargon buster

- **Statistical power** — The chance that a test detects an effect that is really there.
- **Minimum detectable effect** — The smallest true effect a design will detect with a chosen power, often 80%.
- **Plug-in estimate** — A calculation that treats an estimated input as if it were the truth.
- **Standardized effect** — The effect divided by the standard deviation of the outcome.
- **Jensen's inequality** — The average of a curved function is not the function of the average. This is where the bias comes from.
