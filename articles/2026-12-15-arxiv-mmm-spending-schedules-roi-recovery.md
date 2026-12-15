---
id: arxiv-mmm-spending-schedules-roi-recovery
title: "Spending patterns, panel size, and ROI recovery in Bayesian marketing mix models: A simulation study"
source: "arXiv (stat.ME) — Adrian Quintero (Blend360) & Emmanuel Lesaffre (KU Leuven)"
url: "https://arxiv.org/abs/2612.22312"
published: "2026-12"
added: "2026-12-15"
category: statistical-modeling
tags: [marketing-mix-modeling, mmm, bayesian, roi, marginal-roi, saturation, adstock, pymc-marketing, prior-sensitivity, geo-panels, measurement-design]
novelty: 4
sourced_via: "full-text fetch"
---

# Spending patterns, panel size, and ROI recovery in Bayesian marketing mix models: A simulation study

**Source:** [arXiv (stat.ME) — Quintero & Lesaffre](https://arxiv.org/abs/2612.22312) · Published 2026-12 · Added 2026-12-15
**Category:** Statistical Modeling · **Tags:** `marketing-mix-modeling`, `mmm`, `bayesian`, `roi`, `marginal-roi`, `saturation`, `adstock`, `pymc-marketing`, `prior-sensitivity`, `geo-panels`, `measurement-design`

## TL;DR

The authors simulate geo panels and fit a correctly specified Bayesian MMM in PyMC-Marketing. Under always-on spending, marginal ROI is recovered well but total ROI is not. In the reference design, mean bias is −9.7% for ROI vs −2.0% for mROI, and the ROI bias depends on the saturation prior. With the same budget, a four-week annual blackout cuts ROI bias to −3.6%, "about as much as tripling the number of regions", and makes the estimate much less prior-sensitive. The paper ends with five practical checks before trusting MMM returns.

## 1. Business context

- **Two questions, two estimands.** Total ROI (ROAS) compares a channel's contribution with *no* advertising and drives keep-or-cut decisions. mROI is the return on the next dollar and drives reallocation.
- **The extrapolation problem.** Always-on channels such as paid search and social never observe spend near zero. Total ROI therefore needs extrapolation of the response curve to zero.
- **Why the prior decides.** Baseline, amplitude and saturation can offset one another and fit the observed range equally well, so the likelihood is flat along those directions and the prior decides.
- **Gap in the literature.** Open-source MMMs (Meridian, Robyn, PyMC-Marketing) are widespread, but no study had jointly evaluated how spending schedules and panel size affect ROI/mROI recovery and credible-interval coverage.

## 2. Technical details

- **Model.**
  - Regional revenue = region intercept + trend + Σ channel amplitude × logistic-saturation(adstock(spend); K) + controls + Gaussian noise.
  - Adstock decay α has a Beta(1,3) prior; PyMC-Marketing default media priors are used as a transparent benchmark.
  - A partially pooled, region-specific amplitude variant is also tested.
- **Design.**
  - 3 channels; 10 regions × 104 weeks in the reference; 100 datasets per configuration.
  - **Saturation:** K ∈ {150, 300, 600}.
  - **Carryover:** α ∈ {0, 0.3, 0.6}.
  - **Signal:** β ∈ {750, 1,500, 3,000}.
  - **Fixed-budget schedules:** always-on, a four-week annual blackout, and two-on/two-off pulsing.
  - **Panel size and aggregation:** varied panel sizes and national aggregation; regional heterogeneity and saturation-prior sensitivity are also examined.

## 3. Impact — potential & realized

**Results (Table 4, 10 regions × 104 weeks).**
- **Saturation.** ROI bias is −9.5% at K = 150 (coverage 0.83) vs −1.7% at K = 600. mROI bias stays between −2.7% and −0.5% (coverage 0.93–0.97). The authors attribute the gradient largely to where the default prior sits relative to each true K.
- **Carryover.** Raising α from 0.3 to 0.6 doubles ROI bias from −4.7% to −9.8%, because adstock smooths away variation. The authors note this may partly reflect prior location.
- **Signal strength.** This has the largest effect. The weakest channel (about 6% of revenue) has ROI bias −26.8% (coverage 0.71), while mROI bias stays around −1.3%. The authors warn that a channel "that looks least productive may thus be especially vulnerable to an underestimated return and premature budget cuts".
- **Schedules.**

  | Schedule | ROI bias | RMSE | Coverage |
  |---|---|---|---|
  | Always-on | −9.7% | 18.1% | 0.82 |
  | Blackout | −3.6% | 7.4% | 0.90 |
  | Pulse | −2.6% | 6.5% | 0.96 |

  The blackout costs 3.8% of true return vs 16.7% for pulsing, while achieving a 63% vs 73% reduction in ROI bias.
- **Prior and fit.** Moving the saturation-prior median from 486 to 46 (true K = 150) shifts always-on ROI bias by 14.6 points, vs at most 2.7 under blackout or pulsing. Good fit is no validation: posterior predictive coverage was about 95% and Bayesian R² 0.69–0.84, yet always-on ROI error ranged from −24% to +24% and was unrelated to fit.
- **National data.** Synchronised dark weeks kept ROI recoverable where always-on spending did not.

**Five checks (Table 8).**
1. Report ROI and mROI separately, with interval widths. Always-on ROI intervals were about 1.6–1.9× the width of mROI intervals.
2. Specify saturation priors in spend units and vary them.
3. Plot adstock-adjusted exposure to see how close it gets to zero.
4. Weigh more weeks or regions against dark weeks.
5. Run synthetic-data recovery checks on the planned spend history.

**Limitations (stated).** The conditions are favourable: correct specification, spend independent of demand, no seasonality. The study uses one implementation, three channels and logistic saturation only. Calibration with lift experiments is named as the natural next step.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a clear, quantified case that the spend schedule is part of the MMM's measurement design

**The core point.** MMMs answer "where should the next dollar go?" much better than "what did this channel earn in total?". The point is known informally, but this paper quantifies it with coverage, MCSEs and a decision-relevant trade-off: a 4-week blackout costs about 3.8% of return and removes most of the bias.

**What to do with it.** Analytics teams should:
- stop reporting MMM ROAS for always-on channels without either dark periods or lift-test calibration;
- read the "good fit ≠ right ROI" result as a warning against validating MMMs by in-sample R² or MAPE.

**Caveat.** Everything here is the *best case*; real confounding would only make total ROI worse.

### Similar / related work

- [**When Predictive Fit Misleads: Selecting Marketing Mix Models Using Experimental RoAS Benchmarks**](2026-11-06-arxiv-when-predictive-fit-misleads-mmm-experimental-roas.md) (in this bank) — the same "fit doesn't validate ROI" message from real experiments.
- [**Harnessing the Power of Geo-Experimentation: How Mercado Libre Measures the Effectiveness of Marketing**](2026-09-13-mercadolibre-geo-experimentation-geolift.md) (in this bank) — go-dark geo tests as the calibration route.
- [**Challenges and Opportunities in Media Mix Modeling**](https://research.google/pubs/challenges-and-opportunities-in-media-mix-modeling/) — Chan & Perry (Google, 2017), on why ROAS depends on extrapolation.

### Jargon buster

- **Total ROI vs mROI** — Total return vs zero spend, compared with the return from a small increase on current spend.
- **Adstock** — Carryover: this week's ad effect includes decayed effects of past weeks' spend.
- **Saturation (K)** — The spend level at which the response reaches half its maximum; the curve flattens beyond it.
- **Dark weeks / blackout / pulsing** — Planned periods of zero spend, used here to observe the response near zero.
- **Coverage** — How often a 95% credible interval actually contains the true value across simulated datasets.
