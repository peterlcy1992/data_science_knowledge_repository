---
id: arxiv-model-estimation-error-reliability-player-metrics
title: "Model-estimation error and the reliability of model-derived player metrics: evidence from soccer and basketball"
source: "arXiv (stat.AP) — Guan, Zhou & Wang (York University, TY Sports Analytics, University of Calgary)"
url: "https://arxiv.org/abs/2612.33974"
published: "2026-12"
added: "2026-12-28"
category: statistical-modeling
tags: [metric-reliability, split-half, empirical-bayes, leakage, bootstrap, random-effects, cross-fitting, pre-registration, sports-analytics, metric-design]
novelty: 4
sourced_via: "full-text fetch"
---

# Model-estimation error and the reliability of model-derived player metrics: evidence from soccer and basketball

**Source:** [arXiv (stat.AP) — Guan, Zhou & Wang (York University, TY Sports Analytics, University of Calgary)](https://arxiv.org/abs/2612.33974) · Published 2026-12 · Added 2026-12-28
**Category:** Statistical Modeling · **Tags:** `metric-reliability`, `split-half`, `empirical-bayes`, `leakage`, `bootstrap`, `random-effects`, `cross-fitting`, `pre-registration`, `sports-analytics`, `metric-design`

## TL;DR

Many scorecards rank people or units with a metric that comes out of a fitted model. A common check is to split the season in half and see whether the two halves agree. This paper shows the check can mislead if the model was fitted once on the whole season. Metrics that add the unit's own fitted effect look too reliable. Metrics that subtract it look too unreliable, and the correlation can even turn negative. The fix is to refit the model separately in each half. In NBA data, one metric's reliability fell from 0.70 to 0.49 once this was done. In Chinese Super League soccer, another went from −0.75 to 0.69.

## 1. Business context

- **The decision.** Clubs scout, sign and select players on metrics produced by models: the value a player adds per possession, or shots made above what a model expected.
- **The usual check.** Compute the metric in each half of the season and correlate across players. A high correlation is read as "this measures something stable".
- **The gap.** If one model was fitted on the full season, both halves already share its estimation error. The check treats the model as known when it is not.
- **How common this is.** The authors say they cannot tell how often published metrics are evaluated this way. They show what happens when they are.

## 2. Technical details

**The rule: look at the sign of the player's own effect**

| Type of metric | Player's fitted effect | Reliability if fitted once | Error bars if the model is held fixed |
|---|---|---|---|
| Value-type (e.g. possession value with player parameters) | Added | Too high | Too narrow |
| "Above expected", where the expectation includes the player's own offset | Subtracted | Too low, possibly negative | Too wide |
| League-level model that cannot identify players | Absent | About right | Depends on the model |

The directions are exact in a Gaussian random-effects model. In general pipelines they are a guide, not a guarantee: they also depend on how a player's data move the model and on how fitting changes the spread across players.

**Why a correlation can go negative.** Suppose the expectation absorbs the player's season average. Then the first-half score is roughly half of (first half − second half), and the second-half score is its exact opposite. The two halves correlate at −1, whatever the players' true skill.

**Three ways to fit**

- *Fit once:* one model on the whole season, used to score both halves.
- *Refit per half:* a separate model in each half. This is the recommended estimator.
- *Cross-fit:* score each half with the model from the other half. This matches refitting for some metric types, but not for "above expected" metrics with a player component.

**A check that hides the problem.** Analysts can test error bars by asking whether the two halves differ by about as much as the error bars predict. On fit-once metrics with fixed-model error bars, two mistakes cancel in the Gaussian model and the test passes. For the basketball possession metric it gave 0.98 against an ideal of 1, while reliability was overstated by 0.21.

**Data.** Premier League 2015/16 (380 matches, 408 players) and NBA 2015–16 (631 games; 250 shooters, 305 players for possession value), both pre-registered. A second pre-registered study used 237 matches of the 2019 Chinese Super League.

## 3. Impact — potential & realized

**Realized: reliability with and without refitting**

| Metric | Fit once | Refit per half |
|---|---|---|
| Possession value (NBA) | 0.70 | 0.49 |
| Action value + player style (Premier League) | 0.48 | 0.20 |
| Action value + published style features (Chinese league) | 0.59 | 0.20 |
| Shots above expected, with shooter offsets (NBA) | 0.12 | 0.28 |
| Passes above expected, with passer offsets (Chinese league) | −0.75 | 0.69 |
| Shots above expected, league-level model (NBA) | 0.29 | 0.29 |

- **Placebo players.** With constructed players who had no true differences, fitting once still produced a reliability of 0.44 for possession value. Refitting gave 0.02.
- **Decisions flip.** In the Chinese league data, fitting once says the style features improve the action-value metric (0.34 to 0.59). Refitting says they hurt it (0.33 to 0.20). In the Premier League version, the style features added no predictive accuracy, so model validation would not have flagged the problem.
- **Top-20 lists.** Fitting once, 13 of the top 20 by possession value stay in the top 20 in the other half. Refitting, 5 do; chance alone gives 1.3.
- **It is the sharing, not the sample size.** With training size held equal, sharing the fit still moved reliability in the predicted direction in every random split, for all four metrics with a player component.

**Potential.** The authors recommend refitting in each half, reporting the fit-once number beside it as a discrepancy, and building error bars by resampling with refitting.

**Limits stated by the authors**

- There is no general correction for the error bars, only a consistency check.
- The reliability measured is for half a season, not a full one.
- Two of the ten predictions in the second study failed and one held only in part.
- The first run of the soccer action-value pipeline had two coding errors. The affected results come from a corrected rerun.
- The placebo and top-20 results are exploratory, not pre-registered.
- High reliability does not show that a metric measures ability.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a familiar statistical trap, turned into a one-question test you can run on any scorecard

**What is new.** Reusing data to fit and to evaluate is an old warning. The useful part is the sign rule: you can often tell *which way* you are wrong by reading the metric's formula. The authors then tested it on real data with predictions registered in advance, and reported the ones that failed.

**This is not about sports.** The same structure appears whenever a model scores the units it was trained on:

- stores or sellers ranked by a fitted store or seller effect
- support agents scored on handle time "versus expected", where the model includes an agent effect
- creators or campaigns scored against a baseline that has seen their own history

**The quiet danger is the second row.** An inflated metric at least invites suspicion later. A good "above expected" metric that scores near zero, or negative, simply gets dropped.

**Where I would be careful**

- *Refitting halves the data.* Your refit number describes a half-period metric, so it is not the reliability of the full-period version you publish.
- *Reliable can still mean useless.* The passer metric that recovers to 0.69 has only about a quarter of the spread of the simpler league version, and ranks players almost identically.
- *Affiliation.* Two of the authors list a sports-analytics company. The paper declares no competing interests.

**What to do on Monday.** Pick one model-based scorecard. Ask whether the unit's own fitted effect, or any feature that identifies the unit, is in the formula. If so, split the period, refit in each half and compare with the number you have been quoting. Then shuffle outcomes across units and run the same check: anything well above zero is manufactured reliability.

### Similar / related work

- [**Shrink Responsibly: Empirical Bayes in Economics**](2026-11-18-arxiv-shrink-responsibly-empirical-bayes-economics.md) (in this bank) — how to estimate and rank noisy unit effects such as schools or stores
- [**Estimating Product-Specific Information in Online Reviews: Inference and Application to Digital Games**](2026-12-09-arxiv-product-specific-information-online-reviews.md) (in this bank) — another case where a fitted model adds uncertainty to the scores built from it
- [**Meta-analytics: tools for understanding the statistical properties of sports metrics**](https://arxiv.org/abs/1609.09830) — the earlier framework whose game-resampling approach serves as the fixed-model baseline here

### Jargon buster

- **Split-half reliability** — The correlation between a metric computed on two halves of the data. Closer to 1 means more stable.
- **Leakage (here)** — The link between the two halves created by sharing one fitted model. It is not the usual "target leakage" of machine learning.
- **Player offset** — A term in the model that shifts the prediction up or down for one particular player.
- **Shrinkage / empirical Bayes** — Pulling noisy individual estimates toward the group average, more strongly when data are few.
- **Cross-fitting** — Training on one part of the data and scoring the other.
- **Placebo players** — Made-up players with no real differences, used to see what a method reports when there is nothing to find.
