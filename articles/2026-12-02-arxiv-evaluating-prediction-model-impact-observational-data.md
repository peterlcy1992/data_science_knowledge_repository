---
id: arxiv-evaluating-prediction-model-impact-observational-data
title: "Evaluating Prediction Model Impact Using Observational Data: Clarifying the Implementation Pathway Before Estimation"
source: "Yang et al. (arXiv stat.ME)"
url: "https://arxiv.org/abs/2611.38879"
published: "2026-11"
added: "2026-12-02"
category: experimentation-causal
tags: [prediction-model-impact, estimands, target-trial-emulation, implementation-strategies, adherence, treatment-execution, observational-data, clinical-prediction-models, decision-support]
novelty: 3
sourced_via: "full-text fetch"
---

# Evaluating Prediction Model Impact Using Observational Data: Clarifying the Implementation Pathway Before Estimation

**Source:** [Yang et al. (arXiv stat.ME)](https://arxiv.org/abs/2611.38879) · Published 2026-11 · Added 2026-12-02
**Category:** Experimentation & Causal Inference · **Tags:** `prediction-model-impact`, `estimands`, `target-trial-emulation`, `implementation-strategies`, `adherence`, `treatment-execution`, `observational-data`, `clinical-prediction-models`, `decision-support`

## TL;DR

"Model-guided care versus usual care" is not a well-defined estimand. Clinicians may modify a model's recommendation, and the treatment they intend may not be delivered. This conceptual paper from Peking University and Maastricht breaks implementation into three steps: model use (M), then the clinician's intended decision (D), then treatment received (A). It defines five target strategies (no-model care plus a 2×2 of strict adherence vs clinician modification and full vs constrained execution), six discrete contrasts, and a continuous "implementation value surface" V(α, β). It also sorts observational data into three scenarios by whether the model was implemented and whether individual-level model use was recorded. There is no data and no estimator. The point is to fix what is being compared before anyone picks a method.

## 1. Business context

Good discrimination and calibration do not show that using a model improves outcomes. Impact depends on whether predictions change decisions and whether those decisions are carried out. Randomized impact studies "may be costly or infeasible", so teams turn to observational data and target trial emulation. A prediction model adds a problem that an ordinary treatment does not have: individual-level model use often goes unrecorded, and even when it is recorded it does not say how the clinician responded. The same model and threshold can therefore produce different outcomes under different workflows. Matching a recommendation rebuilt after the fact against the treatment actually given does not show that the model influenced anyone.

The same structure appears outside medicine. Any score-plus-threshold system that a human reviews and an operation then executes has it: fraud queues, credit decisioning, sales next-best-action, churn-save offers. "We deployed the model and the metric moved" mixes up three different things: whether the score was looked at, whether the reviewer overrode it, and whether the action actually happened.

## 2. Technical details

- **Variables.** Target population Ω; model use M ∈ {0,1} (the recommendation entered decision making, as distinct from the model merely being *available*); fixed prediction p̂ and recommendation R = I(p̂ ≥ τ); intended decision D; treatment received A; outcome Y; covariates C (implementation) and C′ (outcome), which may overlap. The treatment is binary.
- **Sequential mechanisms.** D ~ f_D^(0)(·|C) if M=0, and f_D^(1)(·|R, C) if M=1. Then A ~ f_A(·|D, C), with resources, institutional rules and patient preference affecting delivery, and Y ~ f_Y(·|A, C′). Effects are assumed to run through treatment received only. f_A does not depend directly on M, and system-level pathways are left to extensions.
- **Key identifiability caution.** A ≠ R cannot tell clinician modification apart from non-execution. A = R does not mean the recommendation was followed, because the clinician may have picked the same treatment independently. Adherence concerns D, not A.
- **Population rates.** Utilization π_M = P(M=1), adherence α = P(D=R | M=1), execution β = P(A=D). These marginal rates do *not* define a strategy. The same α can come from overrides concentrated among high-risk or among low-risk patients.
- **Five target strategies.** g0 no-model care (keeps f_A, so it does not imply full execution, and it equals usual care only if usual care excludes model input). g1 strict: D=R, A=D. g2 clinician-modified: D ~ f_D^(1), A=D. g3 strict with execution constraints: D=R, A ~ f_A. g4 modification plus constraints. g1 and g2 are idealized full-execution benchmarks. The strategies are explicitly not ranked by desirability, since modification can correct bad recommendations.
- **Estimands.** Implementation value V(g) = E_Ω[Y^g]. Contrasts are Δ(g_a, g_b) = V(g_a) − V(g_b). Six are prespecified: g1−g0 and g4−g0 against no-model care; g2−g1 and g4−g3 isolate clinician modification; g3−g1 and g4−g2 isolate execution constraints. A factorial interaction is [V(g4)−V(g3)] − [V(g2)−V(g1)]. The authors warn that V(g1)−V(g0) should *not* be read as the effect of model guidance with execution held fixed, because it changes all three components.
- **Value surface.** For a prespecified family of patient-level mechanisms g_{α,β} with M=1, V(α, β) gives local sensitivities ∂V/∂α and ∂V/∂β (neither has a universally favourable sign), a break-even contour V(α, β) = V(g0), and the mixed derivative ∂²V/∂α∂β as an interaction. g0 sits outside the surface, so the break-even contour is not a "zero adherence" contour.
- **Worked example (supplement, illustrative numbers).** Take two equal subgroups with R=1 and β=1. Adherence is 0.9/0.5 in H/L under g(a) and 0.5/0.9 under g(b), so both give α=0.7. The treatment effect on an adverse outcome is −0.20 in H and 0 in L. Then V(g(a)) − V(g(b)) = −0.04, even though the marginal rates are identical. A symmetric stochastic family gives P(A=R) = αβ + (1−α)(1−β), which shows concordance ≠ adherence.
- **Three observational scenarios.** I: model not implemented (M structurally 0, so f_D^(1) is never observed, and g2/g4 need external evidence or assumptions). II: implemented with M recorded (pathways can be told apart, but D must also be recorded to separate modification from execution). III: implemented, M unrecorded (a possibly unlabeled mixture of model-informed and no-model care). In all three, p̂ and R can be reconstructed, D is often not recorded separately, and A and Y are typically recorded.

## 3. Impact — potential & realized

**Measured.** Nothing. The paper is purely conceptual: no data, no simulation, no estimator. The only numbers are the illustrative −0.04 contrast in the supplement.

**Claimed / potential.**
- A shared vocabulary for "the questions that prediction model impact studies actually address", which applies "regardless of whether the eventual evaluation is randomized or observational".
- Practical recording advice: log model use, intended decisions, treatment delivery and reasons for deviation, so that "failed to influence the decision" can be told apart from "decision not delivered".
- Future work suggested by the authors: a decision curve for each of the four model-guided strategies against usual care, to see whether modification or incomplete execution shifts the threshold range where the model offers net benefit.
- Stated limits: individual-level, treatment-mediated effects only. It does not cover system-level workflow changes, repeated predictions, multiple treatments, partial uptake or changing thresholds. The scenarios "do not establish identifiability or specify estimators". External mechanisms also need transportability assumptions.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean estimand checklist for "did the model help?", not new causal machinery

Each piece is familiar: target trial emulation, compound treatments, and the compliance/ITT logic of noncompliance. The value is in assembling them for a deployed score with a human in the loop, especially the separation of *intended* decision from *received* treatment and the insistence that marginal adherence rates do not define a policy. For industry data scientists the most useful takeaways are the logging recommendation (record M and D, not only A) and the warning that "recommendation matched action" is not evidence of model influence. Both are often violated when teams claim impact for a deployed decision-support model. There is no identification result or worked dataset, so it is a framing paper you would cite when designing an evaluation, not a method you would run.

### Similar / related work

- [**One Curve, Different Weights: AUC, the Brier Score, Decision-Weighted AUC, and the Policy Youden Index**](2026-11-12-arxiv-auc-brier-decision-weighted-auc-policy-youden-index.md) (in this bank). Also argues that models should be judged by the decision policy they feed, but at the metric level. This paper adds that the policy itself depends on human adherence and execution.
- [**Partial Identification under Imperfect Compliance via Cross-World Correlation Restriction**](2026-11-30-arxiv-partial-identification-imperfect-compliance-cross-world-correlation.md) (in this bank). Bounds effects when assigned and received treatment differ in a randomized trial. This is the sort of identification work this framework leaves for later.
- **Using Big Data to Emulate a Target Trial When a Randomized Trial Is Not Available** (Hernán & Robins, Am J Epidemiol 2016). The target-trial-emulation approach the authors expect these strategies to feed into.

### Jargon buster

- **Implementation strategy** — a complete rule for whether the model is consulted, how the clinician turns its output into an intended decision, and how that decision becomes treatment received.
- **Adherence (α) vs concordance** — adherence is the share of model users whose *intended* decision matches the recommendation. Concordance compares the treatment actually received with the recommendation and mixes in execution failures.
- **Execution gap** — the intended treatment differs from what was actually delivered (because of resources, policy or patient refusal).
- **Implementation value surface** — expected outcome as a function of adherence and execution rates, defined only within a stated family of patient-level mechanisms.
- **Break-even contour** — the adherence–execution combinations whose expected outcome equals that of no-model care.
- **Target trial emulation** — designing an observational analysis to mimic the protocol of a hypothetical randomized trial.
