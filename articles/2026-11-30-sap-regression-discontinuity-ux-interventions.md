---
id: sap-regression-discontinuity-ux-interventions
title: "Causal Effect Estimation for UX Interventions without Randomized Controlled Experiments"
source: "SAP (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.37107"
published: "2026-11"
added: "2026-11-30"
category: experimentation-causal
tags: [regression-discontinuity, quasi-experiment, ux-research, deployment-cutoff, local-average-treatment-effect, placebo-cutoffs, task-completion, enterprise-software]
novelty: 2
sourced_via: "full-text fetch"
---

# Causal Effect Estimation for UX Interventions without Randomized Controlled Experiments

**Source:** [SAP (arXiv stat.ME)](https://arxiv.org/abs/2611.37107) · Published 2026-11 · Added 2026-11-30
**Category:** Experimentation & Causal Inference · **Tags:** `regression-discontinuity`, `quasi-experiment`, `ux-research`, `deployment-cutoff`, `local-average-treatment-effect`, `placebo-cutoffs`, `task-completion`, `enterprise-software`

## TL;DR

SAP had no experimentation platform when it redesigned the Provisioning Wizard in SAP HANA Cloud Central. So the authors used the deployment date as the cutoff in a sharp regression discontinuity (RD) design. Within an MSE-optimal 12-day window, the redesign raised the per-operation completion probability by 17.9pp [3.56; 29.69]. Within a 10-day window, it cut time to successful completion by 98.41 seconds [29.02; 164.24]. Placebo cutoffs are used as validity checks. For completion time, two pre-cutoff placebo dates were significant until a Bonferroni correction.

## 1. Business context

A/B tests are the gold standard for UX changes. In production business software they are often not possible, the authors say, because of technical infrastructure limits, organizational constraints, or concerns about giving users unequal experiences. HANA Cloud Central had no controlled experimentation infrastructure at the time of this redesign. Descriptive analytics alone cannot tell a design effect apart from temporal trends and confounders.

The product: the Provisioning Wizard is the step-by-step UI for creating a new SAP HANA Cloud instance. Its completion rate feeds directly into KPIs like the number of provisioned instances. Usage data from March 2024 to March 2025 (Azure Monitor Application Insights) showed:
- Overall wizard completion of only **39.5%**.
- Time concentrated in **Step 2** (129 s on average; mandatory fields) and **Step 5** (48 s; optional advanced settings).
- The highest drop-out among configuration steps at Step 5 (**37.5%** of users reaching it) and Step 2 (**14.9%**).
- New users took longer than returning users (423 s vs 356 s).
- **77.6%** of running instances had advanced options disabled, and **34%** used entirely default configurations.

The redesign came in two phases. Phase 1 added four configuration paths: presets (one step, essential fields only), manual, clone, and JSON import. Phase 2 reorganized the full manual flow: settings grouped by priority, rarely changed items moved to an advanced step, fewer transitions, and inline help.

The paper aims to give UX researchers and product managers a practical, theory-grounded recipe for this situation.

## 2. Technical details

- **Framework.** The paper uses the Neyman–Rubin potential-outcomes model. It explains why naive before/after differences suffer omitted-variable bias when unobserved factors (user sophistication, job role, task urgency) affect both exposure and outcomes.
- **Design.** A sharp RD (Thistlewaite & Campbell 1960). The running variable is the date a user started a provisioning session. Treatment switches deterministically at the deployment date τ. The assumptions listed are SUTVA, continuity (only the running variable changes discontinuously at τ), and "conditional independence" (no self-selection). The authors argue that users "cannot anticipate the redesign, [so] self-selection into treatment is impossible." The estimand is the LATE at the cutoff, so by construction it applies only to users near τ.
- **Landscape-specific cutoffs.** The redesign shipped at the beginning of July 2025, but the date differed across **33 landscapes**. Each operation's distance to the cutoff is measured against its own landscape's date.
- **Data.**
  - Event-level usage logs from productive landscapes, 1 June to 31 July 2025, aggregated to the *operation* level (all actions after opening the wizard).
  - Logs exist only for users who accept cookies.
  - Data-lake provisioning (115 operations) is excluded, so only databases are analysed.
  - Totals: **922 unique users**, **2,075 operations** (911 old wizard, 1,164 new).
- **Outcomes.** (1) Task completion (binary). (2) Time to task completion in seconds, analysed only on operations that successfully provisioned a database. The time variable is very skewed (17.28 s to 7,781.47 s; mean 378.19 s, median 163.87 s), so it is log-transformed.
- **Estimation.**
  - Completion: a local logistic regression on T, R (days to cutoff), and T×R.
  - Time: a local log-linear regression with the same terms.
  - Bandwidths come from an MSE-optimal empirical selector, citing rdrobust (Calonico et al. 2015): ±12 days for completion and ±10 days for time.
  - The LATE is obtained by simulation: 1,000 draws from a multivariate normal built on the coefficient estimates and covariance matrix. Empirical p-values are reported.
- **Validity checks.** Placebo cutoffs at ±3, ±5, ±7 and ±10 days from τ. For time to completion, the authors also compare manual-path users in the new wizard against the old wizard, expecting no difference.

## 3. Impact — potential & realized

**Measured — completion.**
- Naive comparison on all operations: 39.48% (old) vs 47.41% (new), +7.92pp [3.08; 12.77]. χ² with Yates correction p = 0.001; Fisher's exact test p = 0.001.
- A single-indicator logistic model gives odds +38.16% [13.87%; 67.72%]. A simulation suggests that 196 [78; 351] of the 515 failed June operations would have succeeded with the new wizard. This rests on two stated assumptions: users who enter the wizard want to create an instance, and drop-outs do not create one later.
- **RD (646 operations: 293 old, 353 new).** T coefficient 0.738 (SE 0.319, p < 0.05). Simulated LATE **+17.9pp [3.56; 29.69]**, empirical p = 0.007. None of the placebo cutoffs is significant.

**Measured — time to completion.**
- Naive back-transformed means: 193.15 s (old) vs 172.27 s (new), a 20.88 s gap. Welch t-test p = 0.172, not significant.
- The authors attribute this to learning: users have to adapt to an unfamiliar flow. They compare first-time users of the old wizard with all users of the new one, since nobody could be familiar with the new flow. The gap then grows to **98.17 s**, i.e. **36.3% faster [21.79%; 48.12%]**, p = 2e-05. Misflagging returning users as new (other browser, cleared cache) would bias toward no difference, they note.
- Usage by path among successful new-wizard completions: Manual 295, Preset 79, JSON 13, Clone 6.
  - Non-manual paths averaged 159.75 s vs 193.15 s for the old wizard (p = 0.09).
  - The preset path alone averaged 143.29 s (p = 0.013).
  - Manual vs old wizard: p = 0.334, which the authors read as a sanity check.
- **RD (245 operations).** T coefficient −1.030 (SE 0.338, p < 0.01). Simulated LATE **−98.41 s [29.02; 164.24]**, empirical p = 0.003. Placebo cutoffs at τ−5 (p = 0.01) and τ−7 (p = 0.02) were significant. After a Bonferroni adjustment (α_adj = 0.008), none were. The authors say this shows "some indication of a discontinuous change prior to the actual treatment assignment date" but generally confirms validity.

**Stated limitations and scope.**
- The LATE applies only near the cutoff.
- The data cover only cookie-consenting users.
- The simulation of extra provisioned instances rests on the two assumptions above.
- Future work: propensity score matching, DiD, IV and synthetic control for UX evaluation.

**Potential.** The paper offers a template that a product team without an experimentation platform can reuse: deployment date as running variable, landscape-specific cutoffs, MSE-optimal bandwidth, simulated LATE and placebo dates.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 2/5 — A clear industrial worked example of RD-in-time; the method is textbook and some threats get light treatment

Nothing here is methodologically new. This is a sharp RD with a calendar-time running variable, often called RDiT, a close cousin of interrupted time series. Its value is as a well-documented case study from enterprise B2B software, where A/B infrastructure is often missing. The landscape-specific cutoffs are a nice practical touch: staggered rollout dates make the design less exposed to a single calendar shock.

Several things deserve more caution than the paper gives them:
1. **Time is not a score.** With time as the running variable, "no self-selection" is not the only threat. Anything else that changed in early July (seasonality, other releases, a shift in customer mix) would load onto T. The significant pre-cutoff placebos for completion time hint at this, and a Bonferroni rescue of placebo tests is weak comfort.
2. **The time outcome is conditioned on completion.** The redesign raised completion by about 18pp, so the completer populations on each side probably differ, which is post-treatment selection. The 98-second effect could partly reflect *who* finishes rather than how fast.
3. **The familiarity adjustment is asymmetric.** First-time old-wizard users are compared with *all* new-wizard users, which mixes novelty with user-type differences.
4. **Repeated operations.** There are 922 users behind 2,075 operations. The paper does not describe clustering standard errors by user.
5. **Few, discrete support points.** The running variable is a date, so a 10- to 12-day window gives few distinct values.

None of this sinks the completion result. It looks robust across naive tests and the RD. But the efficiency claim is softer than the headline. Teams copying this should add a covariate-continuity check, a donut or global-polynomial sensitivity analysis, and a pre-period with the same calendar window from the year before.

### Similar / related work

- [**Optimizing at the Edge: Using Regression Discontinuity Designs to Power Decision-Making**](2026-09-25-instacart-quasi-experiment-rdd.md) (in this bank) — Instacart's RDD exploits a hard rounding threshold in card-authorization buffers rather than a calendar date. Its RDD estimate was later checked against a live experiment, which this SAP paper could not do.
- [**Beyond the A/B Test: Experiment Designs for Your Toughest Questions**](2026-09-25-statsig-beyond-ab-test-designs.md) (in this bank) — a practitioner catalogue of non-standard designs, useful for placing RD next to switchbacks, synthetic control and other options when randomization is constrained.
- [**Proportion Outcomes in Interrupted Time Series Analysis: Why Both Boundedness and Autocorrelation Matter**](2026-10-26-arxiv-proportion-outcomes-interrupted-time-series.md) (in this bank) — interrupted time series is the closest relative of RD-in-time, and that paper's warnings about bounded outcomes and serial dependence apply to a completion-rate series like this one.
- **rdrobust: An R package for robust nonparametric inference in regression-discontinuity designs** — Calonico, Cattaneo & Titiunik (R Journal 2015), the source of the MSE-optimal bandwidth selector used here.

### Jargon buster

- **Regression discontinuity (RD) design** — compares units just below and just above a cutoff on a running variable that determines treatment, treating them as comparable.
- **Sharp RD** — treatment switches deterministically at the cutoff: everyone after the deployment date sees the new UI.
- **Running variable** — the variable whose threshold decides treatment, here the date a provisioning session started.
- **LATE (local average treatment effect)** — the effect for units at or near the cutoff, not for the whole population.
- **MSE-optimal bandwidth** — a data-driven window around the cutoff that trades bias (from distant, less comparable units) against variance (from too few units).
- **Placebo cutoff** — rerunning the analysis at fake cutoff dates where no effect should appear; significant placebo effects signal that something other than the treatment changed.
- **Bonferroni correction** — divides the significance level by the number of tests to limit false positives across many tests.
