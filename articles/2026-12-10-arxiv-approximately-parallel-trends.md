---
id: arxiv-approximately-parallel-trends
title: "Approximately Parallel Trends"
source: "arXiv (econ.EM)"
url: "https://arxiv.org/abs/2612.15087"
published: "2026-12"
added: "2026-12-10"
category: experimentation-causal
tags: [difference-in-differences, event-study, parallel-trends, pre-trends, robust-inference, generalized-likelihood-ratio, identification-uncertainty, staggered-adoption, confidence-intervals, econometrics]
novelty: 3
sourced_via: "full-text fetch"
---

# Approximately Parallel Trends

**Source:** [arXiv (econ.EM)](https://arxiv.org/abs/2612.15087) · Published 2026-12 · Added 2026-12-10
**Category:** Experimentation & Causal Inference · **Tags:** `difference-in-differences`, `event-study`, `parallel-trends`, `pre-trends`, `robust-inference`, `generalized-likelihood-ratio`, `identification-uncertainty`, `staggered-adoption`, `confidence-intervals`, `econometrics`

## TL;DR

Nikolaj Harmon (Copenhagen), Timo Schenk (Erasmus Rotterdam / Tinbergen) and Mikkel Sølvsten (Aarhus) reinterpret an event study as a *local function approximation*: the control group's path only approximates the treated group's counterfactual near treatment onset, so parallel trends need hold only approximately. Under that reading, standard DiD standard errors are too small because they ignore approximation error. The authors propose a generalized likelihood ratio (GLR) test and confidence interval. Its only inputs are the usual pre- and post-treatment event-study estimates and their sampling covariance. They prove it controls size uniformly over the unknown size of the deviation, even with a fixed number of pre-periods. In simulations calibrated to a cap-and-trade application with five pre-periods, its power stays within 15 percentage points of an infeasible oracle.

## 1. Business context

- **The tension in applied practice.** Event studies need exact parallel trends, but they are routinely run where that is hard to defend. A typical example is a treatment group defined by a life or policy event, compared with "observationally similar" units that did not have it. The paper names two awkward habits. First, researchers condition inference on passing a pre-trend test, which Roth (2022) and de Chaisemartin & D'Haultfœuille (2026) show can make standard inference invalid if parallel trends can fail. Second, when pre-trends are *statistically significant but economically small*, researchers sometimes proceed anyway and report standard CIs.
- **Why practitioners care.** The same pattern shows up wherever DiD is used for launches, geo rollouts or policy changes without randomization. The pre-period plot is used to argue credibility, yet the post-period CI pretends the identifying assumption is exactly true.
- **Prior state.** Existing approaches that allow violations are Manski & Pepper (2018) and Rambachan & Roth (2023), which use deterministic (partial-identification) bounds on post-period violations relative to pre-period ones, and Kwon & Roth (2024), which uses Bayesian priors on the violations. The bounds require choosing a restriction such as the relative-magnitude multiplier M̄, which can be hard to justify, and they often need sensitivity analyses over many choices.
- **The bet.** Rather than reject these uses of event studies, the authors rationalize them. They impose *distributional* (stochastic) restrictions on the approximation error, learn its scale from the pre-period, and deliver a single frequentist CI with no tuning parameter.

## 2. Technical details

- **Framework.** An unobserved study-level variable ω captures aggregate circumstances, including shocks that may move treated and control untreated outcomes differently. The target is the realized-setting ATT τ_t(ω). The DiD approximation f_A(t) = f(0) + (g(t) − g(0)) extrapolates the treated group's untreated path f from the control path g around baseline t = 0. The approximation error R(t) = f(t) − f_A(t) is zero at baseline. The DiD estimate decomposes as β̂_t = τ_t + R(t) + u_t for post-periods and R(t) + u_t for pre-periods. Standard inference accounts for the sampling error u_t but not for R(t).
- **Four assumptions, motivated by four observed best practices** (quoted from reviews by Roth et al. 2023 and Baker et al. 2026):
  1. *Stationary increments*: changes in R over an interval of length h have the same distribution before and after treatment.
  2. *Approximation-error independence*: pre-period errors carry no information on the *realized* post-period error. This matches the practice of not bias-correcting with pre-trends.
  3. *Continuity* of R in (continuous) time. Individual outcomes can still jump, e.g. employment status, as long as the group-level difference is continuous.
  4. *Locally vanishing bias*: E[R(t)] = o(t) as t → 0, like a first-order Taylor approximation. This rules out a known deterministic slope difference at baseline.
  Together these imply R is a driftless Brownian motion: mean-zero, normal, with Var(R(t)) = |t|·Var(R(1)). Uncertainty therefore grows linearly with distance from baseline, which formalizes researchers' existing caution about long horizons. The authors call this "approximately parallel trends". It is strictly weaker than exact parallel trends on the observed periods. It does *not* nest assumptions that impose parallel trends only from baseline onward (e.g. Callaway & Sant'Anna 2021), because those remove the information in the pre-periods.
- **Limiting experiment (Theorem 1).** With sampling error asymptotically normal (Assumption 5), independent of R, and with a consistent covariance estimator (Assumption 6), the short-differenced estimates are jointly Gaussian with covariance A_t·σ² + V_t. Here A_t = diag(I, t) and σ² is a *single scalar nuisance parameter* for approximation quality. The true sampling SD of β̂_t − τ_t is √(tσ² + V_tt), so conventional SEs (√V_tt) are too small. σ² cannot be consistently estimated with fixed pre-periods, but the pre-period estimates are informative about it.
- **Concrete DGP (Lemma 1).** An interactive fixed-effects model, Y⁰_it = μ_i + γ_t + λ_i′f_t + ε_it, with weak Gaussian (Brownian) factors satisfies all assumptions. Then σ² = ‖ξ‖², where ξ is the treated-minus-control gap in mean factor loadings, and the usual cluster-robust covariance recovers only the sampling part.
- **The GLR test (Section 4.1).** The statistic is a likelihood ratio for H₀: τ_t = 0 that profiles σ² ≥ 0 under both the null and the alternative. The critical value is the *worst case* over σ², sup over σ² of c_α(σ²; V̂_t), computed by simulation. Theorem 2 proves uniform asymptotic size control. The authors note that the same GLR built only from post-period estimates would never reject, because the pre-periods are what pin down σ².
- **Confidence interval (Remark 1).** The CI comes from inverting the test, using a min/max over plausible s² of efficiently weighted ATT estimates ± a half-length. It is bounded, contains the Wald interval around the MLE, and is always longer than the exact-parallel-trends efficient CI. For a disconnected inverted set, it takes the convex hull.
- **Behaviour.** As σ² → ∞ (Lemma 2), the GLR reduces to a post-to-pre ratio: the post estimate divided by a "standard error" built from the squared pre-period short differences, compared with a t-quantile with T̲ (number of pre-periods) degrees of freedom. As T̲ → ∞ (Lemma 3), the test becomes equivalent to the oracle Wald test that knows σ². In the *aligned uncertainty* special case, the rejection threshold for the usual DiD t-statistic is flat when a horizon-adjusted pre-trend diagnostic J_t is small and grows linearly in J_t once J_t > 1. With T̲ = 5 at α = 0.05, the flat threshold is ≈ 2.25 versus 1.96, about 15% higher, and this cost vanishes quickly as T̲ grows. The GLR rejects only when the conventional t-test would also reject. The authors deliberately give up unbiasedness to get this property (Remark 2).
- **Extensions (Section 3.5).** The results carry over to aggregated event studies with *time-invariant* weights: staggered adoption, where each cohort is one event study and a balanced panel in event time is required, and discrete time-invariant covariates.

## 3. Impact — potential & realized

**Realized (reported by the source).**
- *Empirical application:* Deschenes et al. (2017), the effect of a cap-and-trade program on nitrogen emissions, with county-clustered SEs. The GLR CIs are wider than the DiD CIs because the pre-period suggests moderate violations, and they widen with distance from baseline. GLR statistics for post-periods 1–4 are 8.098, 6.463, 4.726 and 3.259, against 5% critical values of 5.053, 5.053, 5.208 and 5.333. Critical values came from 5,000 draws from the limiting null.
- *Comparative statics:* shrinking pre-trends by 75% gives GLR 24.4–17.3 and much tighter CIs. Shrinking V̂ by 10× leaves the CIs essentially unchanged, because more precise pre-periods signal a worse approximation. Inflating V̂ by 10× gives CIs similar in length to DiD's, but shifted up and covering zero.
- *Power (50,000 Monte Carlo replications, five pre-periods, the covariance from the application, σ² ranging from 0.5× to 4× the post sampling variance):* size is just below 5%. The power gap to the oracle Wald test is at most 15 pp for intermediate effects. Conventional DiD t-tests show substantial size distortions. Cutting to two pre-periods noticeably increases the power loss. Making pre-period estimates noisier costs much less. Under exact parallel trends (σ² = 0), the GLR loses at most 16.5 pp to the efficient Wald test. It is comparable to standard DiD: less powerful at small ATTs and more powerful at large ones.
- *Robustness (Appendix C):* size stays close to nominal with t₅ or Rademacher (heavy-tailed or bounded) increments, and with a linear drift at t = 1 and 2. Further from baseline, the drift-induced bias dominates and the GLR loses size control. The conventional t-test is distorted in every setting.

**Potential.** The method is a post-processing step on outputs every event-study package already produces: coefficients plus a cluster-robust covariance. The authors' recommendations are:
- Use an inference procedure that accounts for approximation uncertainty whenever pre-trends are doing credibility work.
- Use a balanced panel in event time, with never-treated controls under staggered adoption.
- Include as many pre-periods as the assumption plausibly covers.
- Overlay GLR CIs on the standard event-study plot.

They stress that approximately parallel trends "remains a strong assumption" and still needs design-stage justification. Rambachan–Roth-style bounds remain preferable where institutional knowledge gives tight deterministic restrictions, especially far from baseline.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean, tuning-free frequentist CI for "small but significant pre-trends", built on a model that already exists in Bayesian form

The most useful idea here is the reframing. Pre-trends tell you the *scale* of likely violations, not their realized value. That turns the pre-period from a pass/fail gate into an input to the CI, and it matches how careful analysts already reason. The authors acknowledge that the limiting distribution is the same one implied by Kwon & Roth's driftless random-walk prior. So the genuine contribution is the uniformly valid GLR with a worst-case critical value, plus the clear link to applied practice, rather than a new model of violations. For product and marketplace teams running DiD on geo or market launches, the appeal is that it needs no M̄ to defend in a review. The main caveats:
- The √t growth of uncertainty is an assumption, not a fact. A real linear divergence breaks size control at longer horizons, as the paper itself shows.
- Long post-windows get wide quickly.
- Pre-periods must be comparable, so there is no composition churn, which is hard with user-level panels.
- I saw no released code in the paper, which will slow adoption relative to HonestDiD.

I would expect this to become a standard robustness column next to Rambachan–Roth bounds rather than to replace them.

### Similar / related work

- [**When Covariates Mask Pre-Trends**](2026-11-06-arxiv-when-covariates-mask-pre-trends-honest-did.md) (in this bank) — shows that covariates measured too late flatten placebo pre-trends. That would also understate σ² in this paper's GLR, since both methods read violation size from the pre-period.
- [**Valid Inference After Control Selection in Difference-in-Differences**](2026-10-22-arxiv-valid-inference-did-control-selection.md) (in this bank) — another fix for inference that silently conditions on pre-period behaviour, there by choosing controls on pre-treatment fit, solved with selective inference.
- [**Parallel Trends as a Spectrum**](2026-10-28-arxiv-parallel-trends-as-a-spectrum-l-moments-did.md) (in this bank) — weakens parallel trends along a different axis: which distributional features (L-moments) must be parallel, rather than how exactly the mean must be.
- **Rambachan & Roth (2023), "A More Credible Approach to Parallel Trends"** — cited by the paper. It is a partial-identification method with deterministic bounds, such as relative magnitudes with multiplier M̄. Under this paper's assumptions with five pre-periods, the M̄ = 1 restriction would be violated with probability about 16.7%.

### Jargon buster

- **Event study** — A DiD design that reports a separate treated-vs-control estimate for each period before and after treatment, relative to a baseline period. The pre-period estimates act as placebo checks.
- **Approximation error R(t)** — How far the control group's trend, shifted to match the treated group at baseline, misses the treated group's true untreated path at time t. Exact parallel trends means R(t) = 0 everywhere.
- **Nuisance parameter (σ²)** — An unknown quantity that is not the target but affects the distribution of the estimator. Here it is the variance of the approximation error per period.
- **Generalized likelihood ratio (GLR) test** — Compares the best fit under the null with the best fit overall, optimizing out nuisance parameters in both. A worst-case critical value keeps the error rate valid whatever σ² is.
- **Uniform size control** — The false-rejection rate stays at or below α for *every* value of the nuisance parameter, not just on average or at one value.
