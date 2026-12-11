---
id: arxiv-bayesian-football-forecasts-recent-form-elo
title: "Does recent match performance improve Bayesian football forecasts beyond Elo ratings? Evidence from five European leagues"
source: "arXiv (stat.AP) — Tahir, Macrì-Demartino, Egidi & Torelli (University of Trieste)"
url: "https://arxiv.org/abs/2612.16804"
published: "2026-12"
added: "2026-12-11"
category: forecasting-timeseries
tags: [sports-forecasting, bayesian-hierarchical-models, poisson-goal-models, elo-ratings, ewma, brier-score, out-of-sample-evaluation, feature-value, dixon-coles]
novelty: 3
sourced_via: "full-text fetch"
---

# Does recent match performance improve Bayesian football forecasts beyond Elo ratings? Evidence from five European leagues

**Source:** [arXiv (stat.AP) — Tahir, Macrì-Demartino, Egidi & Torelli](https://arxiv.org/abs/2612.16804) · Published 2026-12 · Added 2026-12-11
**Category:** Forecasting & Time Series · **Tags:** `sports-forecasting`, `bayesian-hierarchical-models`, `poisson-goal-models`, `elo-ratings`, `ewma`, `brier-score`, `out-of-sample-evaluation`, `feature-value`, `dixon-coles`

## TL;DR

A University of Trieste team (paper marked for the *International Journal of Forecasting*) tests a common assumption: that "recent form" features improve football forecasts even when a model already has team ratings. Using 12,533 matches from the top five European leagues (2018/19–2024/25) and strictly pre-origin information, they compare Bayesian Poisson goal models with no covariates, Elo only, recent-performance only, and both. Elo generally helps; the extra gain from recent performance on top of Elo is "limited in most leagues" — at most 0.005 in pooled Brier score over the second half of a season. The value of form features "should be assessed relative to rating-based forecasts rather than assumed".

## 1. Business context

- **Why it matters beyond sport.** This is a clean case study of a general forecasting question: does a hand-built "recent activity" feature add anything once a model already has a summary state (here, an Elo rating) that is itself updated from recent outcomes? Ratings are "themselves updated from past results", so recent form may be largely redundant.
- **Prior practice.** Goal-based models (double Poisson, Dixon–Coles, bivariate Poisson) with hierarchical attack and defence effects are standard; recency is usually handled by down-weighting old matches during estimation or via sequential ratings.

## 2. Technical details

**Recent-performance indicators.** Six per-match indicators, each oriented so larger is better: goal difference, total-shots difference, shots-on-target difference, corner difference, half-time goal difference, and a discipline index (yellow + 3 × red cards, sign reversed).

**Construction.** Each indicator is smoothed into a lagged **exponentially weighted moving average** F_t = ρ·z_t + (1 − ρ)·F_{t−1}, using only matches completed before the one being forecast. The decay ρ is chosen per indicator and forecast origin from a grid {0.05, …, 0.95} using training data only. The form covariates are then adjusted for the pre-match Elo difference and standardised with training-sample moments.

**Models.** Four specifications under the double-Poisson (DP) model, with home/away log-intensities β0 + home advantage + attack + defence ± x'γ:
- **Vanilla** — hierarchical attack/defence effects, no covariates.
- **Elo-only** — adds the pre-match Elo-rating difference.
- **Performance-only** — the six lagged home-minus-away differentials.
- **FECM** (full Elo-based covariate model) — Elo difference plus the six rating-adjusted form covariates.
Sensitivity checks refit under Dixon–Coles, bivariate Poisson and diagonally inflated bivariate Poisson.

**Evaluation design.** Four target seasons (2021/22–2024/25), expanding training windows, three horizons: the second half of the season, the final three rounds, and the final round. Outcome probabilities come from the posterior predictive distribution. Primary metric: Brier score (and Brier Skill Score vs vanilla); ranked probability score secondary; plus leave-future-out criteria, posterior predictive checks, league-table simulations and a bookmaker closing-odds comparison.

## 3. Impact — potential & realized

**Realized (out-of-sample, pooled over four seasons).**
- FECM beats vanilla in 14 of 15 league-window comparisons, with Brier Skill Scores from 0.1 (La Liga) to 3.3 (EPL) in the second-half window and 1.4 (Serie A) to 4.2 (EPL) in the final-three-rounds window. But in the second-half window most of the gain is already captured by Elo alone.
- **The key comparison, FECM vs Elo-only:** over the second half, form covariates lower the pooled Brier score in the EPL, Bundesliga and Ligue 1 "by at most 0.005" and leave it unchanged in La Liga and Serie A. Over the final three rounds the Brier score falls in four leagues (by up to 0.009 in Ligue 1). In the final round it falls by 0.018 in the EPL but rises in La Liga and Serie A; with only 36–40 matches per league, the authors read these descriptively.
- In the 2024/25 second-half ablation, the best specification differs by league: FECM in the EPL, Elo-only in Ligue 1, performance-only in La Liga, vanilla in Serie A. Combining both sources "does not necessarily improve forecasts relative to using either source alone".
- Rankings are identical under DP and Dixon–Coles in all 15 comparisons. Bookmaker closing odds had a lower Brier score in every league-season over the second-half window (with the caveat that they use later information).
- Pooled Table 1 also shows performance-only often matching FECM (e.g. EPL second half 0.561 vs 0.560).

**Potential.** A template for honest feature-value testing in any forecasting system: fixed forecast origins, pre-origin-only features, multiple horizons, and comparison against the strongest simple baseline rather than against no features at all. Limitations stated: five top leagues only, promoted teams with thin history, and no player availability or fixture congestion.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A well-designed null-ish result about feature value, more useful as method than as football news

The modelling is standard Bayesian sports statistics; the value is the evaluation discipline. The paper makes the right comparison (form vs Elo, not form vs nothing) and reports a mostly negative answer honestly, including league-to-league reversals that a single pooled metric would hide. For applied forecasters, the lesson transfers directly: a "recent behaviour" feature added to a model that already has a recursively updated state (a rating, a Kalman state, a recency-weighted embedding) often buys little, and the answer can flip by segment and horizon.

One thing worth noticing in the tables: performance-only is frequently as good as FECM, so form and Elo are close substitutes rather than one being useless. And the sub-0.01 Brier differences come without uncertainty intervals in the main tables, so "limited gain" is the right reading.

### Similar / related work

- [**Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis**](2026-12-09-arxiv-model-edge-or-miscalibration-polymarket-tennis.md) (in this bank) — sports forecasts judged against market prices.
- [**Average first, then normalise: Pitfalls of relative scores in forecast evaluation**](2026-12-07-arxiv-average-first-then-normalise-relative-scores-forecast-evaluation.md) (in this bank) — how to aggregate skill scores like the BSS used here.
- Dixon & Coles (1997), *Modelling association football scores and inefficiencies in the football betting market* — the low-score-corrected Poisson model used as a sensitivity check.

### Jargon buster

- **Elo rating** — A team strength number updated after every match by how surprising the result was; it already encodes recent results.
- **Double Poisson / Dixon–Coles** — Model home and away goals as Poisson counts driven by attack and defence strengths; Dixon–Coles adds a correction for low-scoring draws.
- **EWMA** — Exponentially weighted moving average; a running average in which each new observation gets weight ρ and older ones decay geometrically.
- **Brier score / Brier Skill Score** — Squared error of the predicted win/draw/loss probabilities (lower is better); the skill score is the percentage improvement over a reference model.
