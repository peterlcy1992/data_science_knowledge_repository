---
id: arxiv-sensitivity-analysis-treatment-effect-varieties-did
title: "Sensitivity Analysis for Treatment Effect Varieties with Application to Difference-in-Differences"
source: "arXiv (econ.EM) — Bach et al."
url: "https://arxiv.org/abs/2612.31299"
published: "2026-12"
added: "2026-12-21"
category: experimentation-causal
tags: [sensitivity-analysis, omitted-variable-bias, difference-in-differences, staggered-adoption, event-study, parallel-trends, riesz-representer, debiased-machine-learning, quasi-gaussian-calibration, robustness-value, partial-identification]
novelty: 3
sourced_via: "full-text fetch"
---

# Sensitivity Analysis for Treatment Effect Varieties with Application to Difference-in-Differences

**Source:** [arXiv (econ.EM) — Bach et al.](https://arxiv.org/abs/2612.31299) · Published 2026-12 · Added 2026-12-21
**Category:** Experimentation & Causal Inference · **Tags:** `sensitivity-analysis`, `omitted-variable-bias`, `difference-in-differences`, `staggered-adoption`, `event-study`, `parallel-trends`, `riesz-representer`, `debiased-machine-learning`, `quasi-gaussian-calibration`, `robustness-value`, `partial-identification`

## TL;DR

Philipp Bach (FU Berlin), Victor Chernozhukov (MIT), Sven Klaassen (Kiel), Jannis Kueck and Mara Mattes (HHU Düsseldorf) and Martin Spindler (Hamburg) extend the Riesz-representer omitted-variable-bias (OVB) framework of Chernozhukov et al. ("Long story short") in two ways. First, a **quasi-Gaussian calibration** summarizes selection on unobservables with one scalar μ², the share of a probit latent index's variance (given X) explained by the omitted confounder. μ² has "the same interpretation" across the ATE, ATT and ATU, which the authors call treatment effect varieties. Second, a **stacking construction** gives bias bounds and debiased-ML inference for weighted aggregates of group-time ATTs, such as staggered-adoption event studies. Simulations with oracle sensitivity inputs give near-nominal coverage for the bound endpoints, while standard intervals "severely undercover". In a re-analysis of hospitalizations and out-of-pocket (OOP) spending, the instantaneous effect ($2,809 at event time 0) stays significant unless a confounder explains at least 12.8% of both residual variations. Effects in later waves do not survive even weak confounding.

## 1. Business context

- **The problem.** Observational studies, including DiD on product launches, policy rollouts or staggered feature adoption, rest on untestable assumptions: conditional ignorability, or parallel trends. An unobserved confounder that affects both treatment timing and outcome trends breaks either one. Sensitivity analysis asks how strong that confounder would have to be to change the conclusion.
- **Pain point 1: sensitivity parameters that are not portable.** In the Chernozhukov et al. framework, the treatment-side sensitivity parameter is defined through the estimand's Riesz representer (the weights that turn outcomes into the target). The ATE, ATT and ATU need different weights, so "statements about the strength of confounding are therefore hard to compare across treatment effect varieties", and each needs its own value.
- **Pain point 2: aggregates.** Applied DiD work headlines aggregates, such as event-study profiles that average many cohort-time ATT(g, t) cells (Callaway & Sant'Anna). "For aggregates across cohorts and periods, a formal derivation of the omitted variable bias and inference for the resulting bounds are missing."
- **Contrast with Honest-DiD-style methods.** Rambachan & Roth and related work bound the post-treatment violation by the observed pre-trends, so they need pre-periods and depend on how informative those are. This paper restricts the *strength of the confounder* instead, so the bounds "apply also when no pre-treatment periods are available". Pre-periods can still be used to inform plausible scenarios.
- **Relation to the authors' own prior work.** Bach et al. (2025) and Wang et al. (2026) already derived OVB formulas for the ATT in the canonical 2×2 DiD. The new parts are the single-scalar calibration across estimands and the aggregation.

## 2. Technical details

**Base framework (Chernozhukov et al., Theorem 1 here).** For a weighted target θ = E[(Y(1) − Y(0))ℓ(D, X)], the gap between the long estimand (conditioning on X and the confounder A) and the short estimand (X only) is

θ − θ_s = ρ · √R²_{Y−g_s∼g−g_s} · √((1 − R²_{α∼α_s}) / R²_{α∼α_s}) · S,

where S = √(σ_s² ν_s²) is identified from data (residual scale times representer scale). The outcome-side R² is the share of short-regression residual variance the confounder would explain. R²_{α∼α_s} measures how much the representer changes when A enters treatment assignment. ρ is their correlation, set to |ρ| = 1 as a conservative benchmark. Representers have an inverse-propensity form, α = ℓ̄(X, A)·[D/p − (1 − D)/(1 − p)], so the estimand changes them only through ℓ̄ (lookup table for ATE, ATT, ATU, GATE).

**Contribution 1: quasi-Gaussian calibration.**
- Treatment is modelled as D = 1(D* > 0), with D* = Φ⁻¹(p(X)) − μA − √(1 − μ²)ε and A, ε independent standard normal. The implied long propensity is p(X, A; μ) = Φ((Φ⁻¹(p(X)) − μA)/√(1 − μ²)).
- It integrates back to the observed p(X), so varying μ² "shifts the long treatment model without changing the fitted short model".
- μ² is the partial R² of A in the latent index given X. Reference point: the McKelvey–Zavoina R² that X explains. Example from the paper: if X explains 0.24, μ² = 0.15 raises the explained share to ≈ 0.35.
- Plugging p(X, A; μ) into each estimand's representer gives R²_{α∼α_s}(μ²) for the ATE, ATT, ATU or any weighted target from one number.
- Stated properties: exact calibration to p(X); a mean-preserving spread, so the long representer's second moment increases with μ²; and a weak-overlap threshold, where E[α²] = ∞ once μ² > 1/2.
- The probit is "an interpretability device". The bound holds whenever the confounding implied by μ² is at least as strong as the true one; treatment need not follow a probit.
- **Inference (Theorem 2).** Neyman-orthogonal scores for θ_s, σ_s², ν_s², r(μ²) and the endpoints θ± = θ_s ± |ρ|C_Y C_D(r(μ²))S, with cross-fitting and n^(−1/4) nuisance rates, for μ² < 1/2. For the ATT the score reduces to the efficient ATT score, which with ΔY as outcome matches the doubly robust DiD score of Sant'Anna & Zhao.

**Contribution 2: staggered DiD via stacking.**
- Running model: Y_it = α_i + λ_t + f_t(X_i) + τ_it D_it + L_it A_i + ε_it. The term L_it A_i, with time-varying loadings, is the only source of a parallel-trends violation.
- Each cohort–time cell k = (g, t₀, t₁, control group) becomes a binary-treatment problem on the pre–post difference ΔY_k, so the framework applies cell by cell.
- For an aggregate θ_agg = Σ w_k θ_k, they draw an auxiliary index K with P(K = k) = w_k and treat it as an observed covariate. The aggregate then becomes a single weighted binary-treatment estimand, and the same OVB bound applies "without modification".
- Aggregate ingredients come from cellwise ones. σ² and ν² are w-weighted averages. Outcome-side strength is a residual-variance-weighted *arithmetic* mean of cellwise strengths. Treatment-side strength is a weighted *harmonic* mean. |ρ_agg| ≤ max_k |ρ_k|.
- Two bound versions. (1) Bound the aggregate inputs directly: a weaker assumption with one set of inputs, but generally a wider bound. (2) Bound every cell and sum the cellwise biases with a common sign: by Cauchy–Schwarz this is at most as wide as (1).
- **Proposition 1.** The endpoint scores are summed over units, so standard errors account for units appearing in several cells and for estimated cohort-share weights. The authors warn that treating each unit–cell pair as independent "can be too small or too large". The appendix handles the kink of |B_agg| when aggregated biases nearly cancel with a sign rule.
- **Practical guidance.** Report bounds under a small set of common values c_Y and μ². With never-treated controls a common μ² per cohort is reasonable. With not-yet-treated controls μ_k² can grow with the treatment window. A constant outcome-side bound must hold for the worst cell.

**Software.** The simulations fit the short models with the DoubleML Python package (cited as Bach et al., 2026), using 5-fold cross-fitting and LightGBM for the boosted learners. A replication package is at github.com/SvenKlaassen/sensitivity-for-did. The authors are all listed with university affiliations; no company affiliation is stated. The acknowledgments thank Claude Opus 5.5 (Anthropic) for help, "particularly with Appendix B".

## 3. Impact — potential & realized

**Monte Carlo (simulation only).** Five periods, cohorts adopting in periods 2, 3 or 4 or never. The covariate design follows Sant'Anna & Zhao DGP 1 and Callaway & Sant'Anna. One unobserved factor A enters through bounded sinusoidal loadings (scale γ = 3.8) and cohort selection via quasi-Gaussian strength μ² = 0.15. There were 2,000 panels of n = 5,000 units. Bounds were evaluated at **oracle** sensitivity inputs, so the true effect sits on one endpoint and the test is whether the endpoint CIs reach nominal coverage.
- One-sided 90% intervals at the relevant endpoint covered close to 0.90 in all cells (0.876–0.921 across ATE/ATT/ATU in Table 4) and all event-study aggregates. The exception was the ATT aggregates at e = 0 and e = 1 (0.913, 0.939), where cellwise biases nearly cancel and coverage exceeds nominal.
- Standard short-parameter intervals "severely undercover", with coverage as low as 0.000 in many cells. In the example panel the pre-trend aggregates exclude zero, so a pre-test would flag the violation.
- Robustness checks (Appendix C.7): with least squares/logit across four designs, minimum cell coverage was 0.87 (simultaneous) and 0.85 (sequential assignment). With gradient-boosted learners, average coverage was 0.86–0.91 in cells and group aggregates and 0.90–0.95 in event-study aggregates, with a minimum of 0.78. The authors suggest the remaining standard-error shortfall comes from the estimator of the short parameter. Results at n = 500 are also reported.
- Oracle confounding strength in one cell (2, 1, 3): the outcome-side R² is ≈ 0.22 and μ_k² ≈ 0.14, reconstructed from explained-variance shares.

**Empirical application (real data, re-analysis).** Dobkin et al. (2018) on hospitalization and OOP medical spending, using RAND HRS Version O. Treatment is first hospitalization in a biennial wave. Covariates are age, sex, race/ethnicity and education. ATT(g, t) cells are estimated with the DML DiD estimator and gradient boosting, using not-yet-treated controls.
- **Samples.** The setting of Ahrens et al. has 656 ever-hospitalized individuals. The main specification adds 1,982 never-hospitalized individuals (G = ∞), which "makes parallel trends less plausible" (latent health may drive hospitalization at all) but improves overlap.
- **Point estimates.** Instantaneous effects range from $1,907 (ATT(11, 11)) to $3,402 (ATT(10, 10)), all significant. The event-time-0 aggregate is $2,809, in line with earlier studies. Later aggregates are smaller and mostly insignificant, and pre-period aggregates (−4 to −2) are insignificant.
- **Scenario.** μ_k² = R²_Y = 0.02 in every cell with ρ = 1. Covariates explain on average under 1% of the variation in ΔOOP spending, so 2% is "strong on the outcome side". On the treatment side they explain on average 22% of the latent index's variance. In this scenario all instantaneous effects and the e = 0 aggregate keep one-sided 97.5% bounds away from zero. Later event times include zero.
- **Robustness values.** For instantaneous cells RV_μ is 0.129–0.225 and RVa_μ is 0.036–0.141. For the e = 0 aggregate RVa_μ = 0.128. At e = 1, RVa_μ is close to zero.
- **Comparison with Rambachan & Roth (HonestDiD).** The e = 0 effect stays positive up to M̄ = 1 (relative magnitudes) or M = $1,970 (smoothness). The approaches "agree that the instantaneous effect remains positive under moderate violations". This paper's bounds also cover cells with no pre-period, such as ATT(8, 8).
- **Overlap caveat.** In the ever-hospitalized sample the e = 0 aggregate is similar ($2,920), but RV_μ is only 0.042 vs 0.169. Age conditioning pushes propensities near one: for ATT(8, 10), 56% of treated units but only 1 of 65 controls have p > 0.9. The authors stress the larger robustness value "does not indicate weaker confounding" and that nuisance diagnostics "are part of a credible sensitivity analysis".

**Potential.** Analysts get one dial (μ²) that means the same thing for the ATE, ATT and ATU, and inference-ready bounds for the event-study plots they already report. This works with DML learners and without needing pre-periods.

**Limits as stated or implied by the source.** Simulations evaluate coverage at *oracle* inputs, so they validate inference, not the choice of inputs. Calibration and inference require μ² < 1/2. Bound width is sensitive to overlap. Choosing plausible μ² and R²_Y remains a judgment call benchmarked against covariates, "although such a confounder can be stronger than the covariates". Near-cancelling aggregated biases need special handling.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a careful, practical extension of the "Long story short" OVB machinery to the DiD event-study plots people actually publish

**What is new.** The OVB identity, Riesz representers, DML scores and even the ATT-in-DiD bound already exist (Chernozhukov et al.; Bach et al. 2025; Wang et al. 2026). The quasi-Gaussian device was mentioned in a footnote before. Two pieces are genuinely useful:
- turning that footnote into a calibrated, estimand-agnostic dial with an R²-style reference point (McKelvey–Zavoina);
- the stacking argument. It makes aggregation "free", since the aggregate strengths are arithmetic/harmonic means of cellwise ones, and it delivers unit-level influence functions that handle units appearing in many cells.

That is solid econometric engineering rather than a new paradigm.

**Practical takeaways.**
- If you report a Callaway–Sant'Anna event study, you can now attach a confounding-strength robustness value to each horizon, including horizons without pre-periods. It complements HonestDiD rather than replacing it, and the paper shows the two agreeing on the HRS data.
- The overlap lesson travels well. A *higher* robustness value can simply reflect better overlap, so read RVs alongside propensity diagnostics and the sample's plausible confounding.
- Being able to say "μ² = 0.02 for ATT and ATU alike" makes sensitivity statements comparable across estimands. That matters when stakeholders ask for both effect-on-adopters and effect-if-rolled-out.

**Adoption barriers.** Choosing the scenario is still the hard part. The simulations validate coverage only at oracle inputs. Implementation is likely to flow through DoubleML: the paper's simulations use it, and its citation key matches the lead author's group. That makes uptake easy for Python users but the method is less visible elsewhere.

### Similar / related work

- [**Approximately Parallel Trends**](2026-12-10-arxiv-approximately-parallel-trends.md) (in this bank) — Harmon, Schenk & Sølvsten, cited here: treats the control path as a local approximation and inflates inference for approximation error. It uses pre-trend information, whereas this paper bounds confounder strength.
- [**Generalized Difference-in-Differences: Honest DiD on Two Axes, and Its Regularization Counterpart**](2026-12-17-arxiv-generalized-did-honest-two-axes.md) (in this bank) — breakdown-value robustness for DiD using placebo comparisons across groups and time; a contrasting, pre-trend/placebo-based route to the same question.
- [**When Covariates Mask Pre-Trends**](2026-11-06-arxiv-when-covariates-mask-pre-trends-honest-did.md) (in this bank) — shows pre-trend-based Honest-DiD bounds can be too narrow with badly timed covariates, which motivates confounder-strength bounds that do not lean on pre-trends.
- [**Sensitivity analysis for treatment effects in difference-in-differences models using Riesz representation**](https://arxiv.org/abs/2510.09064) — Bach, Klaassen, Kueck, Mattes & Spindler (2025); the direct predecessor deriving the OVB bound for the ATT in 2×2 DiD.
- [**Omitted variable bias in difference-in-differences designs**](https://arxiv.org/abs/2609.19386) — Wang, Sant'Anna, Chernozhukov & Cinelli (2026); parallel work parameterizing the treatment side as a relative increase in the average odds of treatment among the treated.

### Jargon buster

- **Treatment effect varieties** — The authors' name for weighted average effects such as the ATE (everyone), ATT (the treated) and ATU (the untreated), which differ only in the weights applied to unit-level effects.
- **Riesz representer** — The weight function α such that the target equals E[Y·α]. For the ATE it is the familiar inverse-propensity weight. Confounding biases the estimate only if it changes both the outcome regression and this weight.
- **Short vs long estimand** — The short estimand adjusts only for observed X; the long one also adjusts for the unobserved confounder A. Their gap is the omitted-variable bias.
- **Quasi-Gaussian calibration (μ²)** — A probit-style device that lets a hidden standard-normal confounder explain a share μ² of the treatment index's residual variance while keeping the observed propensity score fixed. It translates one belief into the treatment-side input for every estimand.
- **McKelvey–Zavoina R²** — A pseudo-R² for probit models: the share of latent-index variance explained by covariates. Here it is the benchmark for judging whether a given μ² is large.
- **Group-time ATT, ATT(g, t)** — The effect in period t on the cohort that adopted in period g (Callaway & Sant'Anna). Event-study plots average these by time since adoption.
- **Stacking construction** — Picking a cohort–time cell at random in proportion to its aggregation weight and treating the cell label as a covariate, which makes an aggregate behave like a single binary-treatment problem.
- **Robustness value (RV_μ / RVa_μ)** — The smallest common confounder strength (on both sides) at which the bias bound (RV) or its confidence bound (RVa) reaches zero.
