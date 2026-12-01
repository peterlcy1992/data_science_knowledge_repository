---
id: arxiv-distributional-holt-winters
title: "Distributional Holt-Winters"
source: "Jiang, Chen, Matsubara, Tran (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.41639"
published: "2026-11"
added: "2026-12-01"
category: forecasting-timeseries
tags: [exponential-smoothing, holt-winters, distribution-valued-time-series, wasserstein, optimal-transport, seasonality, quantile-forecasting, demand-distribution]
novelty: 3
sourced_via: "full-text fetch"
---

# Distributional Holt-Winters

**Source:** [Jiang, Chen, Matsubara, Tran (arXiv stat.ME)](https://arxiv.org/abs/2611.41639) · Published 2026-11 · Added 2026-12-01
**Category:** Forecasting & Time Series · **Tags:** `exponential-smoothing`, `holt-winters`, `distribution-valued-time-series`, `wasserstein`, `optimal-transport`, `seasonality`, `quantile-forecasting`, `demand-distribution`

## TL;DR

Some series are observed as a whole distribution at each time (ridership across stations, usage across customers). **Distributional Holt–Winters (DHW)** forecasts them with level, trend and seasonality, where the level is a distribution and trend and seasonal effects are monotone transport maps that can shift, stretch or bend different quantiles. It reduces to classical additive Holt–Winters for point masses and to Wasserstein exponential smoothing without trend or season. On NYC subway ridership, Portuguese electricity use and Australian retail turnover, DHW cut mean one-step squared-Wasserstein loss by 64–95% against the best non-seasonal distributional benchmark and 64–85% against seasonal naive.

## 1. Business context

Analysts often care about the whole cross-sectional distribution, not just its mean: the spread of demand across stores, transaction values across customers, load across clients. Forecasting the full distribution gives location, dispersion and tail summaries at once. Existing Wasserstein-space models (WAR, ATM, DAM, DoDRM) are autoregressive and have no explicit seasonality. Wasserstein exponential smoothing (WES; Matsubara et al., 2026) gave a local-level model but no trend or season. Holt–Winters is the workhorse for business series because it is simple and interpretable.

## 2. Technical details

- **Forecast.** Level distribution → apply trend map → apply seasonal map. Maps are order-preserving (monotone), so forecasts stay valid distributions. A translation map shifts all quantiles; a nonlinear map can widen dispersion or act on one tail.
- **Update.** After observing a distribution, remove the seasonal transformation and update the level by Wasserstein (geodesic) interpolation. Trend and seasonal maps are updated by averaging previous states with transports implied by the observation. All share a transport-based innovation, keeping Holt–Winters' error-correction form (exact representation derived).
- **Validity.** Under invertibility, closure and moment conditions on the map class, updates stay valid with finite second moments, with no per-step projection.
- **Estimation.** Smoothing parameters (α, δ = αβ, γ) by minimising one-step squared Wasserstein prediction loss; quantile-grid implementation (K = 101 levels), package `dhwsmooth`.
- **Theory.** Under conditionally centred innovations: one-step conditional optimality and an excess-risk decomposition; finite-horizon identification of the smoothing parameters conditional on a common pre-update state. The authors separate these from general multi-step plug-in forecasting. Multi-step forecasts compose the trend map and reuse the latest seasonal maps.

## 3. Impact — potential & realized

**Measured (one-step test-period mean squared Wasserstein loss, Table 4).**
- **NYC subway** (424 stations, hourly, weekly season m = 168; test 2019): DHW 6,491 vs best distributional benchmark DoDRM 120,425 (−94.61%), seasonal naive 42,480 (−84.72%), seasonal mean 25,566 (−74.61%). DHW beats seasonal naive in 145 of 168 hour-of-week groups but only in 4,371 of 8,758 individual hours; median hourly loss 1,507.75 vs 1,705.80. Fitted trend smoothing ≈ 0.
- **Portuguese electricity** (318 clients, hourly; test 2014): DHW 7,937 vs ATM(1) 22,086 (−64.06%), seasonal naive −68.07%; better in 150 of 168 hour-of-week groups.
- **Australian retail** (133 state–industry series, monthly log turnover; test 2006–2018): DHW 0.00154 vs ATM(1) 0.01634 (−90.59%), seasonal naive −64.52%; better in every calendar month and test year. The panel was selected with a complete-data rule that uses test-period information (stated).
- Simulations isolate the gains from trend and from adaptive (updated) seasonal maps when seasonality evolves.

**Potential.** Interpretable component maps show how trend and seasonality move different parts of a distribution (e.g. upper quantiles of load).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A natural, well-executed generalisation; the big wins mostly reflect adding seasonality

Putting Holt–Winters into Wasserstein space with monotone maps is elegant and practical: it is the first method here a business forecaster would recognise, and it inherits Holt–Winters' interpretability. But the headline 64–95% gains are against benchmarks *without* seasonality on strongly seasonal data, so much of the gap is "model the season". The fairer comparison, against seasonal naive, is still solid (64–85%), though the NYC hour-by-hour split (DHW wins about half the hours) shows the average is driven by large-error hours. Univariate distributions only, and no probabilistic uncertainty around the forecast distribution itself.

### Similar / related work

- [**Running Demand Forecasting Machine Learning Models at Scale**](2026-09-19-picnic-scalable-demand-forecasting.md) (in this bank). Production demand forecasting; DHW offers a way to forecast the cross-store distribution directly.
- **Wasserstein exponential smoothing** (Matsubara et al., 2026). The local-level special case DHW extends.
- **Autoregressive optimal transport models** (Zhu & Müller, 2023). The ATM benchmark, strongest on electricity and retail.

### Jargon buster

- **Holt–Winters** — exponential smoothing with separate level, trend and seasonal components updated from forecast errors.
- **Wasserstein distance** — distance between distributions measured as the cost of moving mass; for 1-D it compares quantile functions.
- **Transport map** — a monotone function moving one distribution onto another, quantile by quantile.
- **Seasonal naive** — forecast equals the value one season ago.
