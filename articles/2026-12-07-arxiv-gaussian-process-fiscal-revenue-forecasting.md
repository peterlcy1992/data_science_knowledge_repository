---
id: arxiv-gaussian-process-fiscal-revenue-forecasting
title: "Gaussian process forecasting of fiscal revenue: probabilistic forecasts from short annual series"
source: "George Mason University (arXiv stat.AP, Jia Cai)"
url: "https://arxiv.org/abs/2612.04903"
published: "2026-12"
added: "2026-12-07"
category: forecasting-timeseries
tags: [gaussian-process, theta-method, probabilistic-forecasting, conformal-prediction, small-samples, forecast-evaluation, crps, diebold-mariano, student-t, fiscal-revenue]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "backlog stub (catalog.json)"
---

# Gaussian process forecasting of fiscal revenue: probabilistic forecasts from short annual series

**Source:** [George Mason University (arXiv stat.AP, Jia Cai)](https://arxiv.org/abs/2612.04903) · Published 2026-12 · Added 2026-12-07
**Category:** Forecasting & Time Series · **Tags:** `gaussian-process`, `theta-method`, `probabilistic-forecasting`, `conformal-prediction`, `small-samples`, `forecast-evaluation`, `crps`, `diebold-mariano`, `student-t`, `fiscal-revenue`

## TL;DR

The author reports what they believe is the first out-of-sample evaluation of Gaussian process regression for fiscal revenue, using seven Shanghai revenue series (1994–2024) and 153 candidate indicators. A conventional GP learns its drift from high-growth training years and over-forecasts during a slowdown (MAPE 10.33%, worse than the random walk's 9.50%). Anchoring the GP on the theta forecast, so the GP models only deviations from it, brings MAPE to 8.96%. That ranks second of twelve forecasters and is statistically indistinguishable from theta itself (8.21%, p = 0.20). It also gives much better-calibrated intervals (native 90% coverage of 81% vs 66%). A conformal layer pooled across revenue series sets the interval widths.

## 1. Business context

- Revenue forecasts are the first number in every budget. Over-forecasting forces mid-year cuts or borrowing, and under-forecasting leaves programs unfunded. Because budgets are planned against a range of outcomes, the useful output is an interval whose coverage can be trusted.
- Subnational budget offices work from annual statistical yearbooks: a hundred or more candidate indicators but only about 30 annual observations, and series broken by tax reforms. Earlier comparisons find no method dominates, simple smoothing and naive methods are hard to beat on annual data, and machine learning rarely helps on short series.
- The data: Shanghai municipal revenues (total tax, general public budget, VAT + business tax, personal income tax, corporate income tax, domestic excise, customs), with mean growth falling from 13.7–25.8% a year over 1995–2012 to 1.2–9.2% over 2013–2024. Any method that extrapolates historical drift over-predicts the whole test period.

## 2. Technical details

- **Unanchored (conventional) GP.** Log-revenue growth g_t = β0 + β1 g_{t−1} + f(z_t) + ε_t, with f a GP using an isotropic Matérn-3/2 kernel on selected lagged covariates plus shock dummies (2008, 2016, 2020). Five hyperparameters fitted by marginal likelihood in GPyTorch (Adam, lr 0.05, 130 iterations). Its long-run growth is learned from the training window.
- **Anchored GP.** The prior mean of growth is the theta drift a_t = ½ × the least-squares trend slope (the smoothing parameter was estimated at 1.00 at every origin, so theta reduces to a random walk plus half the trend). The GP models only the centered, scaled deviation d̃_t = β d̃_{t−1} + f(z_t) + ε_t. The window-mean deviation is deliberately not carried into the forecast. With f ≡ 0 and β = 0 the forecast is exactly theta, so "the GP has to earn every departure".
- **Bayesian layer.** Priors σ_f ~ HalfNormal(0.5), ℓ ~ LogNormal(log √D, 0.75), σ_n ~ HalfNormal(1), β ~ N(0, 0.5²). Student-t noise with 4 degrees of freedom to down-weight reform years. NUTS in NumPyro (500 warm-up, 1,000 draws).
- **Covariate selection inside each window.** Rank the 153 indicators by absolute correlation, keep the top 20, then use a cross-validated elastic net to keep at most 5 for the kernel. The selected covariates change a lot between origins: 13–20 distinct ones per revenue over twelve origins, about half overlap between consecutive origins.
- **Conformal calibration.** With only 4–11 past scores per series, the per-series 90% conformal quantile is always the largest past normalized miss. The paper's fix pools absolute log errors across all seven revenues (7c scores), so the quantile is an interior order statistic. The same layer is applied to every forecaster, the random walk included.
- **Protocol.** Anchoring was conceived after seeing the unanchored GP's test results. All other choices (anchor, inputs, estimator, conformal recency weight) were fixed on a 2005–2012 development period under a written protocol, then evaluated once on 2013–2024 with expanding windows (16–28 training years). The evaluation uses 70 revenue-years, excluding the shock years 2016 and 2020, and 49 conformal evaluation points.
- **Benchmarks (11).** Unanchored GP, random walk, random walk with drift, theta, damped ETS, ARIMA(1,1,1), AR(1), GP with the AR term in the kernel, elastic net, random forest (500 trees), and an equal-weight GP–ARIMA combination. Scored by MAPE, CRPS and 90% interval score, with Diebold–Mariano tests (Harvey correction), a model confidence set and Hansen's superior-predictive-ability (SPA) test.
- **Simulation.** 100 replications per DGP: 31 years, 50 correlated covariates, growth falling from 16% to 4%. DGP1 has no covariate signal, DGP2 has two signal covariates (one linear, one tanh), DGP3 adds a 35-log-point level shift.

## 3. Impact — potential & realized

**Measured (test period 2013–2024, one-step).**
- *Point accuracy (MAPE):* theta 8.21%, anchored GP 8.96%, random walk 9.50%, GP–ARIMA 10.00%, random forest 10.30%, unanchored GP 10.33%, ARIMA 10.51%, elastic net 12.82%, RW with drift 13.19%. The anchored GP beats the random walk on 6 of 7 revenues (p = 0.45) and the unanchored GP by 1.37 points (p = 0.086). It is indistinguishable from theta (p = 0.20 pooled, 0.44 year-averaged); Hansen's SPA test finds no candidate beating theta (p = 0.84).
- *Distributions:* CRPS 6.58 vs theta 5.90, random walk 7.47, unanchored GP 7.57. Native 90% coverage 81% vs 66% (unanchored GP), 44% (elastic net), 97% (random walk).
- *Conformal intervals (pooled layer):* the anchored GP covers 43/49 (88%) at a width of 39.4 log points, nearly a quarter narrower than the unanchored GP's 51.6. Its interval score of 64.4 is level with theta's 63.3 and better than the unanchored GP's 77.6 (p = 0.003). The random walk had the lowest interval score (53.9) in all eight robustness variants.
- *Horizons 2–3:* anchored GP MAPE 12.70% / 13.78% vs theta 11.55% / 13.27%, unanchored GP 18.14% / 23.50%, ARIMA 18.95% / 25.99%, random walk 13.40% / 17.44%.
- *Where anchoring hurts:* on VAT + BT, the only revenue theta under-forecasts, the correction counts the slowdown twice (anchored 11.93% vs unanchored 8.70%). An exploratory rule chosen on the development period (keep the unanchored GP for VAT + BT) gives 8.50% overall, but the author flags that this was found after seeing the result and does not survive a Holm adjustment.
- *Covariate signal is weak here:* the corrections remove theta's average over-forecast (theta over-forecasts by 2.50 points; the GP shifts forecasts 3.41 points lower) but don't track theta's year-to-year errors (correlation −0.09). Anchor plus persistence alone, with no GP, scored 8.72% on the test period. Kernel choice barely matters, except that a linear kernel hurts (9.99%).
- *Simulation:* with no covariate signal the anchored GP stays within 0.31 MAPE points of theta (5.44% vs 5.13%), while the unanchored GP falls behind its own AR(1) mean. With signal it is the most accurate of the six forecasters (6.61% vs theta 8.51%) and beats theta in 87 of 100 replications.
- *Second protocol round:* richer anchors (learned trend shrinkage, optimized theta) and corrections (horseshoe, coregionalization) did worse on the test set (9.62%). A post-hoc pool of anchored GP and theta matched theta (8.26%) with the lowest interval score (62.7).

**Stated limits.** One municipality and ten evaluation years per revenue, so low power. The development period was high-growth, unlike the test period. Forecasts are pseudo-out-of-sample (final yearbook figures, not real-time vintages). There is no comparison with official budget-office forecasts, BVARs or factor models. Conformal guarantees are approximate under serial dependence.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Old idea, honest test: let a robust baseline carry the level and let the ML learn only the residual

Residual-on-baseline hybrids (ARIMA + NN, ES-RNN) are well known. What's useful here is the careful evaluation: a frozen protocol, every candidate reported, proper scores, small-sample tests, and a simulation that shows *when* the covariates can pay off. The headline is sobering: on real data the GP ties theta but does not beat it, and the covariate corrections mostly act as a bias fix. Two lessons carry well beyond fiscal data. First, on short series with drifting growth, never let a flexible model learn the level from the window; anchor it on theta or something similar so that it falls back gracefully. Second, with only a handful of calibration points per series, pooling conformal scores across related series gives much saner intervals than per-series conformal. Anyone forecasting annual KPIs, budgets or a small portfolio of business lines from a few dozen points can copy both directly.

### Similar / related work

- [**Conformal Prediction for Multi-Step Forecasting: Conditional Coverage and Sharp Score Calibration Rates**](2026-11-10-arxiv-track-conformal-prediction-multi-step-forecasting.md) (in this bank) — a theory-heavy conformal method for rolling-window forecasters on long series; this paper deals with the opposite regime of 4–11 calibration scores.
- [**Volatility-Corrected Prediction Intervals: Locally Adaptive Uncertainty Quantification for Probabilistic Time-Series Forecasting**](2026-10-23-arxiv-volatility-corrected-prediction-intervals-tsfm.md) (in this bank) — another post-hoc interval correction (GARCH-based scaling on foundation-model forecasts) that also addresses intervals failing to track error size.
- General hybrid "statistical baseline + learned residual" forecasting (Zhang's ARIMA–neural network hybrid; Smyl's exponential smoothing–RNN in M4), both cited by the paper as the lineage of the anchoring idea.

### Jargon buster

- **Gaussian process regression** — a Bayesian nonparametric model that puts a prior over functions via a kernel and returns a full predictive distribution; cheap to fit exactly with ~30 observations.
- **Theta method** — a simple forecasting benchmark; here it equals "last value plus half the historical trend slope", which makes it hard to beat on short annual series.
- **Anchoring (benchmark-anchored GP)** — use a robust forecast as the GP's prior mean so the GP models only deviations, falling back to the benchmark when covariates carry no signal.
- **CRPS** — continuous ranked probability score; a proper score for a whole predictive distribution that reduces to absolute error for a point forecast.
- **Interval score** — the width of the interval plus a penalty for outcomes outside it; it rewards intervals that are both narrow and calibrated.
- **Pooled conformal calibration** — sets interval widths from past absolute errors across many related series instead of one series, so the quantile is not just the worst past miss.
- **Diebold–Mariano test** — tests whether two forecasters' average losses differ; the Harvey correction adjusts it for small samples.
