---
id: arxiv-sequential-monitoring-concept-drift-neural-networks
title: "Sequential monitoring of concept drift with neural networks"
source: "Bastian et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.01521"
published: "2026-12"
added: "2026-12-02"
category: statistical-modeling
tags: [concept-drift, sequential-monitoring, change-detection, cusum, residual-empirical-process, false-alarm-control, neural-networks, serial-dependence, model-monitoring]
novelty: 3
sourced_via: "full-text fetch"
---

# Sequential monitoring of concept drift with neural networks

**Source:** [Bastian et al. (arXiv stat.ME)](https://arxiv.org/abs/2612.01521) · Published 2026-12 · Added 2026-12-02
**Category:** Statistical Modeling · **Tags:** `concept-drift`, `sequential-monitoring`, `change-detection`, `cusum`, `residual-empirical-process`, `false-alarm-control`, `neural-networks`, `serial-dependence`, `model-monitoring`

## TL;DR

A sequential test for concept drift, meaning a change in the regression function f_t in Y_t = f_t(X_t) + ε_t, that runs with no fixed end date. A neural network (or a linear model, or splines) is fit on past data. Its out-of-sample residuals on new data go into a multiscale CUSUM that compares the empirical residual CDF of the first ℓ and the last ℓ test points. The authors prove asymptotic control of the probability of *any* false alarm over an unbounded horizon under serial dependence, and consistency against any fixed change. Detection delay is of order (log t*)². The paper is theory only: it has no simulations and no real-data experiments.

## 1. Business context

Deployed models go stale when the input–output relationship shifts, even if the inputs look the same (concept drift, as opposed to covariate drift). The authors frame the cost on both sides. Detecting late means relying longer on an unreliable model. A false alarm "may trigger costly interventions, such as unnecessary model inspection, retraining, or the premature disposal of valuable historical data." ML drift detectors such as ADWIN are fast and work well in practice, but they typically do not bound the *global* false-alarm probability. Statistical sequential-monitoring methods do bound it over an open-ended horizon (going back to Chu et al. 1996). However, existing regression monitors are mostly built for linear or parametric models, because they need a linear representation of the estimator, and such a representation is hard to get for neural networks. The authors say this is, "to the best of our knowledge," the first procedure that detects changes in a nonparametric regression function while controlling the false-alarm probability over time.

## 2. Technical details

- **Hypotheses.** H0: f_t = f⁽¹⁾ for all t. H1: f switches to f⁽²⁾ after an unknown t* > N. Equality is P_X-almost sure. (X_t, ε_t) is stationary and weakly dependent: a causal Bernoulli shift with Ψ₂-physical dependence decaying geometrically, δ(j) ≤ Aρʲ.
- **Test-then-train split.** An update schedule N = R₀ < R₁ < … fixes the training/test boundary. At each update the model is refit on all data so far. New points are scored with the *same* fit until the next update, so earlier test points eventually become training data. Because residuals are always out-of-sample, the estimator does not need an asymptotic linear representation.
- **Detector.** Residual indicators 1{Y_i − f̂(X_i) ≤ x}. For each window length ℓ ≤ ⌊(t − R_a)/2⌋, take the sup-norm gap between the summed indicators of the last ℓ and first ℓ test points. Weight it by w(t,ℓ) = [√ℓ {log(C + N/ℓ) + log(C + (t−N)/N)}]⁻¹ and maximise over ℓ. Raise an alarm when the result exceeds q_γ,N (Algorithm 1). The whole residual CDF is scanned because a change in f need not shift the residual mean.
- **Theorem 2.3 (calibration).** The schedule must satisfy inf (R_{a+1} − R_a) ≥ c_R·N. Under that condition the sup of the detector over the infinite horizon has an *upper-tail* Gaussian approximation by a Kiefer–Müller-process functional T^G, valid for all thresholds above a constant τ_F. Long windows are Gaussian. Short windows are only shown to be bounded collectively, through a dyadic-shell / Borel–Cantelli argument.
- **Corollary 2.5.** For sufficiently small γ, P(any false alarm) → γ. T^G is not pivotal: it depends on the long-run covariance kernel of the error indicators, which can be estimated with a Newey–West HAC estimator, and on the schedule. With the doubling schedule R_a = 2ᵃN, T^G has the same distribution for every N.
- **Proposition 2.7 (power).** Detection is omnibus consistent against any change with ‖f⁽²⁾ − f⁽¹⁾‖_{L²} > 0. The condition is that the change sits at least ≫ (log t*)² points from the nearest update. When t* = O(N), a distance of order (log N)³ suffices. Remark 2.8 removes this restriction with overlapping test sets.
- **Estimators (Section 3).** Assumption 2.1 requires an almost-sure L² rate O((log r)ᵃ r⁻ᵇ), a bounded sup error, and a polynomially growing Lipschitz constant. Parametric least squares satisfies it with rate n^{-1/2}(log n)^{3/2}. Linear tensor B-splines satisfy it with rate n^{-1/(p+2)}(log n)^{3/(p+2)}. For ReLU networks, the class is constrained to output bound B_out and Lipschitz ≤ n^λ, with depth ≍ log n and N²L ≍ {n/(log n)⁴}^{1−2b*}.
- **Theorem 3.6.** Under compositional structure with low Minkowski intrinsic dimension (following Nagler & Langer 2026), the network least-squares estimator converges almost surely at rate n^{-b*}(log n)^{4b*}, where b* = min s_ij/(2s_ij + d_ij). The authors note that up to logs this matches the i.i.d. rate. They call this result "of independent interest beyond the monitoring application."

## 3. Impact — potential & realized

**Measured.** Nothing. The paper contains no simulation study and no real-data application. All results are asymptotic theorems with proofs in the supplement.

**Claimed theoretical guarantees.**
- Asymptotic control of the probability of at least one false alarm over an unbounded monitoring horizon. This holds for sufficiently small target levels γ, under serial dependence.
- Consistency against any fixed L²-nonzero change in f.
- Detection delay of order (log t*)², which the authors call "rate optimal, up to a log-factor." For comparison, Yu et al. (2023) get roughly log t* for a fixed mean change with independent noise. The authors say the log rate can be recovered for independent data via the DKW inequality. Whether it can be attained under dependence is left open.
- One framework covers linear models, splines and neural networks.

**Potential.** The method is a recipe for wrapping a monitored model in a drift alarm with a nominal false-alarm budget for its whole lifetime. Future directions the authors name include kernel-embedded residuals instead of empirical CDFs, and functional or manifold-valued outputs. In practice, the critical value comes from simulating a non-pivotal Gaussian functional with an estimated covariance kernel. Finite-sample size and power are not studied.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Rigorous lifetime false-alarm control for NN-based drift detection, but untested on data

The useful idea is the test-then-train split. Evaluating one frozen fit on two windows of held-out data cancels the estimator's bias, so the authors do not need the linear representation that has kept regression monitoring confined to parametric models. That makes "use any decent regressor, monitor its residual CDF" defensible. The almost-sure NN rate under physical dependence is a real technical contribution. For a practitioner, the gaps are large. There are no simulations at all. The calibration holds only for "sufficiently small" γ and needs an HAC-estimated kernel plus Monte Carlo of an infinite-horizon Gaussian functional. The theory also assumes stationary inputs, which is exactly what production data often lacks. Expect statisticians in the sequential-monitoring community to build on it. ML teams will want a finite-sample study first before swapping out ADWIN.

### Similar / related work

- [**Sequential Conditional Paired-Sample Testing with Applications to Online Monitoring**](2026-11-19-arxiv-sequential-conditional-paired-sample-testing-monitoring.md) (in this bank). Also gives time-uniform type-I control for model monitoring, but with anytime-valid test martingales instead of a Gaussian-approximated CUSUM.
- [**Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps**](2026-12-01-arxiv-drift-or-immaturity-cohort-maturity-correction.md) (in this bank). Shows that ADWIN-style drift detectors break under provisional labels, a failure mode this residual monitor would share if labels arrive late.
- [**TWIN: Two window inspection for online change point detection**](https://arxiv.org/abs/2510.11348) (Bastian & Kutta). The same authors' first-window-vs-last-window scan and weighting ideas, which the paper builds on.

### Jargon buster

- **Concept drift** — a change in E[Y | X], the input–output relationship, as distinct from a change in the distribution of X alone.
- **Open-ended monitoring** — sequential testing with no prespecified end time; the false-alarm guarantee covers the whole, possibly infinite, horizon.
- **Multiscale CUSUM** — a cumulative-sum change statistic computed over all window lengths and weighted so that short and long windows are comparable.
- **Test-then-train** — score each new point with a model trained only on earlier data, then add the point to training at the next update.
- **Physical dependence** — a measure of serial dependence based on how much the current observation changes when an innovation j steps back is replaced by an independent copy.
- **HAC estimator** — a heteroskedasticity- and autocorrelation-consistent (e.g. Newey–West) estimate of a long-run covariance.
