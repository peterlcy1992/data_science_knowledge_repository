---
id: arxiv-random-forest-max-selection-bias-feature-importance
title: "When Independent Noise Outranks Correlated Signal: Max-Selection Bias in Random Forests"
source: "arXiv (stat.ML) — Durst, Fröhlich & Behr (University of Regensburg)"
url: "https://arxiv.org/abs/2612.38959"
published: "2026-12"
added: "2026-12-25"
category: statistical-modeling
tags: [random-forest, feature-importance, shap, permutation-importance, correlated-features, low-signal, bias, model-interpretation, simulation]
novelty: 4
sourced_via: "full-text fetch"
---

# When Independent Noise Outranks Correlated Signal: Max-Selection Bias in Random Forests

**Source:** [arXiv (stat.ML) — Durst, Fröhlich & Behr (University of Regensburg)](https://arxiv.org/abs/2612.38959) · Published 2026-12 · Added 2026-12-25
**Category:** Statistical Modeling · **Tags:** `random-forest`, `feature-importance`, `shap`, `permutation-importance`, `correlated-features`, `low-signal`, `bias`, `model-interpretation`, `simulation`

## TL;DR

Random forests choose each split by picking the feature that looks best. The authors show this contest is unfair to correlated features: ten near-copies get roughly one ticket between them, while ten unrelated features get ten. When the signal is weak, pure noise that is independent can rank above real drivers that are correlated. In simulations the problem shows up in built-in importance, permutation importance and TreeSHAP when they are computed on training data. Testing on held-out data did not fix it. It often pushed the ranking the other way.

## 1. Business context

- **The habit.** Fit a forest, read off the top features, and call them the drivers of churn, conversion or risk.
- **Where it goes wrong.** Business data is often weakly predictive and full of correlated groups: visits, sessions, clicks and time on site. Those are the two conditions this bias needs.
- **What it costs.** A real driver hidden in a correlated group is dropped, and an irrelevant but independent feature gets investigated.

## 2. Technical details

**The mechanism**

1. At each split, every feature offers its best improvement, and the largest wins.
2. In weak data, that improvement is mostly luck.
3. Correlated features have similar luck, so they act like fewer contestants. Independent features each get their own draw.

**The main result.** Take a group of *c* identical features and a target unrelated to anything. For a one-split tree with fixed cut points and a large sample, each independent feature is chosen *c* times as often as each member of the group, and earns *c* times the importance. For Gaussian and symmetric yes/no features, the ratio climbs steadily from 1 to *c* as correlation rises.

**Not the usual explanations.** It is separate from two known problems: features with more possible cut points being favoured, and importance being shared out among correlated features. The theory rules both out by design.

**A correction.** An existing method by the same group, LosawRF, reweights rows so each candidate feature looks independent of the others. The authors show it can work for a different reason than intended: it inflates the scores of correlated features. They tune the amount of inflation by fitting forests to *random* targets until importance no longer depends on correlation.

## 3. Impact — potential & realized

**Realized: simulation.** 100 features, half in a correlated block, 1,000 rows, 100 trees of depth five.

| Signal strength (signal-to-noise) | Independent noise outranks correlated signal when correlation is at least |
|---|---|
| 0.01 | 0.4 for all three training-data methods |
| 0.1 | 0.9 for all three training-data methods |
| 1 (built-in importance only) | 0.99 |

- **Real genetic data, simulated outcome.** With 50 variants from 936 plants, weakly correlated noise outranked highly correlated signal at signal-to-noise of 0.03 and below.
- **Held-out methods.** With no signal at all, three of the four tested favoured the *correlated* features instead. The fourth was balanced, but barely separated signal from noise when the signal was weak.
- **The corrected method** was balanced with no signal, except at a correlation of 0.99, and in the genetic example it ranked the signal features on top whenever there was any signal.

**Potential.** Trying the forest on simulated random targets is a check anyone can run: the resulting ranking shows the bias of your own data set.

**Limits stated by the authors.** The theory covers a single split, fixed cut points and no signal. Deeper trees, adaptive cuts and weak signals are supported by simulation only. The correction needs many forest fits and stops working near perfect correlation.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a simple mechanism, proved cleanly, that undermines a very common habit

**What is new.** Others had seen forests favour uncorrelated features and guessed why. This paper proves the mechanism in a clean setting and gives its size. "Correlated features share one lottery ticket" is easy to carry into a review meeting.

**Why it matters beyond built-in importance.** Many teams moved to SHAP to escape the known flaws of built-in importance. SHAP explains the forest you fitted. If the forest ignored a feature, SHAP will faithfully report that it was ignored.

**Caveats**

- *It is a weak-signal problem.* At a signal-to-noise ratio of 1, correlated drivers stayed on top until correlation was almost perfect. If your model predicts well, worry less.
- *Default settings here are harsh.* The forests considered every feature at every split. The authors report that sampling features per split reduces the bias, though it does not remove it.
- *Gradient boosting was not studied.* It also picks the best split greedily, so I would expect something similar, but that is my inference.

**What to do on Monday.** Shuffle your target column, refit, and record the importance ranking. Repeat about 50 times. Any feature group that ranks high on shuffled targets is getting a free ride, and your real ranking should be read against that baseline. Then report importance for correlated *groups*, not single features.

### Similar / related work

- [**Collective Wisdom of Models: Advanced Feature Importance Techniques at Meta**](2026-09-12-meta-global-feature-importance-collective-models.md) (in this bank) — pools importance across many models; pooling would not cancel a bias they all share
- [**Decorrelated feature importance from local sample weighting**](https://arxiv.org/abs/2508.06337) — the correction method analysed here, by the same authors
- [**Integrating Random Forests and Generalized Linear Models for Improved Accuracy and Interpretability**](https://arxiv.org/abs/2307.01932) — MDI+, which reported the pattern earlier and explained it informally

### Jargon buster

- **Random forest** — An average of many decision trees, each grown on a random sample of the data.
- **MDI (built-in importance)** — How much a feature's splits improved the fit, added up over all trees.
- **Permutation importance** — How much worse the model gets when one feature's values are shuffled.
- **TreeSHAP** — A method that divides each prediction into contributions from each feature.
- **Signal-to-noise ratio** — Explainable variation divided by random variation; 0.01 means almost all noise.
- **Held-out data** — Data the model did not see while training.
