---
id: arxiv-duolingo-calibration-bias-item-launches
title: "Preventing Calibration Bias From Item Launches Under Population Change"
source: "arXiv (stat.ME) — Jewsbury, Liao, Chen & Nydick (Duolingo)"
url: "https://arxiv.org/abs/2612.23215"
published: "2026-12"
added: "2026-12-18"
category: statistical-modeling
tags: [item-response-theory, item-calibration, missing-data, missing-at-random, continuous-testing, multiple-group-irt, fixed-item-parameter-calibration, population-drift, scale-drift, marginal-maximum-likelihood, duolingo]
novelty: 4
sourced_via: "full-text fetch"
---

# Preventing Calibration Bias From Item Launches Under Population Change

**Source:** [arXiv (stat.ME) — Jewsbury, Liao, Chen & Nydick (Duolingo)](https://arxiv.org/abs/2612.23215) · Published 2026-12 · Added 2026-12-18
**Category:** Statistical Modeling · **Tags:** `item-response-theory`, `item-calibration`, `missing-data`, `missing-at-random`, `continuous-testing`, `multiple-group-irt`, `fixed-item-parameter-calibration`, `population-drift`, `scale-drift`, `marginal-maximum-likelihood`, `duolingo`

## TL;DR

In an on-demand test, new items go live partway through the year while the examinee population changes with the calendar. The paper shows that this alone biases item calibration, even when the IRT model is correctly specified. The missing data a launch creates are missing at random given test date, but non-ignorable for a calibration model that leaves test date out. A launched item's difficulty is off by (1 − anchor reliability) × the unmodeled population shift. Over repeated launches with fixed anchors, the bias accumulates until population change "appears entirely as item parameter drift" and reported scores stop tracking it. The fix is to let the latent distribution differ across time blocks whose boundaries sit at launches. The authors say this "removes the bias" in a controlled simulation and in a simulation driven by the Duolingo English Test's real score trajectory.

## 1. Business context

- **Continuous testing.** Large digital assessments, the Duolingo English Test among them, are taken on demand all year rather than on a few fixed dates. So the item pool is maintained continuously too: new items are written, calibrated and launched, old or compromised ones retired, and selection algorithms adjusted.
- **The population moves with the calendar.** The paper cites school-year growth and summer loss, admissions deadlines that concentrate stronger or weaker applicants in certain months, compositional change, seasonal score patterns in frequently given tests, and shocks such as COVID-19 school closures.
- **Why that matters for calibration.** Whether an item *could* have been shown depends on the session date, and date is related to proficiency. So item exposure is related to proficiency. The authors note that calibration across a launch is in effect a common-item nonequivalent-groups design, "regardless of whether it is analyzed as one".
- **Prior state.** Missingness from adaptive item selection is ignorable for likelihood/Bayesian inference using each examinee's full observed responses. Launch missingness is different: it depends on test date, a variable outside the response process, so conditioning on responses does not make it ignorable. Online-calibration research has focused on estimation, linking and design. The authors say "the specification of the population model over the pretest window has received less attention."
- **Two common specifications, both flawed.** (a) One population held fixed over the program's history, which is wrong whenever the population has changed since the reference was set. (b) One population estimated per calibration window, which is wrong whenever a launch falls *inside* the window. Neither conditions on time at the launches.
- **What is at stake.** Without conditioning, "reported score trends then understate real change in proficiency, and cut scores gradually come to correspond to different levels of proficiency."

## 2. Technical details

**Setup.** Examinee j tests at time t_j with θ_j | t_j ~ N(μ(t_j), σ²(t_j)). Item i is available only during a window W_i set by launch and retirement. Responses follow a 2PL model. Item selection may depend on observed responses and time only (condition 3), which covers fixed forms, randomized seeding and adaptive selection with exposure control. Anchors (previously calibrated items) are fixed at operational values, and launched items are calibrated by MML or Bayesian inference.

**Ignorability results.**
- **Proposition 1.** Any analysis model that conditions on arrival time makes the missingness ignorable. That includes a time-blocked multiple-group model or a latent regression θ = β′f(t) + ε.
- **Proposition 2.** If an item's availability changes inside the calibration window (launch, retirement or algorithm change) *and* μ(·) or σ(·) varies over the window, the mechanism is not MAR for the unconditioned model. Marginalizing over time makes p(t | y) depend on the missing responses.

**Bias of one launch (Proposition 3).** These results are exact in a linear-factor auxiliary model and approximate for the 2PL. Let ρ_A = anchor reliability and δ = exposure-weighted population shift relative to what the model assumes. Then:
- discrimination is unbiased: plim â_n = a_n;
- difficulty is shifted: plim b̂_n = b_n − (1 − ρ_A)δ. A population that is stronger than assumed makes the item look easier.
- With ML scoring, where launched items carry share w_L of test information, the score bias is −w_L(1 − ρ_A)δ.
- Corollary 1: the score bias is bounded by |δ|, shrinks as ρ_A → 1, and is proportional to w_L.
- The pseudo-true parameters reproduce the launched-item response distribution exactly. So the bias "cannot be detected by item or model fit statistics such as the RMSD".

**Accumulation over repeated launches (Proposition 4).** Treat the pool as K slots, with one retired and one launched per cycle. Anchors are fixed and the assumed prior stays N(0,1) while the mean moves δ per cycle.
- Recursion: B_g = (1 − ρ_A)gδ + ρ_A·B̄_g^A, where B̄ is the mean bias of the anchor slots.
- Steady state: B_g = gδ − ρ_A·Kδ / (2(1 − ρ_A)) + O(λ^g), and the score drift per cycle S_g − S_{g−1} → −δ. Reported scores drift exactly against the population change "for any anchor reliability and refresh rate". Reliability and refresh rate set only the lag constant and the transient decay rate λ (λ = ρ_A when K = 2).
- **Worked example.** Quarterly cycles, annual pool turnover (K = 4), ρ_A = .80 and a population rising 0.025 SD per quarter. The first launch's difficulty bias is 0.005 and its score bias about −0.001, "far smaller than the standard error of a typical calibration". After 3 years the score bias is −0.13 against a true rise of 0.30, so reported scores show under 60% of the change. After 5 years it is −0.29 against 0.50. With ρ_A = .90 the corresponding biases are −0.07 and −0.18.

**The fix: time-blocked calibration (eq. 9).** Use multiple-group MML with one (μ_g, σ_g) per block and block boundaries at every launch. Anchors stay fixed and launched items are free. This relies on Assumption 1, anchor invariance, because anchor drift is confounded with population change. With fixed anchors, a two-block model is equivalent to fixed item parameter calibration with an updated latent distribution on post-launch data only. Programs using that procedure "already condition on time once per window"; the change is "to end calibration windows at launches."

**Variance cost (Remark 1).** Each block adds two parameters. Var(μ̂_g) ≈ 1/(ρ_A·n_g), and that error enters the launched item's difficulty with the same (1 − ρ_A) factor as an unmodeled shift. Conditioning therefore has lower MSE when |δ| > (ρ_A·n_g)^(−1/2), i.e. when the expected shift exceeds the standard error of a block mean.

## 3. Impact — potential & realized

The evidence is two simulations in R. There is no production deployment or claim about the operational DET scale: the authors say the second study "is not an estimate of drift in the operational scale of the Duolingo English Test".

**Controlled simulation.** Linear (nonadaptive) forms, 500 replications per cell, G = 8 cycles. J ∈ {12, 48} items, refresh π ∈ {.25, .50} (K = 4 or 2), N_g ∈ {500, 2,000}. Paths: none, linear drift δ ∈ {0.125, 0.25} per cycle, or seasonal. Realized anchor reliabilities .53–.87. Four approaches: fixed-prior unconditioned, pooled unconditioned (two-cycle window), conditioned, oracle. Outcome: bias of the estimated population mean.

| Final-cycle bias, drift 0.125, N_g = 2,000, J = 12 | π = .25 (K = 4) | π = .50 (K = 2) |
|---|---|---|
| Fixed prior, observed (predicted) | −0.502 (−0.492) | −0.802 (−0.796) |
| Pooled, observed (predicted) | −0.083 (−0.071) | −0.197 (−0.190) |
| Conditioned | −0.011 | −0.003 |

- **Theory matched practice** under moderate drift and seasonality. Seasonal fixed-prior bias was 0.042 observed and predicted, still nonzero after the mean returned to zero.
- **Steep drift (0.25)** made the bias exceed the prediction, e.g. −1.06 vs −0.98. The authors attribute this to lower effective anchor reliability as the population leaves the anchors' range. Discrimination ratios also rose 6–16% above one once the population had moved two SD.
- **Pooled** bias was one seventh to one quarter of fixed-prior bias, but kept growing over all eight cycles.
- **Conditioned** absolute bias was ≤ 0.03 in every N_g = 2,000 cell. At N_g = 500, up to −0.12 remained under the steepest drift, which the authors attribute to finite-sample error propagating through fixed anchors.
- **Variance cost is real.** Under no change, conditioned RMSE was 0.052 vs 0.034 for fixed prior (J = 12, π = .25, N_g = 2,000), and 0.161 vs 0.063 in the worst cell. Under 0.125 drift the order flipped by an order of magnitude: 0.075 vs 0.504 and 0.233 vs 0.808.

**Operational-trajectory simulation.** True proficiencies came from the reported scores of all certified DET sessions, January 2023 to June 2026, via a rank-based inverse-normal transform standardized to 2023. That trajectory has an annual cycle peaking in December (amplitude ≈ 0.14), a trend of 0.02/year, and annual means up 0.09 (2024) and 0.07 (2025) before returning to the 2023 level in 2026. Design: monthly launches, quarterly calibrations, 42 months, 10,000 sessions per month, 100 replications, anchor reliability .63 (J = 12) or .87 (J = 48).
- The recursion tracked both unconditioned approaches to within 0.002 mean absolute deviation through month 30. Final-year fixed-prior bias was −0.051 observed vs −0.055 predicted (J = 12) and −0.023 vs −0.026 (J = 48).
- Seasonal bias in individual cohorts largely cancelled across a pool holding a year of cohorts. But the elevated 2024–2025 means were absorbed into item parameters, and the score bias persisted after the population returned to its 2023 level.
- Under pooling, cohorts with 3/2/1 months of in-window exposure were biased 0.010/0.014/0.015 (J = 12) relative to conditioning. Conditioned cohort biases were within 0.002 of zero.
- Final-year RMSE: conditioned 0.023 (J = 12) and 0.009 (J = 48), pooled slightly higher, fixed prior 0.053 and 0.024.

**Potential.** The fix is a cheap, local change for programs already doing fixed item parameter calibration: cut windows at launches, at a cost of two parameters per block. The MSE rule gives a threshold for when to use it, about 0.01 SD at the monthly volumes studied.

**Limits stated by the authors.** Bias formulas are exact only for the linear-factor model and understate the bias under the 2PL when the population moves far from the anchors. Both simulations used linear forms, so claims about adaptive designs rest on Proposition 1, not direct evaluation. Exposure control and item drift were not simulated. Biases from the operational trajectory are conservative because reported scores include measurement error. Anchor invariance is assumed. With very frequent launches, block-wise conditioning may be impractical, and a latent regression on a time basis (trend plus annual harmonics) is suggested instead, with residual misspecification playing the role of δ.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a clean closed-form account of how continuous testing quietly turns population trends into item drift, with a one-line operational fix

**What is new.** The ingredients are old: Little's covariate-dependent missingness, Eggen & Verhelst's requirement that each design group's ability distribution be correctly specified, and DeMars's single-population bias. Kim and Keller & Hambleton already showed that the prior must be updated in fixed-parameter calibration. The contribution is putting these together for continuous testing: identifying calendar time as the omitted conditioning variable, deriving the (1 − ρ_A)δ bias, and, most usefully, the accumulation recursion. That recursion shows the steady-state drift rate is −δ whatever the anchor reliability. "Strong anchors will protect us" is therefore false in the long run, and the bias is invisible to fit statistics. Validating against a real operational trajectory from the authors' own program, rather than stylized paths, makes it more credible.

**Practical takeaways.**
- Do not judge this bias by a single launch. A 0.001 score bias at launch becomes −0.13 after three years in the worked example.
- If you calibrate with a fixed N(0,1) prior or one population per window, align window boundaries with launches, retirements and selection-algorithm changes. The MSE rule (|δ| > (ρ_A·n_g)^(−1/2)) tells you when the extra parameters pay for themselves.
- The lesson carries beyond psychometrics. Any sequentially re-anchored measurement system that fixes old parameters and calibrates new ones against a fixed reference population will absorb real trends into its parameters. Examples include feature-embedding recalibration, ranking-score normalization and rating systems with a fixed prior.
- Monitor anchor drift separately. The fix relies on anchor invariance, and anchor drift is confounded with population change.

**Adoption barriers.** Mostly organizational: the change is small, but it needs launch metadata joined to calibration windows. Small blocks raise variance, as the null-path RMSE shows. Evidence for adaptive tests is theoretical rather than simulated.

### Similar / related work

- [**Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps**](2026-12-01-arxiv-drift-or-immaturity-cohort-maturity-correction.md) (in this bank) — another case where a time-dependent observation process is mistaken for (or masks) real drift.
- [**When Listwise Deletion Works: Causal Diagrams and Complete-Case Regression**](2026-11-04-arxiv-when-listwise-deletion-works-causal-diagrams-complete-case.md) (in this bank) — also argues that whether missingness is harmless depends on what the analysis model conditions on, not on a MAR label alone.
- [**Adaptive Experimentation Can Hide Model Error: Detection Limits and Falsification Budgets**](2026-11-13-arxiv-adaptive-experimentation-hides-model-error.md) (in this bank) — related theme of systematic error that fit diagnostics cannot detect.
- [**Correcting for Differential Nonresponse Using Past Election Data**](2026-11-25-arxiv-differential-nonresponse-past-election-correction.md) (in this bank) — selection that depends on the measured quantity, corrected with an external anchor.
- [**Analytically corrected Bayesian modularization for local item calibration**](https://arxiv.org/abs/2608.11542) — Jewsbury & Nydick (2026); cited for the sampling error that fixed anchors ignore, which explains the residual bias and growing RMSE here.
- [**A scalable parametric item calibration engine (SPICE) for explanatory IRT with sparse data**](https://arxiv.org/abs/2605.21782) — Nydick, Liao & Lockwood (2026); cited as the Bayesian calibration option.
- [**S2A3: Thompson sampling and stochastic exposure control for high-stakes CATs**](https://arxiv.org/abs/2606.07364) — Sharpnack et al. (2026); cited as an adaptive selection scheme covered by the paper's selection condition.
- **DeMars (2002), "Incomplete Data and Item Parameter Estimates Under JMLE and MML Estimation"** — calibrating groups of different ability under one population model biased difficulties; the single-launch result is a special case.

### Jargon buster

- **Item calibration** — Estimating each test question's parameters (here difficulty b and discrimination a) from examinee responses so that scores can be computed on a common scale.
- **Anchor items / anchor reliability** — Previously calibrated items whose parameters are held fixed to link new items to the scale. Their reliability (ρ_A) measures how precisely they alone locate an examinee's proficiency.
- **Missing at random (MAR) vs ignorable** — MAR means missingness depends only on observed data. Ignorability means you can drop the missingness mechanism from the likelihood. Both hold here only if the model includes the variable missingness depends on, test date.
- **Fixed item parameter calibration** — Calibrate new items with the old items' parameters frozen at earlier estimates, optionally re-estimating the population distribution.
- **Multiple-group IRT** — An IRT model in which each group (here, each time block) has its own latent mean and variance while item parameters are shared.
- **Pseudo-true parameter** — The value a misspecified model's estimator converges to, i.e. the closest fit within the wrong model.
- **Item parameter drift** — Item parameters appearing to change over time. Here, much of the apparent drift can be population change wrongly absorbed into the items.
