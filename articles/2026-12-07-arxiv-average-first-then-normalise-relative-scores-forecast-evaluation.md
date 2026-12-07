---
id: arxiv-average-first-then-normalise-relative-scores-forecast-evaluation
title: "Average first, then normalise: Pitfalls of relative scores in forecast evaluation"
source: "Wuppertal / KIT / Marburg / HITS (arXiv stat.ME, Pohle, Resin, Lerch, Bracher)"
url: "https://arxiv.org/abs/2612.07524"
published: "2026-12"
added: "2026-12-07"
category: forecasting-timeseries
tags: [forecast-evaluation, relative-scores, skill-scores, proper-scoring-rules, crps, relative-absolute-error, hedging, garch, leaderboards]
novelty: 4
sourced_via: "full-text fetch"
---

# Average first, then normalise: Pitfalls of relative scores in forecast evaluation

**Source:** [Wuppertal / KIT / Marburg / HITS (arXiv stat.ME, Pohle, Resin, Lerch, Bracher)](https://arxiv.org/abs/2612.07524) · Published 2026-12 · Added 2026-12-07
**Category:** Forecasting & Time Series · **Tags:** `forecast-evaluation`, `relative-scores`, `skill-scores`, `proper-scoring-rules`, `crps`, `relative-absolute-error`, `hedging`, `garch`, `leaderboards`

## TL;DR

A common habit is to divide each forecast's score by a baseline's score on the same case (e.g. relative absolute error) and then average those ratios. The authors show this has two problems. Arithmetic means of these ratios favour the baseline, sometimes drastically, and both arithmetic and geometric means reward forecasters for hedging instead of reporting what they believe. The fix they recommend is the *collective* relative score: average the scores first, then take the ratio (ΣS(x)/ΣS(b)). On DAX returns, a hedged naive model "beats" GARCH(1,1) on mean and geometric-mean relative CRPS. It does not beat it on the collective score.

## 1. Business context

- Average scores (MAE, CRPS, WIS) are hard to read on their own, so practitioners often normalise against a baseline. The best-known case is the **relative absolute error** RelAE = |x−y| / |b−y|. Its mean is "particularly popular in business forecasting", and SAS and sktime ship ready-made functions for it.
- Relative scores also drive public leaderboards. One of two weekly boards in the **ECMWF AI Weather Quest** appears to rank on individual RPS skill scores. The ECDC's **RespiCast** dashboards show −log[WIS(F,y)/WIS(B,y)] (as of October 2026).
- Two uses are examined: (1) plotting individual relative scores over time, which the authors call highly noisy; (2) averaging them, arithmetically or geometrically, into one unitless number that can be pooled across series. The second use is the main target, and the authors call it "seriously flawed".
- Several fields already use the ratio-of-averages form and are endorsed by the paper: collective RPS/WIS skill in meteorology and infectious-disease forecasting, out-of-sample R² in finance, and Nash–Sutcliffe efficiency in hydrology (both are 1 − cRelSE).

## 2. Technical details

- **Three aggregates compared** (plus the median, covered in Appendix C):
  - *mRelS*, the arithmetic mean of S(xᵢ,yᵢ)/S(bᵢ,yᵢ);
  - *gRelS*, the geometric mean, equivalent to comparing mean log-scores;
  - *cRelS*, the collective score ΣS(xᵢ,yᵢ)/ΣS(bᵢ,yᵢ), following Murphy (1973).
- **Statistical view: what does each estimate?**
  - *Proposition 1:* for point forecasts with AE, SE or quantile scores, if the baseline's score can get arbitrarily close to zero (continuous Y with positive density at b, or a discrete Y that can equal b), then E[RelS] = ∞ unless x = b. Running example: Y = Z + ε, forecast X = Z, baseline B = 0. RelAE then follows a folded Cauchy distribution, so its mean diverges even though X is clearly better.
  - *Proposition 2:* when the mean is finite, mRelS is consistent and unbiased, but for the wrong target. By Jensen's inequality μ^{X,B} ≥ 1/μ^{B,X}, so whichever model is the baseline gets an advantage that does not shrink with n. In Example 4, two forecasts of equal skill each score E[RelCRPS] ≈ 1.408 against the other, so both look worse than the baseline.
  - *Proposition 3:* gRelS converges to γ = exp E[log S(X)] / exp E[log S(B)], which is symmetric (γ^{X,B} = 1/γ^{B,X}). In finite samples it is biased toward the baseline, with the bias shrinking monotonically in n. It is zero or undefined whenever individual scores of zero occur.
  - *Proposition 4:* cRelS converges to κ = E[S(X)]/E[S(B)], also symmetric. Its finite-sample bias can go either way. P(cRelS finite) → 1 even in discrete settings.
  - *Example 5:* with bimodal noise ε ~ ½N(−2,1)+½N(2,1), γ ≈ 1.072, so the geometric mean prefers the constant baseline, while κ ≈ 0.960 prefers the informed forecast. The log rewards the baseline's occasional near-zero errors.
- **Decision-theoretic view: what does each reward?**
  - *Corollary 1* (generalising Gneiting 2011 and Gneiting & Ranjan 2011): under mRelS the optimal report is the functional of a reweighted belief g(y)/S(b,y). Forecasters should shift probability mass toward where the baseline does well. For point forecasts, the optimum is to echo the baseline.
  - *Binary Brier (Murphy 1973):* hedging under mRelBS pulls probabilities toward the baseline's mode whenever p_B ≠ 0.5. Under gRelBS the optimum is always 0 or 1, with the threshold tending to ½. Forecasters are then pushed to report the mode and drop all uncertainty.
  - *CRPS example:* with n = 10,000 simulated pairs, an honest forecaster's mRelCRPS is 0.8605 and a hedged forecaster's is 0.7888. Meanwhile hedging worsens cRelCRPS from 0.7091 to 0.7663 and mean CRPS from 0.5631 to 0.6086.
  - *Proposition 5:* cRelS is **asymptotically consistent**: honest reporting solves the large-sample problem. Some hedging incentive remains at small n, and it can be substantial when events are rare (e.g. p_B = 0.1). It "wears off quickly" when p_B is nearer 0.5.

## 3. Impact — potential & realized

**Measured (DAX case study, 5,075 trading days, 1999–2018, R package `smoots`).**
- *Mean forecasts:* "always 0" (MSE 2.182) vs the absurd "always 1" (MSE 3.152). With "always 1" as baseline, "always 0" gets mRelSE ≈ 2,121, which looks abysmal. With the roles swapped, "always 1" gets mRelSE ≈ 5,711. The geometric and collective means rank correctly with either baseline: gRelSE 0.434 and cRelSE 0.692 for "always 0".
- *Probabilistic forecasts:* GARCH(1,1) with normal innovations on a 1,000-day rolling window (`rugarch`), vs a historical zero-mean normal fitted on the same window. Mean CRPS is 0.750 vs 0.784, a 4.4% gain (cRelCRPS 0.956). Hedging GARCH lowers its mRelCRPS from 0.936 to 0.877 and its gRelCRPS from 0.912 to 0.805, but raises its mean CRPS to 0.774 and 0.809.
- *Reverse roles:* a hedged naive historical model beats the GARCH baseline on relative scores: mRelCRPS 0.950 and gRelCRPS 0.915, both below 1. Its cRelCRPS stays above 1 (1.036 and 1.084). Hedging under mRelCRPS here even lowers the naive model's mean CRPS slightly (0.784 to 0.777), because it pulls the forecasts toward the better GARCH baseline.
- *Over time:* 100-day rolling CRPS differences show GARCH's advantage is largest in high-volatility periods such as 2008. Rolling relative CRPS shows GARCH failing to beat the benchmark for long stretches, "most notably during times of distress".

**Recommendations and stated limits.**
- Avoid arithmetic and geometric means of per-case relative scores; use collective relative scores when the evaluation sample is large enough. Median aggregation "suffers from a variety of issues" (Appendix C), and winsorising "cannot overcome the core issues".
- Pooling collective scores across many series still needs care: an arithmetic mean over series brings back the baseline advantage at the series level (Davydenko & Fildes suggest a geometric mean across series). The authors leave this to future work.
- Collective scores do not reweight cases within a series. For heavy-tailed, scale-dependent targets the authors point to scaled CRPS, log-transformed targets, or QLIKE.
- The results assume iid cases (Section 3) and independent outcomes (Section 4). Extending asymptotic consistency to sequential time-series forecasting is a conjecture.
- Replication code: github.com/resinj/replication_relative_scores.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Formalises a known bad habit and gives a clear, adoptable fix

Pieces of this were known: Hyndman & Koehler warned about infinite variances of RelAE, Murphy (1973) showed Brier skill hedging, and Davydenko & Fildes noted the baseline-flip problem. The contribution is unifying them. The paper adds general propositions for any non-negative score, a decision-theoretic case against *geometric* means (which many treated as the safe option), and a vivid real-data demonstration. The practical message is short enough to put in a style guide: compute ΣS(model)/ΣS(baseline) per series, never mean(S(model)/S(baseline)). Anyone running an internal forecasting leaderboard or reporting "x% better than seasonal naive" should check which form their tooling (sktime, SAS, custom dashboards) computes. Expect challenge organisers (RespiCast, AI Weather Quest) to be asked to change their scoring. The open question for multi-series retail or demand benchmarks is how to aggregate across series, and the paper deliberately leaves it unresolved.

### Similar / related work

- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series Models**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — also critiques how forecasting leaderboards aggregate per-dataset scores, focusing on how small a rank difference a board can detect rather than on the choice of metric.
- [**Time-Varying Recalibration of Forecast Distributions**](2026-11-18-arxiv-time-varying-recalibration-forecast-distributions.md) (in this bank) — evaluates density forecasts with proper scores and PIT uniformity, the toolkit whose incentive properties this paper defends.
- **Hyndman & Koehler (2006), "Another look at measures of forecast accuracy"** — the classic warning on relative and percentage errors that this paper generalises (journal article; no arXiv id).

### Jargon buster

- **Relative score / relative absolute error** — a forecast's error divided by a baseline's error on the same case; below 1 means better than the baseline on that case.
- **Collective relative score** — total (or average) model score divided by total baseline score over the whole sample: average first, then normalise.
- **Skill score** — 1 minus a relative score, so higher is better; 1 − cRelSE is out-of-sample R² or Nash–Sutcliffe efficiency.
- **Proper scoring rule / consistent scoring function** — a scoring rule under which a forecaster's expected score is best when they report their true belief (or the requested statistic of it, such as the median).
- **Hedging** — deliberately reporting something other than your belief to game the scoring rule.
- **CRPS** — continuous ranked probability score; a proper score for full predictive distributions that reduces to absolute error for a point forecast.
- **Jensen's inequality** — for a convex function the mean of the transform exceeds the transform of the mean; here it is why averaging ratios builds in a baseline advantage.
