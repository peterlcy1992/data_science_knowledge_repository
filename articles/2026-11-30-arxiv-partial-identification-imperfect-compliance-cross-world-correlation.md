---
id: arxiv-partial-identification-imperfect-compliance-cross-world-correlation
title: "Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction"
source: "Tian et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.32615"
published: "2026-11"
added: "2026-11-30"
category: experimentation-causal
tags: [instrumental-variables, noncompliance, partial-identification, sharp-bounds, late, balke-pearl, monotonicity, defiers, principal-strata, sensitivity-analysis, wald-ratio, breakdown-point, encouragement-design]
novelty: 3
sourced_via: "full-text fetch"
---

# Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction

**Source:** [Tian et al. (arXiv stat.ME)](https://arxiv.org/abs/2611.32615) · Published 2026-11 · Added 2026-11-30
**Category:** Experimentation & Causal Inference · **Tags:** `instrumental-variables`, `noncompliance`, `partial-identification`, `sharp-bounds`, `late`, `balke-pearl`, `monotonicity`, `defiers`, `principal-strata`, `sensitivity-analysis`, `wald-ratio`, `breakdown-point`, `encouragement-design`

## TL;DR

In a randomized experiment with imperfect compliance, the correlation ρ between a unit's treatment status under assignment and under control is never observed. But once you fix it, it pins down the shares of compliers, defiers, always-takers and never-takers; "no defiers" (monotonicity) is simply its largest feasible value. Tian, Liu, Liu and Wu give closed-form sharp bounds on the ATE and LATE at each ρ, and over ranges of ρ. Their headline result: capping ρ below a computable threshold can tighten the classic Balke–Pearl ATE bounds even while defiers remain possible, which monotonicity itself cannot do. They also derive a breakdown point below which the Wald (IV) ratio leaves the LATE identified set. Four trials illustrate it; in the IMPROVE aneurysm trial a ρ restriction narrows the LATE interval by 43%.

## 1. Business context

**The setting.** Binary random assignment Z (an offer, an encouragement letter, an assigned arm), binary treatment actually taken T, binary outcome Y. Only the assignment is randomized. The standard toolkit has two poles:
- **Random assignment + exclusion restriction only.** The ATE is only partially identified: the Balke–Pearl (1997) bounds, which are sharp, are often wide.
- **Add monotonicity (no defiers).** The LATE (the effect among compliers) is point identified by the Wald ratio ΔY/ΔT. But monotonicity does *not* tighten the Balke–Pearl ATE bounds (Balke & Pearl 1997; Bai et al. 2026).

Monotonicity can be doubtful. The paper's example: college proximity may lower the opportunity cost of attending college but also change enrollment costs, and such competing mechanisms "may generate all four principal strata". Existing relaxations use the defier share as a sensitivity parameter (Huber 2014; Noack 2021; Swanson & Hernán 2018; Yap 2025). This paper proposes a different single knob and asks what it buys for both the ATE and the LATE at once.

**The knob.** ρ = Corr(T(0), T(1)), the "cross-world" correlation between the two potential treatment statuses (terminology borrowed from Bodik et al. 2026). The authors argue experts can often say something about it, at least its sign: in a physician-recommendation study, patients with better access or stronger adherence are more likely to take treatment under either assignment, so ρ is plausibly positive.

## 2. Technical details

- **Assumptions.** SUTVA, exclusion restriction (Assumption 1), random assignment with 0 < Pr(Z=1) < 1 (Assumption 2), and a relevance condition ΔT = λ₁ − λ₀ > 0 (relabel Z otherwise). Monotonicity (Assumption 3) is *not* imposed; the new restriction is Assumption 4: ρ ∈ [ρ_l, ρ_u].
- **ρ fixes the strata.** With λ_z = Pr(T=1 | Z=z) and γ = √(λ₀(1−λ₀)λ₁(1−λ₁)), each feasible ρ gives π_n = (1−λ₀)(1−λ₁) + ργ, π_c = (1−λ₀)λ₁ − ργ, π_d = λ₀(1−λ₁) − ργ, π_a = λ₀λ₁ + ργ.
- **Feasible range (Fréchet–Hoeffding).** ρ lives in [L_ρ, U_ρ], not [−1, 1]. Proposition 1: monotonicity holds iff ρ = U_ρ, since that is exactly where π_d = 0. L_ρ corresponds to no never-takers or no always-takers.
- **ATE bounds at fixed ρ (Theorem 1).** Closed form: a max of nine terms and a min of nine terms in the cell probabilities p_{yt|z}. Four terms do not depend on ρ; five depend on it only through π_d(ρ). Since π_d falls as ρ rises, the lower bound falls and the upper bound rises with ρ, so **smaller ρ means narrower ATE bounds**. The intuition: lower ρ means fewer always-/never-takers, whose one potential outcome is never observed, and more compliers/defiers, whose outcomes inform both arms.
- **ATE over a range (Corollary 1).** Because of this monotonicity in ρ, the sharp set over [ρ_l, ρ_u] is just the fixed-ρ set at ρ_u. Plugging in ρ = U_ρ recovers Balke–Pearl, so Balke–Pearl is the outer bound over all ρ.
- **LATE bounds at fixed ρ (Theorem 2).** Also closed form, with the complier share π_c(ρ) = ΔT + π_d(ρ) as denominator. At ρ = U_ρ they collapse to the Wald ratio. For any ρ, an outer bound is (ΔY − π_d)/(ΔT + π_d) ≤ LATE ≤ (ΔY + π_d)/(ΔT + π_d), so the LATE has the sign of ΔY whenever π_d(ρ) < |ΔY|.
- **LATE bounds are not monotone in ρ (Remark 1).** Writing each term as affine in v = 1/π_c, the lower bound can fall then rise (never rise then fall), and the upper bound can rise then fall. Identified sets at different ρ need not be nested. Over a range, the bounds come from minimizing/maximizing over ρ.
- **Point identification of the LATE (Theorem 3, Corollaries 2–3).** At any feasible ρ, the complier mean μ_{1,c} is point identified iff (i) one of p_{01|0}, p_{11|0}, p_{01|1}, p_{11|1} is zero, or (ii) π_a(ρ) = 0, or (iii) π_d(ρ) equals max{0, p_{01|0} − p_{01|1}, p_{11|0} − p_{11|1}}. The LATE is point identified iff both complier means are. The Wald-under-monotonicity result is a special case. Condition (i) does not depend on ρ and can be checked in data; closed-form values are given.
- **Monotonicity compatibility (Lemma 1, Kitagawa 2015).** The data are compatible with monotonicity iff p_{00|0} ≥ p_{00|1}, p_{10|0} ≥ p_{10|1}, p_{01|1} ≥ p_{01|0}, p_{11|1} ≥ p_{11|0}. The threshold comparisons below are only defined when these hold.
- **Threshold for beating Balke–Pearl (Proposition 2).** The ATE set is strictly inside Balke–Pearl iff ρ < ρ̄_τ = U_ρ − d_τ/γ, with d_τ = min{p_{00|1}, p_{01|0}, p_{10|1}, p_{11|0}}. Equivalently, the defier share must exceed d_τ.
- **Wald breakdown point (Proposition 3).** The Wald ratio w leaves the sharp LATE set iff ρ < ρ̄_τc = U_ρ − d_τc/γ, where d_τc (an explicit min of six terms in λ's, cell probabilities and w) is the largest defier share consistent with w.
- **Ordering (Proposition 4).** ρ̄_τc ≤ ρ̄_τ always, with a lower bound on the gap; strict when d_τ > 0 and |w| < 1. This gives three regimes as ρ is restricted further: (1) above ρ̄_τ, no ATE gain and Wald still valid; (2) between the two, a tighter ATE and Wald still valid; (3) below ρ̄_τc, a tighter ATE and the Wald ratio is ruled out.

## 3. Impact — potential & realized

**Measured — four empirical illustrations** (all binary Z/T/Y, analysed under Assumptions 1–2; a three-step workflow: check ΔT and monotonicity compatibility and compute thresholds; baseline bounds and Wald; bounds over a ρ grid).
- **FLU (Hirano et al. 2000), 2,861 patients, randomized encouragement letters to physicians.** Vaccination 30.77% vs 18.93% (ΔT = 0.118); hospitalization 7.81% vs 9.29%. Feasible ρ ∈ [−0.322, 0.725]. The empirical probabilities fail the monotonicity compatibility condition, so the thresholds are not computed. Baseline ATE [−0.239, 0.642], LATE [−0.406, 0.049]; the Wald ratio is −0.125. The LATE upper bound crosses zero at ρ = 0.643, so the LATE is strictly negative (protective) for ρ above that. ATE width ranges from 0.560 at L_ρ to the Balke–Pearl 0.881.
- **IMPROVE trial, 501 patients, endovascular strategy vs open repair, 30-day survival.** Endovascular repair 57.53% vs 13.22% (ΔT = 0.443). ρ ∈ [−0.454, 0.335]; ρ̄_τ = 0.138; the breakdown point equals L_ρ, so the Wald ratio (0.079) stays in the LATE set at every feasible ρ. Baseline ATE [−0.260, 0.297]; LATE [0.004, 0.248]. Restricting ρ to [0.138, 0.335] leaves the ATE at Balke–Pearl but narrows the LATE to [0.005, 0.143], a 43.11% width reduction.
- **Beam (2016) job-fair encouragement, rural Philippines, 220 participants.** Attendance 48.05% vs 16.08% (ΔT = 0.320). ρ ∈ [−0.421, 0.455]; ρ̄_τ = 0.417; ρ̄_τc = 0.281. Baseline ATE [−0.188, 0.493], LATE [−0.080, 0.236]; Wald 0.2188. All three regimes appear: for ρ < 0.281 both bounds tighten and the Wald estimate exceeds the LATE upper bound; for 0.281–0.417 the ATE tightens and Wald is retained; above 0.417 there is no ATE gain.
- **Head et al. (2002), 116 women with severe preeclampsia, epidural vs IV analgesia, cesarean delivery.** Epidural receipt 53/56 vs 2/60 (ΔT = 0.913). ρ ∈ [−0.781, 0.044]; both thresholds equal U_ρ. Baseline ATE [0.029, 0.112], LATE [0.065, 0.069]; Wald 0.068. The ATE interval is strictly inside Balke–Pearl at every ρ < U_ρ (width 0.020 at L_ρ, 0.087 at U_ρ). Because p̂_{11|0} = p̂_{10|1} = 0, the LATE is point identified at every fixed ρ, as ΔY/(ΔT + π_d(ρ)). It rises to the Wald ratio only at U_ρ, so Wald lies outside the identified set for every ρ < U_ρ.

**What the paper does not do.** It is an identification paper. The applications plug in sample proportions; no confidence intervals, sampling uncertainty or simulations for the bounds or thresholds appear in the text. The monotonicity-compatibility check is likewise applied to point estimates. Everything is for binary assignment, treatment and outcome; the authors list multivalued assignments and treatments as future work.

**Potential.** A one-parameter sensitivity analysis that runs from "anything goes" (Balke–Pearl) to monotonicity (Wald), with closed forms and two reportable thresholds: how many defiers are needed before the ATE bound improves, and before the IV estimate becomes inconsistent with the data.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean reparameterization of the defier-share sensitivity idea, with one memorable twist: allowing defiers can buy a tighter ATE than assuming them away

Using the defier share as a sensitivity parameter is established (Noack, Yap, Huber); since π_d is a linear function of ρ given the marginals, ρ is largely a relabeling of that knob. The bounds are linear-programming bounds in the Balke–Pearl tradition, delivered in closed form. What is genuinely useful is the joint view of ATE and LATE. Restricting ρ *below* the monotonicity endpoint shrinks the share of always-/never-takers, which is why the ATE tightens. The same restriction can also exclude the Wald ratio, and the ordering ρ̄_τc ≤ ρ̄_τ says which happens first. The non-monotone, non-nested LATE bounds are a trap worth knowing: "a looser assumption gives a wider interval" is false here.

The weak spot is interpretability. Asking an expert for a range on the Pearson correlation of two binary counterfactuals is harder than asking for a defier share; the authors' own motivating examples argue for a *positive* ρ. But by Corollary 1 only the upper endpoint ρ_u moves the ATE set, so a lower restriction like ρ ≥ 0 cannot tighten the ATE bound at all; the gain needs an upper cap on ρ, which is a harder claim to defend. The absence of any inference also limits immediate use. For product experiments with opt-in treatments (an offered feature that users may or may not adopt), the Kitagawa compatibility check and the Wald breakdown point are cheap add-ons to a standard IV readout; that application is my extrapolation, since the paper's examples are medical and development trials.

### Similar / related work

- [**Informative Local Average Treatment Effects Using Propensity Scores**](2026-11-24-arxiv-informative-late-propensity-scores.md) (in this bank) — also about what LATE comparisons mean when complier composition shifts; point identification with propensity scores rather than bounds.
- [**Design-Based Inference for Fuzzy Difference-in-Differences**](2026-11-19-arxiv-design-based-inference-fuzzy-did.md) (in this bank) — imperfect take-up in DiD, where the Wald-DiD estimand picks up contamination from switchers and always-takers; a complementary view of when Wald-type ratios mislead.
- [**From Average Effects to Proportions Benefiting: A Tutorial on ETZ-Powered Counterfactual Individual Benefit Analysis**](2026-11-02-arxiv-etz-counterfactual-individual-benefit-proportion-benefiting.md) (in this bank) — another case where the unidentified dependence between potential quantities drives the answer, there for potential outcomes rather than potential treatments.
- [**Sensitivity of LATE estimates to violations of the monotonicity assumption**](https://arxiv.org/abs/2106.06421) — Noack (2021): the defier-share sensitivity approach this paper reparameterizes and extends to ATE bounds.
- [**Robust identification in randomized experiments with noncompliance**](https://arxiv.org/abs/2408.03530) — Kédagni, Wu & Cui (2024): LATE bounds with all four strata allowed, with intersection-bound inference.
- [**Sensitivity analysis for instrumental variables under joint relaxations of monotonicity and independence**](https://arxiv.org/abs/2603.25529) — Picchetti (2026): ATE/LATE bounds relaxing monotonicity and random assignment together, with estimation and inference.
- [**Cross-world assumption and refining prediction intervals for individual treatment effects**](https://arxiv.org/abs/2507.12581) — Bodik, Huang & Yu: the source of the "cross-world" terminology.

### Jargon buster

- **Principal strata** — groups defined by how a unit would respond to assignment: always-takers, never-takers, compliers (take treatment only if assigned), defiers (only if not assigned).
- **Cross-world correlation ρ** — correlation between T(0) and T(1), the treatment a unit would take under each assignment; never observable because each unit gets only one assignment.
- **Monotonicity** — the assumption that no one is a defier; here it is exactly the top of ρ's feasible range.
- **Balke–Pearl bounds** — the sharp ATE bounds in the binary IV model using only random assignment and exclusion.
- **Exclusion restriction** — assignment affects the outcome only through the treatment actually taken.
- **Wald ratio** — intention-to-treat effect on the outcome divided by that on take-up; equals the LATE under monotonicity.
- **Sharp bounds** — the tightest bounds consistent with the data and assumptions; every value inside is achievable.
- **Breakdown point ρ̄_τc** — the correlation below which the Wald ratio is no longer a possible value of the LATE.
