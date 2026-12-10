---
id: arxiv-overlap-measures-data-drift-monitoring
title: "Overlap Measures for Data Drift Monitoring in Production AI Systems: Asymptotic Laws and Operational Application"
source: "arXiv (stat.ME)"
url: "https://arxiv.org/abs/2612.14100"
published: "2026-12"
added: "2026-12-10"
category: statistical-modeling
tags: [data-drift, model-monitoring, matusita-affinity, hellinger-distance, kl-overlap, chi-square-calibration, population-stability-index, effect-size, benjamini-hochberg, categorical-features]
novelty: 2
sourced_via: "full-text fetch"
---

# Overlap Measures for Data Drift Monitoring in Production AI Systems: Asymptotic Laws and Operational Application

**Source:** [arXiv (stat.ME)](https://arxiv.org/abs/2612.14100) · Published 2026-12 · Added 2026-12-10
**Category:** Statistical Modeling · **Tags:** `data-drift`, `model-monitoring`, `matusita-affinity`, `hellinger-distance`, `kl-overlap`, `chi-square-calibration`, `population-stability-index`, `effect-size`, `benjamini-hochberg`, `categorical-features`

## TL;DR

Amadou Diadie Ba (LERSTAD, Gaston Berger University, Senegal) gives asymptotic theory for two bounded, symmetric *overlap* measures for drift in a categorical feature: Matusita's affinity (the Bhattacharyya coefficient) and a KL-based overlap. Under no drift, the scaled drift amplitude of each converges to χ²(r−1), e.g. 8m(1 − ρ) → χ²(r−1) in the one-sample case. That turns a bounded effect size into a calibrated alarm, and the paper adds Z-statistics, power, minimum detectable effects, a per-category drift breakdown and Benjamini-Hochberg control. The contribution is theoretical. It is illustrated on a **simulated** automobile-insurance portfolio and on two **public Ifop polling waves** (May vs August 2026, n = 1,508 / m = 1,598). In the polling case the drift is marginal: p ≈ 0.05, detected at 10% but not at 5%. No production AI system data is used.

## 1. Business context

- **The problem.** Production ML inputs drift. The paper's introduction quotes a 2024 survey claiming drift affects about 92% of production ML systems within 18 months, with an average 31.7% accuracy loss if left unaddressed. These figures come from the cited survey, not from this paper. Monitoring has three separate jobs: *detect* a change, *quantify* how big it is, and *localize* which categories moved.
- **Scope is data drift only.** The measures compare the reference input distribution **p** with the production input distribution **q** on a finite set of r categories. Rejecting H0 (q = p) "signals a shift in the inputs, not a degradation of the model's accuracy". Concept drift (P(Y|X)) and prior shift are out of scope. The paper calls data drift monitoring "the cheapest and most reactive early-warning layer".
- **Prior state.** Industry mostly uses the Population Stability Index (PSI) with heuristic cut-offs of 0.10 and 0.25. Yurdakul and Naranjo established PSI's χ²(r−1) null calibration. The author's companion paper (arXiv:2611.19497) extends that calibration to five divergences (KL, JS, Rényi, Tsallis, L²²).
- **The bet.** Divergences are unbounded, asymmetric and "dominated by the single category with the largest ratio", so they suit *detection*. Overlap measures are bounded and symmetric, and no single category can dominate, so they suit *effect-size reporting and localization*. In the paper's phrase: "the divergence tells you if the production has moved, the overlap tells you how much of the population moved and where." The two families are presented as **complementary, not substitutive**.
- The measures are pitched as discrete, multi-category relatives of Pastore & Calcagni's overlapping index η, an effect size used in psychology. The difference is that these come with exact χ² null calibrations.

## 2. Technical details

**Measures and drift amplitude**
- **Matusita affinity:** ρ(p, q) = Σ √(p_j q_j) ∈ [0, 1]. Drift amplitude Δ_ρ = 1 − ρ, which equals the squared Hellinger distance ½ Σ (√p_j − √q_j)².
- **KL-based overlap** (from Dhaker, Ngom & Mbodj): D_J(p, q) = Σ 1 / (1 + (p_j − q_j) log(p_j/q_j)) ∈ (0, r]. Drift amplitude Δ_J = r − D_J, described as a bounded transform of per-category Jeffreys terms.
- Both measures are symmetric, maximal only at p = q, and have Δ ≥ 0 with equality iff p = q. Strict positivity (p_j, q_j > 0) is assumed.
- The paper does not treat the discrete η = Σ min(p_j, q_j) (1 − η = total variation). min(·,·) is not twice differentiable, so the Taylor-expansion template does not apply.

**Part I: asymptotic laws**
- The **SLLN (limsup form)** and the **CLT under H1** are adapted "verbatim" from Ba & Lo (2019) for separable, twice-differentiable functionals. One-sample, reverse-one-sample and two-sample versions are given. In the two-sample case, √(nm / (mV₁ + nV₂)) · (D̂ − D) → N(0, 1).
- **Closed-form variances.** For Matusita, V₁ = V₂ = ¼(1 − ρ²). The KL-overlap variance is Var_p of a gradient term (eq. 14). Both vanish iff p = q, so the CLT is **degenerate under H0** (a 0/0 standardizer). Z-statistics are therefore valid only under H1.
- **New null laws (Theorem 3.5)**, derived through a Wilks-style second-order expansion and Cochran's theorem:
  - Matusita: 8nm/(n+m) · (1 − ρ̂) → χ²(r−1) for two samples; 8m(1 − ρ̂) → χ²(r−1) for one sample with p fixed.
  - KL-overlap: nm/(n+m) · (r − D̂_J) → χ²(r−1); m(r − D̂_J) → χ²(r−1).
  - The author states that the measure-specific variances and these H0 laws are new. Bar-Hen & Daudin and Alodat et al. covered continuous or parametric settings, not the discrete fixed-support case.

**Part II: the four-stage monitoring pipeline**
1. **Detection under H0.** The *primary* alarm is Wilks' two-sample G-test, or the one-sample G₁ = 2m·KL(q̂‖p). The *parallel* overlap tests reject when T > χ²(r−1, 1−α); for r = 5 that cut-off is 9.488 at α = 0.05. Under local alternatives all of these statistics reduce to the same quadratic form m Σ δ_j²/p_j. They therefore have the same noncentral χ² limit and the same Pitman efficiency, and the paper says "none is statistically superior". Both are kept for operational reasons. G is the "trigger". The overlap test is the "report", because it attaches a p-value to the bounded amplitude a dashboard shows and supports the per-category breakdown. A disagreement between the two flags a regime where the χ² approximation is fragile.
2. **Quantification under H1.** Plug-in variances give Z_c ≈ N(SNR, 1) with SNR = Δ/SE. Power is Φ(SNR − z) + Φ(−SNR − z). The alert threshold τ = z_{1−α/2} · SE is a minimum detectable effect, detected with power ≈ ½. The paper also gives a sample-size rule m ≥ (z_{1−α/2} + z_β)² V / Δ², and Wald CIs for Δ.
3. **Localization under H1.** Per-category contributions sum exactly to Δ: c_j^ρ = ½(√p_j − √q_j)², and c_j^J = 1 − 1/g_j. Shares are s_j = c_j / Δ. The **drift position** J* is the set of categories with s_j > γ, default γ = 2/r ("twice the share" under perfectly diffuse drift). The paper says this is "a descriptive decision rule... not a confirmatory test". Its suggested reading: concentrated drift → retrain on those segments; diffuse drift (s_j ≈ 1/r) → refresh the reference.
4. **Multiplicity.** Benjamini-Hochberg on the calibrated p-values across K features, with Benjamini-Yekutieli under unknown dependence. The paper recommends reporting both the raw p-value (magnitude) and the BH shortlist (decision).

**Validation (Monte Carlo, Appendix A.5–A.6)**
- **Size check:** r = 5, n = m = 1,000, uniform p, B = 10,000 replicates. Empirical size was Matusita 0.051, KL-overlap 0.049 and G-test 0.050, all inside the Monte Carlo 95% band [0.0457, 0.0543].
- **CLT check under H1:** one-sample, r = 6, m = 5,000, B = 3,000. Standardized Z had mean 0.0021 / −0.0009 and SD 0.9973 / 1.0031, with KS p-values 0.62 / 0.47 against N(0, 1).

**Worked example 1: automobile insurance (simulated).** The paper states the "numerical values mimic realistic sector data; they are not tied to a specific institution."
- Setup: r = 5 claim types. Reference p = (0.08, 0.55, 0.12, 0.10, 0.15) and production q = (0.09, 0.46, 0.17, 0.08, 0.20) for bodily injury, property damage, theft, glass and third-party liability. Δ_ρ = 0.0067 and Δ_J = 0.0527.
- **One-sample, m = 3,000.** The detection boundary is Δ̂_ρ > 0.000395. Z = 6.38 (ρ) and 6.43 (J), power ≈ 1. 95% CIs: [0.0046, 0.0088] and [0.0366, 0.0688]. Sample size for 80% power: 585 (ρ) and 570 (J).
- **Two-sample, n = m = 2,000.** Z = 3.66 and 3.71, power 0.96. About 1,170 / 1,140 per sample are needed for 80% power. The one-sample setup is preferred when the reference is stable, because it "does not pay the price of estimating the reference distribution".
- **Localization.** Theft carries 41.8% of Δ_ρ and 48.8% of Δ_J. Property damage carries 28.4% / 24.7%, and third-party liability 21.6% / 19.2%. KL-overlap weights the relative rise in a small category more heavily; the paper describes this as Hellinger vs Jeffreys geometry.
- **Multiplicity.** BH over K = 8 regions in simulation (3 drifting, 5 stable, B = 1,000): empirical FDR 0.021 and power 0.91.
- **No-drift control.** Q1 vs Q2 of the same year (m = 3,000 each): T = 2.4 (ρ) and 3.0 (J), p = 0.66 / 0.55, so no alarm fires.

**Worked example 2: Ifop voting intentions (public data, deliberately outside AI)**
- Data: first-round voting intention for the 2027 French presidential election from the Ifop-Fiducial waves of May 2026 (n = 1,508) and August 2026 (m = 1,598), with r = 11 blocs. The RN bloc pools Bardella (May) and Le Pen (August). Δ_ρ = 0.0029 and Δ_J = 0.0234.
- **Calibrated test.** T = 18.00 (ρ) and 18.16 (J) against a critical value of 18.307. That gives p = 0.055 / 0.052, so the drift is detected at 10% but not at 5%. The H1 Z-statistics (2.10 / 2.15) marginally exceed 1.96. The paper treats the χ² test as primary and calls the disagreement "a finite-sample effect" at the boundary.
- **Power.** 0.56 / 0.57. About 2,700 respondents per wave would be needed for 80% power.
- **Localization.** LFI (+3 pts) carries 26.5% and LR (−2 pts) 24.4%. With γ = 2/11 the drift position is {LFI, LR} under both measures (combined share 50.9% / 50.8%). The paper calls this "a composition effect, not a uniform swing".
- **Multiplicity.** Simulated BH across K = 5 blocs at α = 0.10: FDR 0.048, power 0.72 / 0.71.
- **Heuristic contrast.** A fixed 0.01 cut-off would flag the KL amplitude but miss the Matusita one, which the paper argues shows that fixed thresholds are arbitrary across measures.
- **Stated caveats.** The χ² law covers sampling only, "not for house effects, turnout or non-response". Part of the RN movement is a change of candidate.

## 3. Impact — potential & realized

**Realized (reported by the source).**
- The results are theorems plus Monte Carlo checks: null size within MC noise at n = m = 1,000, r = 5, and the H1 CLT holding at m = 5,000.
- The worked examples are illustrations, not an evaluation. The insurance data are simulated. The polling data are real public survey tables but come from outside AI. There is no comparison with PSI or other drift detectors on real production data or on public drift benchmarks; the paper lists that comparison as future work.
- **Internal inconsistencies worth knowing about.** The summary Table 2 reports values for Example 5.2 of T = 49.03, p = 4.0×10⁻⁷ (ρ) and T = 39.96, p = 1.7×10⁻⁵ (J), marked "reject H0". These contradict Section 5.2.4 (T = 18.00 / 18.16, p = 0.055 / 0.052, not rejected at 5%). Table 2's one-sample insurance values (165.6 / 115.2) also differ from the text (160.8 / 158.1). The text's amplitudes reproduce from the stated distributions (Δ_ρ ≈ 0.00668 and Δ_J ≈ 0.0527 for insurance; ≈ 0.00294 and ≈ 0.0234 for Ifop). Section 5.2.9 also quotes p = 0.051 for Matusita, against 0.055 in Section 5.2.4.

**Potential.**
- For categorical features, a monitor could show a bounded drift amplitude with a calibrated p-value, a CI, a minimum detectable effect and a ranked list of categories driving the change, all from one formula set.
- The sample-size rules let teams size monitoring windows. The Ifop case is a worked example of "this window is too small to detect a 3-point move".
- The paper's own limitations: finite discrete supports only (a continuous extension via mid-CDF is suggested), no sequential/martingale analysis yet, and data drift only (no concept drift or label shift).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 2/5 — Careful packaging of classical goodness-of-fit theory as a drift-report kit, with sloppy numbers

The paper's own Remark 4.4 holds the key point: under local alternatives, both overlap statistics are asymptotically the same as Pearson/G. 8m(1 − ρ̂) is 4m·Σ(√q̂ − √p)², essentially the Freeman-Tukey/Hellinger statistic from the Cressie-Read power-divergence family, and its χ²(r−1) limit is textbook material. The KL-overlap null law is the same quadratic form with a different constant. So the "new" null laws are real but small. What practitioners actually get is a reporting discipline:
- show a bounded amplitude next to the alarm;
- attach a minimum detectable effect and a power figure to each window;
- decompose the amplitude exactly into per-category shares.

That is sensible, and better than PSI's 0.1/0.25 folklore. But the same trio is easy to build from Hellinger distance plus a chi-square test today.

The evidence is thin for a paper titled "production AI systems". There is no AI data. The insurance example is simulated, and the one real dataset is two polling waves. The summary table contradicts the main text on whether the Ifop drift is rejected (p = 4×10⁻⁷ vs p = 0.055). That shakes confidence even though the text's numbers check out.

Practical cautions:
- The method is fixed-n, so re-running it every day without sequential correction inflates false alarms. The in-bank anytime-valid monitors address exactly this.
- With millions of production rows, every amplitude will be "significant". Then the bounded effect size and a domain-chosen materiality bar do all the work, and the paper says as much ("the practitioner says whether the drift is benign").

Likely copiers: model-risk and credit teams who must replace PSI heuristics with something defensible in a governance log.

### Similar / related work

- [**Asymptotic Divergence-Based Monitoring for Data Drift in Production AI Systems: A Discrete Case Approach**](https://arxiv.org/abs/2611.19497): the author's companion paper, which applies the same χ²-calibration, Z-statistic and per-category pipeline to five divergences (KL, JS, Rényi, Tsallis, L²²). This paper positions overlaps as its complement.
- [**Which Loans, Not How Many: Exactly Level-Invariant, Anytime-Valid Monitoring of Deployed Risk Models**](2026-11-24-arxiv-level-invariant-anytime-valid-risk-model-monitoring.md) (in this bank): anytime-valid e-process monitors for deployed risk models, evaluated on real Freddie Mac loan data. It also explicitly targets PSI/AUC false alarms, but it is sequential where this paper uses a fixed window.
- [**Sequential monitoring of concept drift with neural networks**](2026-12-02-arxiv-sequential-monitoring-concept-drift-neural-networks.md) (in this bank): a theory-only paper (no simulations or real data) on open-ended CUSUM monitoring of *concept* drift via model residuals. It covers the P(Y|X) layer this paper leaves out.
- [**Drift or Immaturity? Correcting for Maturity Matters, Learning a Young Cohort's Own Timing Rarely Helps**](2026-12-01-arxiv-drift-or-immaturity-cohort-maturity-correction.md) (in this bank): proofs plus experiments on 11.4M records showing that apparent drift in recent cohorts can be label immaturity. It is a reminder that a calibrated alarm still needs the right reference.

### Jargon buster

- **Matusita affinity / Bhattacharyya coefficient**: Σ √(p_j q_j), the overlap between two distributions. It is 1 when they are identical, and 1 minus it is the squared Hellinger distance.
- **Population Stability Index (PSI)**: the industry-standard drift score, a symmetrized KL divergence over binned features. It is usually read against fixed 0.1/0.25 cut-offs.
- **χ²(r−1) calibration**: the result that, with no drift, a suitably scaled statistic follows a chi-square distribution with (categories − 1) degrees of freedom. This turns a raw score into a p-value and an exact alarm threshold.
- **Minimum detectable effect (alert threshold τ)**: the smallest drift amplitude a test at level α detects with about 50% power for a given window size. Larger windows shrink it.
- **Drift position**: the paper's shortlist of categories whose share of the total drift amplitude exceeds 2/r. It is a descriptive prioritisation, not a per-category significance test.
