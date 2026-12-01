---
id: arxiv-drift-or-immaturity-cohort-maturity-correction
title: "Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps"
source: "Yin et al. (arXiv stat.AP)"
url: "https://arxiv.org/abs/2611.34991"
published: "2026-10"
added: "2026-12-01"
category: product-analytics
tags: [cohort-analysis, delayed-outcomes, provisional-labels, concept-drift, adwin, lepski, chain-ladder, competing-risks, credit-risk, preregistered-replication]
novelty: 4
sourced_via: "full-text fetch"
---

# Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps

**Source:** [Yin et al. (arXiv stat.AP)](https://arxiv.org/abs/2611.34991) · Published 2026-10 · Added 2026-12-01
**Category:** Product Analytics & Metrics · **Tags:** `cohort-analysis`, `delayed-outcomes`, `provisional-labels`, `concept-drift`, `adwin`, `lepski`, `chain-ladder`, `competing-risks`, `credit-risk`, `preregistered-replication`

## TL;DR

When outcomes take years to arrive (defaults, exits, patent grants), recent cohorts' labels are provisional: not-yet-observed outcomes count as negatives, so recent rates look low and are easily mistaken for drift. The paper proves that Lepski-type adaptive windows and the ADWIN drift detector, fed provisional labels, get *worse* with more data and settle on the youngest, most biased cohort even when nothing changed. Weighting cohorts by expected maturity fixes this and is minimax-optimal up to a log factor. Learning a young cohort's own timing is nearly hopeless (58× more data needed in a typical case), and on 11.4 million records across four datasets it never gave a detectable gain. Maturity-corrected labels cut classifier error by 73% and 91% in a preregistered replication.

## 1. Business context

Any metric with a long outcome window has this problem: loan defaults, churn or LTV by signup cohort, conversion with long lags, startup exits. At any snapshot, old cohorts have revealed most outcomes and young ones few. Default classifiers trained on a mortgage snapshot's provisional labels under-predict the six youngest vintages' default rate by 59–66%. Real change also shows up first in the youngest cohorts, so immaturity and drift are confounded exactly where monitoring looks. Existing tools each handle part of it: label-delay drift methods assume late-but-final labels; delayed-feedback/PU methods assume one delay curve for all cohorts; insurance reserving (chain ladder, Cape Cod) completes young cohorts with older cohorts' development.

## 2. Technical details

- **Setup.** Cohort c observed to age A_c = T − c; target horizon rate p_H(c) (e.g. 7-year default). **Maturity** m_c = G_c(A_c)/p_H(c), the share of horizon events already observed. Provisional "events so far" estimate m_c·p_H(c), not p_H(c).
- **Level-and-speed model.** ψ(G_c(a)) = θ(c)·Λ₀(s(c)·a): a cohort-specific level θ and speed s on a shared timing curve; identity scale (mixture-cure reading) or −log(1−y) (Fine–Gray sub-distribution hazard), with competing exits.
- **Theorem 1:** Lepski-type rules and ADWIN with provisional labels select the youngest cohort once the sample is large, even without drift.
- **Theorem 2 / Cor. 3:** maturity-weighted windows adapt to unknown drift at the minimax rate up to a log factor; misstated maturities leave an error floor.
- **Theorem 4–6:** one snapshot identifies a cohort's speed in principle; equal-speed corrections such as the chain ladder err in a predictable direction (a cohort 30% faster, seen to age 2, has a 7-year rate 10% *below* reference but the chain ladder reports 7% *above*); calendar shocks that differ across groups are separable from cohort change.
- **Theorem 7:** not knowing a young cohort's speed multiplies the asymptotic variance of its rate by a factor set by maturity and the shape of early events, not by sample size; for a typical curve two years into a seven-year horizon, matching known-timing precision needs 58× more data. A finite-sample lower bound holds too.
- **Ablation estimator.** Chain ladder → exact unit age → calendar covariates → cohort speeds smoothed toward older neighbours ("full method", used as an ablation tool, not proposed as a method).

## 3. Impact — potential & realized

**Measured.**
- **Data:** 4.2M mortgages and 1.9M patent applications (backtests; the mortgage pre-registered comparison was not significant), plus a preregistered replication on 1.4M small-business (SBA) loans and 3.9M federal civil cases.
- **Simulations:** over 972 settings, Lepski and ADWIN errors for the youngest cohort rise with data while the maturity-weighted rule improves.
- **Maturity correction:** cuts mortgage classifier error by more than half after 2012 and by a fifth in the 2006–2012 crisis; 73% and 91% in the replication.
- **Cohort speeds:** no gain detectable by the pre-declared test in any dataset; on patents and SBA loans they got the direction of change wrong more often than the chain ladder.
- **Hazard model:** a standard competing-risks hazard model (one age baseline per cause, cohort effects, calendar covariates) was at least as accurate as the full method on three of four datasets.

**Practice rules (authors):** (1) always correct provisional labels for maturity, estimated on mature cohorts, before any window rule, drift detector or classifier; (2) prefer a standard competing-risks hazard model; (3) add cohort-specific speeds only if a rolling-origin backtest shows a gain.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A rigorous warning every cohort dashboard and drift monitor needs

The ingredients are old (actuarial reserving, competing risks), but the result that standard drift detectors *degrade with more data* under provisional labels is new, important and easy to miss. It applies well beyond credit: churn-by-signup-cohort charts, LTV curves and delayed-conversion metrics all show "recent cohorts look worse/better" artefacts. The honest reporting (a non-significant preregistered result, a simpler baseline winning on three of four datasets) makes the practical advice credible: correct for maturity, use a plain hazard model, don't chase per-cohort timing.

### Similar / related work

- [**Proximal Difference-in-Differences for Causal Learning under Confounding and Outcome Drift**](2026-11-12-arxiv-proximal-did-long-term-effects-outcome-drift.md) (in this bank). Another treatment of outcome drift over time, in a causal setting.
- [**Model Excellence Scores: A Framework for ML Quality at Scale at Uber**](2026-08-30-uber-model-excellence-scores.md) (in this bank). Production model-monitoring practice that this paper's drift caveats apply to.
- **Modeling delayed feedback in display advertising** (Chapelle, KDD 2014). The single-delay-curve correction this paper generalises across cohorts.

### Jargon buster

- **Provisional label** — an outcome marked negative only because it has not happened *yet*.
- **Maturity** — the share of a cohort's eventual (horizon) outcomes already observed.
- **ADWIN** — adaptive windowing drift detector that cuts history where two sub-windows' means differ.
- **Lepski's method** — choose a window by growing it until older data look statistically different.
- **Chain ladder** — actuarial method that completes young cohorts using older cohorts' growth from the same age.
- **Competing risks** — an alternative exit (prepayment, shutdown) that rules out the event of interest.
