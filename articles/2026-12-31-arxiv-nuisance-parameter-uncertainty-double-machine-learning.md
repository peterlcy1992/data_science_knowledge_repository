---
id: arxiv-nuisance-parameter-uncertainty-double-machine-learning
title: "Accounting for nuisance parameter uncertainty in two-stage, doubly robust, and double machine learning estimation"
source: "arXiv (stat.ME) — Wu, Miles & Antonelli (University of Florida, Columbia University)"
url: "https://arxiv.org/abs/2612.39181"
published: "2026-12"
added: "2026-12-31"
category: experimentation-causal
tags: [double-machine-learning, doubly-robust, cross-fitting, variance-estimation, interval-coverage, bart, observational-studies, nuisance-models]
novelty: 4
sourced_via: "full-text fetch"
---

# Accounting for nuisance parameter uncertainty in two-stage, doubly robust, and double machine learning estimation

**Source:** [arXiv (stat.ME) — Wu, Miles & Antonelli (University of Florida, Columbia University)](https://arxiv.org/abs/2612.39181) · Published 2026-12 · Added 2026-12-31
**Category:** Experimentation & Causal Inference · **Tags:** `double-machine-learning`, `doubly-robust`, `cross-fitting`, `variance-estimation`, `interval-coverage`, `bart`, `observational-studies`, `nuisance-models`

## TL;DR

Double machine learning uses flexible models to adjust for confounders, then reports a standard error as if those models were exact. This paper shows when that is wrong. Cross-fitting, the usual safeguard, captures part of the extra noise but not all of it, so intervals can be too narrow and sometimes too wide. In the worst simulated case, 95% intervals covered the truth 74% of the time without cross-fitting and 89% with ten folds. A proposed correction adds the missing piece.

## 1. Business context

- **The setting.** Without a randomized test, teams estimate effects by modelling who gets treated and what outcome to expect. These helper models are called nuisance models.
- **The shortcut.** Standard software plugs in the fitted models and ignores that they would differ on another sample. Theory allows this when the models learn fast enough.
- **The gap.** With moderate data, many covariates or rough relationships, they may not. The reported interval is then too confident.

## 2. Technical details

**Two sources of noise.** An estimate varies because of the people it averages over, and because the helper models were fitted on a random sample. The usual formula counts mainly the first.

**What cross-fitting does to the error bar**

- Each fold uses models trained on the other folds, so differences between folds reveal some of the model noise.
- Training sets overlap, so estimates from different folds are correlated. Positive correlation makes the reported error too small. Negative correlation can make it too large.
- The theory gives no best number of folds. In the simulations, more folds tended to work better, and two folds were not enough for reliable error bars.

**The correction.** Add a second term: how much the estimate moves when the helper models vary, with the data held fixed. The authors get this from draws of a Bayesian model (BART, a sum of many small trees). They show the total is, on average, never too small.

**An alternative.** Combine resampled data with model draws, and read the interval off the 2.5% and 97.5% points.

**The tests.** Three simulated scenarios with 2 or 15 covariates and 100 to 800 people, 500 repetitions each. Then a health survey with 1,370 people and 35 covariates.

## 3. Impact — potential & realized

**Realized: the worst simulated case for the average effect (target coverage 95%)**

| Method | Reported error ÷ true error | Coverage |
|---|---|---|
| No cross-fitting, usual error bar | 0.62 | 74.4% |
| Ten folds, usual error bar | 0.87 | 89.0% |

- **The corrected version** generally came closer to 95% than standard double machine learning. The paper shows this in charts, so exact figures are not in the text.
- **It can go the other way.** In one scenario with 800 people and ten folds, the usual error bar was 16% too large.
- **The resampling interval** was close to 95% in nearly all cases, and slightly below in one.

**Realized: vitamin B9 and cholesterol**

- Noise from the helper models made up 36% of the estimated variance on average.
- Even with ten folds, the correction widened intervals by 19% on average.
- The curves suggest that higher folate goes with lower LDL and higher HDL cholesterol. The authors say moderate uncertainty limits the conclusions.

**Limits**

- The correction addresses variance only. Bias from slowly learning models is outside the paper's scope.
- It needs draws that describe how the helper models vary, which costs computing time. For flexible models, the authors leave the conditions that would guarantee these draws are right to future work.
- When the two noise sources are of similar size, the paper shows the correction is conservative but not that it is exact.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a precise answer to a question most users never ask

**What is new.** It was known that ignoring nuisance noise can shrink intervals. The new part is working out what cross-fitting does to the error bar, including that it can overstate the noise.

**The practical message is about sample size.** Double machine learning is often sold as "use any model, get valid intervals". That is a large-sample promise. The simulations here stop at 800 people and the survey has 1,370.

**Where I would be careful**

- *These scenarios are built to be hard.* Treatment probability jumps from 10% to 90% at a threshold. Smoother problems should be kinder.
- *The correction depends on Bayesian models.* If your pipeline uses gradient boosting, you will need another way to get draws, such as refitting on bootstrap samples. The paper does not test that.
- *Large product datasets may be fine.* With millions of rows and a few dozen covariates the missing term could be tiny. Check it before you add complexity.

**What to do on Monday.** Take one double machine learning result that sits near significance. Re-run it 20 times with different random fold splits and compare the spread of the estimates with the reported standard error. This captures only part of the missing noise, so if the spread is already large, treat the interval as too narrow.

### Similar / related work

- [**When Sample-Splitting Choices Matter in TMLE and AIPW: Cross-Fitting, Targeting, and Repetition**](2026-10-15-arxiv-tmle-aipw-sample-splitting-cross-fitting.md) (in this bank) — how splitting choices change doubly robust estimates
- [**Introduction to Causal Inference Using Double Machine Learning**](2026-09-22-microsoft-double-machine-learning.md) (in this bank) — an introduction to the method
- [**Does Predictive Performance Translate to Causal Performance? Evaluating tabular foundation models as nuisance learners for causal effect estimation**](2026-11-11-arxiv-tabular-foundation-models-nuisance-learners-causal-estimation.md) (in this bank) — whether better predictions give better causal estimates

### Jargon buster

- **Nuisance model** — A helper model you must fit but do not care about, such as the chance of being treated.
- **Doubly robust** — An estimate that is right if either the treatment model or the outcome model is right.
- **Cross-fitting** — Fitting helper models on some folds and using them on the others, then rotating.
- **Coverage** — How often an interval that claims 95% contains the truth.
- **BART** — Bayesian additive regression trees, a flexible model that also reports its own uncertainty.
