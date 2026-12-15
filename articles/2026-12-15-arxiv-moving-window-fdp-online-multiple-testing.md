---
id: arxiv-moving-window-fdp-online-multiple-testing
title: "Moving-Window FDP-Guided Adaptive Online Multiple Testing"
source: "arXiv (stat.ME) — Lu, Huo, Ren, Wang & Zou (Nankai / USTC / SJTU)"
url: "https://arxiv.org/abs/2612.16292"
published: "2026-12"
added: "2026-12-15"
category: statistical-modeling
tags: [online-multiple-testing, false-discovery-rate, moving-window-fdp, alpha-death, conformal-p-values, feedback, alerting, distribution-shift]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv new-submissions listing (catalog backlog stub)"
---

# Moving-Window FDP-Guided Adaptive Online Multiple Testing

**Source:** [arXiv (stat.ME) — Lu et al.](https://arxiv.org/abs/2612.16292) · Published 2026-12 · Added 2026-12-15
**Category:** Statistical Modeling · **Tags:** `online-multiple-testing`, `false-discovery-rate`, `moving-window-fdp`, `alpha-death`, `conformal-p-values`, `feedback`, `alerting`, `distribution-shift`

## TL;DR

This is online multiple testing *with feedback*: the true state is revealed after each decision. The paper targets the false discovery proportion over the last w tests (FDP_w) instead of the cumulative FDP, which old true discoveries can dilute.
- **MART** nudges the rejection threshold by γ(α − FDP_w(t)) after each test.
- **SMART** separates error accumulation from threshold adjustment, so it recovers faster when thresholds collapse ("alpha-death").

Both give deterministic long-run control of time-averaged FDP_w under arbitrary streams, plus finite-time threshold recovery.

## 1. Business context

- **Where it applies.** Real-time screening such as alerting, candidate selection or LLM-output filtering needs to keep the share of false alarms among *recent* flags low.
- **Why cumulative FDP misleads.** After 900 true discoveries, the next 100 could all be false and cumulative FDP would still be only 0.1, while recent FDP would be 1.
- **The freezing problem.** Classical online FDR procedures (LORD, SAFFRON) can hit alpha-death after quiet periods and stop flagging altogether.

## 2. Technical details

- **Criterion.** FDP_w(t) is the false rejections among rejections in the last w steps. Example windows: w = 30 for roughly a month of daily tests, w = 365 for a year.
- **MART update.**
  - β_{t+1} = min{1, β_t + γ(α − FDP_w(t))}, rejecting when s_t ≤ β_t. Negative thresholds are allowed, so earlier downward corrections are kept.
  - Because FDP_w returns to 0 after w steps without rejections, the threshold keeps rising and testing resumes.
- **SMART.** A state-augmented version with adaptive parameter selection that recovers more aggressively.
- **Guarantees.**
  - Deterministic: long-run time-averaged FDP_w ≤ α, and finite-time recovery, under arbitrary data streams.
  - With added stochastic and stability conditions, asymptotic *pointwise* control of the expected FDP_w.
- **Scores.** Any score in [0,1], such as p-values, local FDR or conformal p-values. The deterministic guarantee does not need super-uniform p-values.

## 3. Impact — potential & realized

**Simulations** (stationary, jump shift, AR(1); 500 replications; α = 0.1).
- **Error control:** SF and SAFFRON show substantial FDP_w inflation under shift and dependence. MART and SMART stay near α.
- **Power:** SMART has higher power than MART, matches SF under stationarity, and beats SF and SAFFRON under shift and AR(1).
- **Alpha-death:** OnlineSCI hits it in all four settings.

**Real data.** High-volatility-day screening for Tesla, NVIDIA and Google: 2,774 trading days (2013–2024), GARCH(1,1) scores, conformal p-values, α = 0.3, w = 30.
- MART and SMART kept testing active, with FDP_w near target.
- The baselines showed alpha-death (Tesla, Google) or FDP inflation (NVIDIA).

**Open issues (stated).** Choosing the step sizes γ and η, and pointwise guarantees under general dependence.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — an ACI-style feedback controller applied to online FDR, with a useful "recent errors" target

**Data science relevance.** It fits any alerting or anomaly pipeline where ground truth arrives after each alert (fraud review, data-quality checks, metric-anomaly triage) and stakeholders care about how noisy alerts have been *lately*. The update rule is two lines.

**Limits.**
- It needs per-decision feedback, which many experiment-monitoring settings lack.
- The guarantee is on *time-averaged* FDP_w, not a per-window bound.

### Similar / related work

- [**Adaptive Conformal Inference Under Distribution Shift**](https://arxiv.org/abs/2106.00170) — Gibbs & Candès, the threshold-feedback idea MART borrows.
- [**Online control of the false discovery rate with decaying memory**](https://arxiv.org/abs/1710.00499) — Ramdas et al., the decaying-memory FDR and alpha-death.
- [**Multivariate Betting: Leveraging the Covariance for Sequential Mean Testing**](2026-12-11-arxiv-multivariate-betting-sequential-mean-testing.md) (in this bank) — another sequential-testing tool for streams.

### Jargon buster

- **FDP / FDR** — The share of flagged items that are false alarms, and its expected value.
- **Moving-window FDP** — The same share computed only over the last w decisions.
- **Alpha-death** — Thresholds shrink so far that a procedure effectively stops rejecting.
- **Conformal p-value** — A p-value from the rank of a new score among past null scores.
