---
id: arxiv-model-edge-or-miscalibration-polymarket-tennis
title: "Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis"
source: "arXiv (econ.GN)"
url: "https://arxiv.org/abs/2612.08019"
published: "2026-10"
added: "2026-12-09"
category: forecasting-timeseries
tags: [prediction-markets, probability-calibration, forecast-evaluation, omitted-variable-bias, prospective-evaluation, feature-leakage, platt-scaling, auc, sports-forecasting, polymarket]
novelty: 4
sourced_via: "full-text fetch"
discovered_via: "arXiv stat.AP listing (backlog stub)"
---

# Model Edge or Model Miscalibration? A Prospective Test on Polymarket Tennis

**Source:** [arXiv (econ.GN)](https://arxiv.org/abs/2612.08019) · Published 2026-10 · Added 2026-12-09
**Category:** Forecasting & Time Series · **Tags:** `prediction-markets`, `probability-calibration`, `forecast-evaluation`, `omitted-variable-bias`, `prospective-evaluation`, `feature-leakage`, `platt-scaling`, `auc`, `sports-forecasting`, `polymarket`

## TL;DR

Claims that an ML model "beats the market" usually rest on the model's *edge*, its signed disagreement with the price. That edge mixes information the price lacks with the model's own miscalibration. Yushkov (New Economic School / HSE) separates the two on Polymarket tennis, using live XGBoost ensembles whose forecasts were shadow-logged before each match resolved (April–June 2026, 5,498 resolved observations). The market is calibrated, and the live models are not. A clean rebuild restores calibration but still ranks matches worse than the market. A naive "edge" regression gives a negative coefficient that is omitted-variable bias. No taker strategy earns a gross return significantly above zero.

## 1. Business context

- **The practitioner problem.** Any team that benchmarks a model against an incumbent forecast (a market price, a vendor score, an existing model) has to answer two questions: does the model add information the benchmark lacks, and is its disagreement real or just its own miscalibration? The paper argues that the beat-the-bookmaker literature rarely asks either.
- **Why the setting matters.** On priors Polymarket tennis should be an easy target: a young, retail-facing, crypto-settled venue, in a sport with a mature public statistical record. It is also structurally different from a bookmaker. It is an order-driven central limit order book (CLOB) that charges a taker fee proportional to p(1−p) (0.03 during the sample, raised to 0.05 in July 2026), so the "taker advantage" that bad-model profit arguments rely on (Hubáček & Šír, 2023) becomes a taker cost.
- **Prior state.** Kovalchik (2016) already found a bookmaker consensus beating eleven tennis models, and Reichenbach & Walther (2025) report Polymarket slightly outperforming bookmaker odds. What had not been done is a test against a purpose-built ML model on a prediction market, on one matched sample, under a protocol that rules out hindsight.

## 2. Technical details

- **Data.** An order-book history of 1.7M snapshot rows over 6,458 markets (27 Apr–13 Jun 2026), 5,874 resolved catalog records, and a calibration sample of N=5,498 tracked-side observations (5,485 after removing walkovers and retirements). Shadow logs cover 2,039 (V2) and 2,042 (V3) markets. The matched model-vs-market samples are n=1,921 and n=1,925. About 3,577 resolved markets have no model prediction, so all model-side results are conditional on a self-selected "modelable" subset.
- **Models.** V1–V3 are live XGBoost ensembles using pre-match features (ratings, form, surface, rest, match context). Each writes one probability at its first scan, a median of 20.2 h before start (IQR 15.6–34.6 h). V4 is an offline control: a CatBoost learner trained on causally replayed match state, with strict temporal splits (train ≤2023-12, validation 2024, lockbox-A ≤2026-04-22, PM-era lockbox-B ≥2026-04-27) and an independently assembled ledger. Its 979 held-out predictions are joined to 486 Polymarket matches (345 under an exact-date, full-name rule).
- **Calibration metrics.** ECE10 is always reported as a ratio to a parametric null floor simulated at the sample's own n, because ECE is biased upward and grows as n falls. The Spiegelhalter Z test is also reported, where Z>0 means overconfidence.
- **Four regression specifications** at horizons T-24h…T-30m, with the dependent variable a price, p_pre (the last mid at least 15 min before start): (A) market only; (B) horse race, p_pre on the current mid p(h) and model p̂; (C) p_pre on edge e=p̂−p(h) alone; (D) mid + edge. D is algebraically identical to B (β_edge^D = β_model^B). For C, omitted-variable algebra gives β_edge^C = β_model^B + β_mid^D·δ with δ=Cov(p(h),e)/Var(e). δ is negative whenever Cov(p(h),p̂) < Var(p(h)), which holds at every horizon here. Fit is reported as partial r² = ΔR²/(1−R²_A), because R²_A climbs from 0.77 to 0.99. Positive coefficients are refit with tournament-, player- (dyadic) and two-way-clustered standard errors.
- **Tradability grid.** Five horizons (T-30h…T-2h) × edge terciles × 2 versions = 30 cells. Trades execute at the ask and are held to resolution. Returns are aggregate, with 1,000-replicate bootstrap intervals, gross first and fee-net at both tariffs.
- **Leakage audit.** The collector's catalog rewrites a market's rating column on every scan, so reading it afterwards gives the post-match rating (it equals the final scan in 94.9% of markets). An as-of audit regresses a player's rating change between consecutive appearances on the earlier and later results: the contaminated column loads about +25 rating points on the later match (p<10⁻¹⁶).

## 3. Impact — potential & realized

**Realized (reported by the source).**
- **Market calibrated:** ECE10 0.0088 (N=5,498), Spiegelhalter Z=−0.27 (p=0.79), 0.63 of the null floor. A day out it is not clean (Z=+3.00, p=0.0027), but this rests on one 0.10–0.20 bin, and the author declines to report a market-wide day-out deviation. Only Challenger survives Bonferroni (Z=+2.97). The market's log-loss is 0.574 against 0.693 for a constant 0.5 forecast.
- **Live models miscalibrated:** first-scan ECE10 is 0.1315 (V2) and 0.1219 (V3), 5.1–5.6× their null floors, with Z=16.7 and 15.2. The miscalibration is extremization concentrated in the tails. An in-sample (oracle) Platt fit gives slope ~0.39 and brings ECE to market scale (0.0258/0.0182), but AUC is unchanged: 0.638/0.627 against the market's 0.738/0.739. The models even rank worse than an honest first-scan Elo baseline (AUC 0.675; paired gap +0.048, CI [+0.023, +0.073]).
- **Clean rebuild:** V4 reaches ECE10 0.0277 on lockbox-B (0.84 of floor). This locates the defect "in the pipeline, not the model class". With no ablation, the paper says it cannot attribute it to leakage versus dead features versus training regime. On the 486 shared matches both series are calibrated, yet V4's AUC is 0.670 against the market's 0.735 (paired −0.065, CI [−0.104, −0.027]), and its Brier score is 0.229 against 0.209.
- **Horse race:** the mid's slope on p_pre is ~1 at every horizon. The model adds 6.4% (V2) and 9.9% (V3) partial r² at T-24h, and under 1% from T-6h. Most of the day-out fit comes from "wrapper" markets whose book has not formed. Where the book is tight, it falls to 0.13% (V2, n.s.) and 1.7% (V3), and a plain Elo probability explains 36.3% in the wrapper stratum.
- **Sign flip:** the mid-controlled edge coefficient is positive and decays (V3 +0.160 → +0.005). The naive spec C is negative and strengthens (V3 −0.077 → −0.341). The decomposition is exact: 0.124 + 1.009·(−0.144) = −0.021.
- **No tradable edge:** no taker cell has a lower bound above zero. The best is +6.0% [−1.1, +13.1] and the worst is −10.0% [−19.7, −0.5], both gross. Half-widths of about 7–13 pp mean the claim is non-detection, not absence. A naive Elo read from the leaky catalog would have reached AUC 0.784 and "beaten" the market, and an earlier +71.5% long-shot rule was withdrawn.

**Potential.** Two cheap reporting checks for any "model vs incumbent forecast" claim: estimate the model coefficient with the current price in the regression, and run an as-of audit on features drawn from running tables. More broadly, report calibration against a size-matched null floor, and separate scale from ranking before concluding that recalibration will close a gap.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A careful negative result whose two diagnostics travel well beyond betting

The headline ("the market beats the model") is not new, and the author says so. What earns the 4 is the decomposition. Showing that the naive edge regression is β_model + β_mid·δ, with δ<0 under a checkable condition, turns a recurring false finding into a one-line check. Pairing it with an oracle-Platt "scale vs ranking" split makes clear that recalibration cannot fix a discrimination deficit. The paper is also unusually honest about its own process: withdrawn claims, a reconstructed matched sample and a leakage near-miss are all disclosed.

For DS teams, the transfer is direct. Replace "market price" with "existing model score" or "vendor forecast", and the same traps show up whenever someone regresses outcomes on "uplift over baseline" without the baseline in the regression. Limits: one venue, one sport, one season, paper trading, an underpowered return grid, and a V4 control trained on data 2.5 years stale whose duplicate rows disagree by a median of 0.18.

### Similar / related work

- [**The Hidden Look-Ahead: Point-in-Time Leakage in Electricity Market Data**](2026-10-29-arxiv-point-in-time-leakage-electricity-forecast-archives.md) (in this bank) — the same overwritten-table failure that this paper's as-of audit catches, documented for forecast archives.
- [**Simple, general strategies for correcting the upward bias of calibration summaries of prediction models**](2026-11-26-arxiv-correcting-upward-bias-calibration-summaries.md) (in this bank) — formalises the upward ECE bias that motivates this paper's null-floor ratios.
- [**Machine learning for sports betting: Should model selection be based on accuracy or calibration?**](https://arxiv.org/abs/2303.06021) (Walsh & Joshi, 2024) — argues for selecting betting models on calibration. This paper accepts that calibration is necessary but shows it is not sufficient: discrimination is what binds.

### Jargon buster

- **Expected calibration error (ECE10)** — The count-weighted average gap between predicted probability and observed frequency across ten probability bins. It is inflated in small samples, hence the comparison to a simulated "perfectly calibrated" floor.
- **Spiegelhalter Z** — A standardized test of whether a set of probability forecasts is calibrated. Positive values signal overconfidence.
- **Platt scaling** — A one-parameter logistic rescaling of a model's probabilities. It fixes scale but, being monotone, cannot change ranking (AUC).
- **Omitted-variable bias (here)** — The edge already contains −price, so regressing a future price on edge alone mechanically drags the coefficient negative.
- **Wrapper quote** — A two-sided quote so wide (median spread 0.55) that its mid sits near 0.5 and carries no information (AUC 0.506). Pricing has not really begun.
