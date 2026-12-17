---
id: arxiv-efficient-did-multiple-periods-right-censoring
title: "Semiparametrically Efficient Difference-in-Differences Estimation with Multiple Time Points under Right Censoring"
source: "arXiv (stat.ME) — Emilie Wessel, Frank Eriksson & Helene Charlotte Wiese Rytgaard"
url: "https://arxiv.org/abs/2612.07557"
published: "2026-12"
added: "2026-12-17"
category: experimentation-causal
tags: [difference-in-differences, staggered-adoption, right-censoring, sequential-missing-at-random, efficient-influence-function, doubly-robust, group-time-att, event-study, time-scale, parallel-trends, register-data]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "arXiv listing (backlog stub)"
---

# Semiparametrically Efficient Difference-in-Differences Estimation with Multiple Time Points under Right Censoring

**Source:** [arXiv (stat.ME) — Wessel, Eriksson & Rytgaard](https://arxiv.org/abs/2612.07557) · Published 2026-12 · Added 2026-12-17
**Category:** Experimentation & Causal Inference · **Tags:** `difference-in-differences`, `staggered-adoption`, `right-censoring`, `sequential-missing-at-random`, `efficient-influence-function`, `doubly-robust`, `group-time-att`, `event-study`, `time-scale`, `parallel-trends`, `register-data`

## TL;DR

Callaway–Sant'Anna-style DiD with staggered adoption assumes every unit is followed for every period. If you measure time from a personal event (years since marriage, tenure, account age), follow-up lengths differ, and that creates right-censoring. The authors extend group-time ATT estimation to right-censored data under "sequential missingness at random". They derive efficient influence functions and estimators fitted by backwards sequential regression, and argue that parallel trends and the aggregated estimands depend on the time scale you choose. In simulations the censoring-aware estimator is close to unbiased, while running the same analysis on calendar time has a bias of about −0.5 (coverage 0.00) when effects vary by group.

## 1. Business context

- **Motivating problem.** The authors are studying the costs of divorce for Danish families using register data. They believe parallel trends is more plausible on **time since marriage** than on calendar year. On that scale, people married late in the data window are observed for fewer years, so their follow-up is right-censored.
- **The gap.** Existing DiD methods "do not accommodate right-censored outcomes". The authors write that, to their knowledge, "no existing approach simultaneously accommodates multiple time periods, staggered treatment adoption, and right-censoring." Close neighbours handle only two periods with outcomes missing at random (Testa, Kennedy & Reimherr 2025) or repeated cross-sections (Botosaru & Gutierrez 2018).
- **The usual workarounds and why they hurt.** Analysts drop censored units (selection bias, lost efficiency), cut follow-up to a fixed length (throws away data), or switch to calendar time (may break the identifying assumptions).
- **Why time scale matters.** Two points from the paper:
  1. **Assumptions depend on the scale.** "No one treated in period 1" and parallel trends can hold on one time scale and fail on another.
  2. **The control group depends on the scale.** On some scales, "not-yet-treated" controls include people who are not even eligible yet, for example people who are not married and so cannot divorce.
- **Who else has this problem.** The paper names health economics, labour economics and demography. The same structure shows up in product analytics whenever the clock starts at signup or first purchase and the data window closes for everyone at once.

## 2. Technical details

**Target.** The group-time effect ATT(t, g) = E[Yₜ(g) − Yₜ(0) | first treated at g], as in Callaway & Sant'Anna (2021). The standard assumptions apply: random sampling, treatment that never switches off, consistency, and limited anticipation of δ periods.

**Two parallel-trends options.**

| Assumption | Comparison group | Testable implications? |
|---|---|---|
| A5: never-treated | Units never treated during follow-up | — |
| A6: Callaway–Sant'Anna not-yet-treated | Not yet treated by every later time s | Yes: it forces several observable trends to be equal |
| A7 (proposed): not-yet-treated by t + δ | Not yet treated by t + δ only | No ("irrefutable") |

- **Where A7 comes from.** It extends Assumption 8 of Marcus & Sant'Anna (2021) to allow anticipation.
- **Why it matters.** A6 restricts the observed data, so its usual influence function "may not be efficient", and the efficient one is hard to derive. A7 leaves the observed distribution unrestricted, so the nonparametric efficient influence function is the only influence function. The authors see A7 as especially useful under censoring, where never-treated units are "often insufficiently observed".

**Censoring model.**
- **Monotone coarsening.** Once a unit is censored, it stays censored.
- **Independent censoring.** At each time r, whether a unit is censored is independent of its future treatment and outcomes, given its observed past. This is "sequential missingness at random".
- **Consequence.** The censoring hazard depends only on observed data. Every full-data quantity can then be written as a chain of regressions on observed data.

**Identification and efficiency.**
- **Theorem 2.1.** ATT(t, g) is point-identified from the observed, censored data under A5 (for t ≤ τ − δ) or A7 (for t < ḡ − δ, where ḡ is the last treatment group).
- **Efficient influence functions.** The authors derive them for both estimands, and for the exposure-aggregated ("event-study") estimand, under the nonparametric model. They do this by mapping full-data influence functions to observed data in the style of Tsiatis (2006).

**Estimation.**
- **Estimating equations.** Nuisance estimates are plugged into the influence-function estimating equations.
- **Sequential regression.** Nuisances are fitted by regressing backwards in time, one period at a time. Each step plugs in what is known for sure; for example, a unit already treated cannot be "first treated at g". The authors stress that this "uses all of the (relevant) observed data" and "does not rely on modeling the censoring survival function".
- **Worked example (τ = 4, t = 3).** Regress B (never treated) on the history up to period 3. Multiply the prediction by (1 − D₃)Y₃ and regress on the period-2 history. Repeat down to the baseline covariates.

**Asymptotics (Theorem 4.3, Remark 4.6).** The estimators are asymptotically linear with the efficient influence function when the nuisance error products are o_p(n^−1/2). The remainder suggests "a form of rate double robustness". It vanishes if (the outcome model *or* the propensity model) is right *and* (the censoring hazard *or* the sequential conditional expectation) is right. Variance is estimated by the sample variance of the estimated influence function. A separate theorem covers the exposure-aggregated estimator, which is a sum of products of group shares and ATTs.

## 3. Impact — potential & realized

**Simulation design.**
- **Data.** Register-like data: index (marriage) years spread over 1995–2023, follow-up on the time-since-marriage scale with administrative censoring at 2023, and potential outcomes generated out to 2033 so the truth is known.
- **Treatment timing.** Divorce timing comes from a discrete hazard tuned to resemble Danish divorce data (about 65% never divorced).
- **Built-in assumptions.** Both parallel-trends versions hold on the time-since-marriage scale.
- **DGPs.** Three are reported: DGP1 has no group heterogeneity, while DGP2 and DGP3 have effects that grow with g.
- **Runs.** n = 1,000 and 4,000, with 2,000 replications each.
- **Comparisons.** Observed-data (censoring-aware) estimates vs. full-data "oracle" estimates on uncensored data. At n = 100,000, also an analysis on the calendar time scale.

**Group-time ATTs, censoring-aware estimator.**
- **DGP1.** Bias of at most about 0.02. Coverage of nominal 95% intervals was 0.91–0.95 at n = 1,000 and 0.93–0.95 at n = 4,000 (Table 1).
- **DGP2 and DGP3.** Intervals were conservative in some cells: coverage was up to 0.98–1.00 at n = 4,000, while the oracle stayed at 0.93–0.95 (Tables 5 and 9).

**Exposure-aggregated estimand, comparing time scales (n = 100,000, 2,000 replications, never-treated comparison).**

| DGP | Exposure | True | Calendar-scale bias (coverage) | Oracle full-data bias (coverage) | Censoring-aware bias (coverage) |
|---|---|---|---|---|---|
| 1 (homogeneous) | 0 / 1 / 2 | 0.00 / 0.20 / 0.40 | −0.01 / −0.02 / 0.00 (0.93 / 0.96 / 0.96) | 0.00 (0.95) | 0.00 / 0.01 / 0.02 (0.95 / 0.93 / 0.90) |
| 2 (heterogeneous) | 0 / 1 / 2 | 3.52 / 4.48 / 5.42 | −0.51 / −0.35 / −0.16 (0.00 / 0.04 / 0.77) | 0.00 (0.86–0.92) | 0.00 / 0.01 / 0.03 (0.98 / 0.99 / 1.00) |
| 3 (heterogeneous) | 0 / 1 / 2 | 3.65 / 4.62 / 5.57 | −0.51 / −0.35 / −0.17 (0.00 / 0.01 / 0.71) | 0.00 (0.83–0.93) | 0.00 / 0.01 / 0.02 (0.99 / 1.00 / 1.00) |

The not-yet-treated comparison gives the same picture. The calendar-time bias is −0.52 at exposure 0 in DGP2 and DGP3, and the censoring-aware coverage is 0.92–1.00.

- **What this shows.** When the assumptions hold on the personal time scale and effects vary by group, switching to calendar time to avoid censoring gives a badly biased event-study estimate. The censoring-aware estimator recovers it.
- **Not shown.** The introduction promises an application to the Danish divorce study, but this version contains no empirical results. Nuisance-model choices used in the simulations are not described in the text we could read. No code is mentioned.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a careful, overdue merger of staggered DiD and longitudinal missing-data theory, still in draft shape

**What is new.** Each ingredient is established: Callaway–Sant'Anna group-time ATTs, Marcus–Sant'Anna's not-yet-treated assumption, and the Robins–Rotnitzky / Tsiatis / van der Laan machinery for monotone coarsening with sequential regression. The contribution is joining them for staggered adoption with right-censoring. Two further points have their own value: the observation that A6 restricts the observed data while A7 does not (which changes what "efficient" means), and the explicit argument that the time scale is a modelling choice.

**Why it matters for DS teams.** Many product "event studies" use a personal clock: days since signup, months since first order, tenure at the time of a policy change. Teams usually force a fixed follow-up window or move to calendar time to dodge censoring. The calendar-time rows in the table are the useful warning. With group-heterogeneous effects, the exposure-0 estimate was biased by about 15% with near-zero coverage, even at n = 100,000.

**Caveats.**
- **Draft state.** The simulation section has inconsistencies. The text says "four" DGPs but lists three. It describes DGP1's effect as 1.5(e + δ) in one place and 0.2(e + δ) in another; the tables match 0.2. It also refers to "DGP2 where there is no group heterogeneity", although DGP1 is the homogeneous one. The promised divorce application is missing.
- **Conservative intervals.** Over-coverage of 0.98–1.00 in DGP2 and DGP3 suggests the variance estimate is conservative in heterogeneous settings.
- **Strong censoring assumption.** Sequential missingness at random is plausible for administrative end-of-window censoring. It is much less plausible for drop-out such as churn or emigration.

**Who will copy it.** Register-data epidemiologists and labour economists first. Product teams would need a packaged implementation; the backwards sequential-regression recipe is clear enough to code by hand, but only with care.

### Similar / related work

- [**Causal inference in staggered adoption panels: The correct comparison set depends on your intervention**](2026-10-30-arxiv-staggered-adoption-comparison-set-momentary-vs-longitudinal.md) (in this bank) — also argues that the not-yet-treated comparison set is a substantive choice that changes the estimand.
- [**Do Modern Difference-in-Differences Estimators Change Published Findings in Business Research?**](2026-11-11-arxiv-modern-did-estimators-business-research-replication.md) (in this bank) — shows that the Callaway–Sant'Anna estimators extended here change business conclusions in practice.
- [**Approximately Parallel Trends**](2026-12-10-arxiv-approximately-parallel-trends.md) (in this bank) — another recent rethink of what parallel trends must assume in event studies.
- [**Proximal Difference-in-Differences for Causal Learning under Confounding and Outcome Drift**](2026-11-12-arxiv-proximal-did-long-term-effects-outcome-drift.md) (in this bank) — also derives efficient influence functions for a DiD-type estimand.
- [**When Listwise Deletion Works: Causal Diagrams and Complete-Case Regression**](2026-11-04-arxiv-when-listwise-deletion-works-causal-diagrams-complete-case.md) (in this bank) — when dropping incomplete units is safe, which is the shortcut this paper avoids.
- [**Efficient Difference-in-Differences Estimation when Outcomes are Missing at Random**](https://arxiv.org/abs/2509.25009) — Testa, Kennedy & Reimherr (2025), the two-period version with missing-at-random outcomes.
- [**Semiparametric Doubly Robust Targeted Double Machine Learning: A Review**](https://arxiv.org/abs/2012.06225) — Kennedy (2020), the pathwise-derivative toolkit used for the influence functions.
- **Callaway & Sant'Anna (2021), "Difference-in-Differences with Multiple Time Periods"** — Journal of Econometrics; the group-time ATT framework being extended.
- **Marcus & Sant'Anna (2021)** — source of the not-yet-treated parallel-trends assumption that A7 generalises.

### Jargon buster

- **Group-time ATT, ATT(t, g)** — The average effect at time t for units first treated at time g, compared with their own untreated outcome at t.
- **Right-censoring** — A unit's follow-up stops before the end of the study window, so later outcomes are missing; here it comes mainly from a fixed data-extraction date.
- **Sequential missingness at random** — Whether a unit drops out at each step depends only on what has been observed so far, not on its unseen future.
- **Efficient influence function** — The influence function with the smallest variance; estimators built on it reach the lowest variance possible and support simple standard errors.
- **Irrefutable assumption** — An assumption that places no restriction on observable data, so it cannot be rejected by any test; its plausibility rests on subject knowledge.
- **Exposure-aggregated (event-study) estimand** — The average effect e periods after treatment start, averaged over the treatment groups observed for e periods.
- **Time scale** — The clock used to index periods (calendar year, time since marriage, days since signup); it changes who counts as a comparison unit and whether parallel trends is plausible.
