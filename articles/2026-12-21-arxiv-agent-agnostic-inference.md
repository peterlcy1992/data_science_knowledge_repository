---
id: arxiv-agent-agnostic-inference
title: "Agent-Agnostic Inference"
source: "arXiv (stat.ME) — Wang, Huang, Guo & Heng"
url: "https://arxiv.org/abs/2612.30056"
published: "2026-12"
added: "2026-12-21"
category: experimentation-causal
tags: [agentic-data-analysis, llm-agents, randomization-test, fisher-sharp-null, type-i-error-control, exchangeability, design-based-inference, sequential-testing, p-hacking, hallucination, randomized-clinical-trial, conditional-independence-testing]
novelty: 4
sourced_via: "full-text fetch"
---

# Agent-Agnostic Inference

**Source:** [arXiv (stat.ME) — Wang, Huang, Guo & Heng](https://arxiv.org/abs/2612.30056) · Published 2026-12 · Added 2026-12-21
**Category:** Experimentation & Causal Inference · **Tags:** `agentic-data-analysis`, `llm-agents`, `randomization-test`, `fisher-sharp-null`, `type-i-error-control`, `exchangeability`, `design-based-inference`, `sequential-testing`, `p-hacking`, `hallucination`, `randomized-clinical-trial`, `conditional-independence-testing`

## TL;DR

When an LLM agent analyses a randomized experiment, its reported p-value can't be taken at face value: it may pick specifications, make errors or hallucinate. The authors' **agentic randomization test** reruns the *entire* agent investigation, with the same agent, prompt and scoring rule, under fresh treatment assignments drawn from the experimental design. It then ranks the observed report's score among the rerun scores. This gives finite-sample Type I error control for Fisher's sharp null "even if the agent pursues a different hypothesis in every run, never tests the target null, conducts invalid statistical analyses, or hallucinates its findings." The empirical study uses a Qwen3-32B ReAct agent and a 6,030-patient acute-kidney-injury trial held under the null. There, 10.6% of agent-reported p-values fell below 0.05, but 25 agentic randomization tests (39 reassignments each) rejected at a 4% rate.

## 1. Business context

- **Agents now do the analysis.** LLM agents increasingly choose hypotheses and methods, write and run code, and report conclusions. The authors expect lower cost to "encourage wider adoption, particularly among researchers with limited access to large interdisciplinary teams."
- **Two challenges (Table 1).** The authors group the problems into two challenges with five sources:
  - *Systematic bias*: (1) design and analysis errors, (2) hallucination (reporting results of analyses never run), and (3) preference-induced bias, where the prompt's implied expectations steer specification choice.
  - *Uncertainty*: (4) data variation, and (5) **within-agent variation**, where the same agent, data and prompt follow different analytical paths across runs. The authors liken this to the "nonstandard errors" seen among human analysts. A single fitted model's standard error leaves it out.
- **Why naïve use fails.** If you reject whenever the agent reports p ≤ α, an agent that runs two analyses with independent uniform null p-values and reports the smaller one rejects with probability 1 − (1 − α)² > α.
- **Prior art and its assumptions.** The paper sets itself against two earlier frameworks:
  - Huang et al. (2025) combine e-values from agent-designed falsification experiments. They need the target null to imply each agent-proposed null, and each e-value to be valid.
  - Gunsilius et al. (2026) correct for selection with subsampling replays. They need i.i.d. units, stability conditions and a correctly implemented, correctly reported test, which rules out hallucination.
  - The authors frame their question as complementary: which hypotheses can be tested with guaranteed Type I error control when the agent's analyses "may be systematically biased and its reports may understate uncertainty"?

## 2. Technical details

**Definition (agent-agnostic inference).** A test Φ_{N,α}(D_N, A, C), built on one or more outputs of agent A with prespecified prompt C, is *finite-sample agent-agnostic* if its Type I error, taken as a supremum over every null data law **and** over all agents and prompts, is ≤ α for every N. The probability covers data variation, the agent's internal randomness and any randomization in the test.

**Agentic randomization test (Algorithm 1), for Fisher's sharp null** H₀ᶠ: Y_i(z) = Y_i(z′) for every unit and all assignments.
1. Run the agent on the observed data (Z, X, Y) with prompt C to get output O^obs. The output can be an estimate, a p-value, text, a figure or a whole report.
2. Score it with a prespecified scoring rule *or scoring agent* Ψ, giving S^obs.
3. For l = 1…L: draw Z^(l) independently from the randomization design, rerun the same agent and prompt on (Z^(l), X, Y), and score the result with the same Ψ.
4. Compute p̂_L = (1 + #{S^(l) ≥ S^obs}) / (L + 1) and reject if p̂_L < α.
- Every run, scoring included, starts in a fresh session with independent randomness and no access to other runs' history.
- Covariates and outcomes may be multi-dimensional, have missing values, or be unstructured (text, images).

**Theorem 1 (validity), and its exact scope.**
- *Guarantee.* For every prespecified agent, prompt and scoring rule or agent, P(p̂_L ≤ α | H₀ᶠ) ≤ α for every fixed N, L ≥ 1 and α. The probability is over the observed and re-drawn assignments and the agent's and scorer's randomness, with X and Y held fixed.
- *Mechanism.* Under the sharp null Y is fixed, so the observed and rerun outputs are i.i.d. and their ranks are exchangeable.
- *What it covers.* Only Fisher's sharp null, i.e. no effect on any unit's outcome. "Rejection of H₀ᶠ provides evidence that the treatment assignment affected at least one unit's outcome. More specific claims in the observed report, such as an effect in a subgroup selected by the agent, require their own inferential justification."
- *What it needs.* The agent, prompt and scorer must be fixed in advance, and runs must be independent given the inputs.
- *Validity vs power.* Validity holds across agents and prompts, but power "can depend on whether the agent uncovers a feature sensitive to a treatment effect."

**Theorem 2 (large-L behaviour).**
- p̂_L converges almost surely to a limiting p-value p = P(S^(1) ≥ S^obs | data, S^obs), with a Hoeffding-type bound of 2·exp(−2Lε²).
- That limiting p is itself valid under the null.
- Limiting power is P(p < α) + ½·P(p = α).
- Unlike earlier ML-assisted randomization tests, the researcher need not prescribe a prediction task, and no sample splitting is needed.

**Beyond randomized experiments (Section 4).** The key condition is that the L + 1 datasets are exchangeable under the target null. Fresh, independent agent runs on them then keep the scores exchangeable. The authors sketch four extensions:
- **Conditional independence** (Y ⫫ Z | X): redraw Z from a known law of Z given X, or permute Z within strata when X is discrete.
- **Goodness of fit to a fixed distribution F₀:** simulate datasets from F₀, or permute labels on the observed sample pooled with a reference sample.
- **Composite nulls:** use co-sufficient sampling. Example: test for an i.i.d. Poisson sample by redrawing from Multinomial(T; 1/N, …) given T = ΣY_i, and let the agent look for overdispersion, excess zeros or unusually large counts.
- **Observational studies:** propensity-score propagation regenerates M cross-fitted propensity vectors, draws Bernoulli reassignments from each, and takes the *maximum* of the M randomization p-values. This assumes ignorability, overlap and conditionally independent treatment indicators. It is discussed, not evaluated.

**Sequential agentic randomization test (Algorithm 2), to cut agent runs.**
- After each run, B_l = 1{S^(l) ≥ S^obs}, which is Bernoulli(p) given the data.
- Thresholds p₀ < α < p₁ (e.g. 0.99α and 1.01α) define the decision: reject when p ≤ p₀, accept when p ≥ p₁, either inside the indifference zone.
- Following Lai (1988), stop at the first L with L·J(B̄_L) ≥ g(cL). Here J(u) = max{I(u,p₀), I(u,p₁)} uses the Bernoulli KL divergence, g(t) = log(1 + 1/t) + log[1 + log(1 + 1/t)], and c is a tuning parameter (e.g. 0.01α).
- **Theorem 3.** Under the null, Type I error ≤ α + ε + (1 − α − ε)·α_c, where p₁ = α + ε and log α_c ∼ log c as c → 0. That is a nonasymptotic bound, slightly above α rather than exactly α. Type II error ≤ 1 − (1 − β_c)·P(p ≤ α − ε).
- **Theorem 4.** E_p(L*_c)/log(1/c) → 1/J(p). The worst case is at the p* where I(p*,p₀) = I(p*,p₁). The test is first-order asymptotically optimal in expected runs among sequential tests on the same indicators that meet the same endpoint error constraints.

## 3. Impact — potential & realized

The evidence combines proofs with one empirical null study. That study uses **real trial data under a constructed null**: it does not show power against a real effect, and there is no production deployment. The sequential procedure, the extensions in Section 4 and scoring agents are not evaluated empirically.

**Data.** The AKI trial (Wilson et al., 2021): a double-blind, multicenter RCT of 6,030 US adults with acute kidney injury.
- Treatment, assigned Bernoulli(1/2) per patient: a pop-up EHR alert shown to providers. In the control arm the alert was generated but not shown.
- 25 baseline covariates.
- Primary outcome: a binary 14-day composite of dialysis, AKI progression or death.
- Missing covariates were mean-imputed. Ages suppressed for patients aged 90+ were set to 90.
- Null datasets: covariates and outcomes held fixed, treatment redrawn from Bernoulli(1/2), so the sharp null holds by construction. That gave the input data plus 999 reassignments, 1,000 datasets in all.

**Agent.**
- A ReAct agent in Inspect AI, backed by **Qwen3-32B** served with vLLM on one NVIDIA H200, with a Python execution tool.
- Temperature 1.0 to keep within-agent variation, with per-run seeds.
- Each run had a fresh session and an isolated directory, and was capped at 30 messages and 6,144 tokens per call.
- The prompt names the treatment, the Ber(1/2) randomization and the outcome. It asks for an effect estimate and a p-value, and tells the agent to "Explore different model families."
- Score S = 1 − p, at α = 0.05.
- Failed runs were scored with a fallback p = 0.5 rather than dropped, to avoid post-hoc filtering.

**Miscalibration of agent-reported p-values (realized).**
- Of 994 valid runs, 105 (10.6%) reported p < 0.05, "more than twice the nominal rejection rate." Table 2 reports 106/1,000 as the empirical rate of p ≤ 0.05.
- Mean reported p was 0.458 and the median 0.450.
- Kolmogorov–Smirnov D = 0.075 (p = 2.2×10⁻⁵).
- Quantile shifts were −0.070, −0.050 and −0.038 at the 25th, 50th and 75th percentiles, with the largest gap, 0.075, at u = 0.42.
- Standardized z-scores (981 standardizable runs) were roughly centred at zero but overdispersed: SD 1.14 within |z| ≤ 3.92, plus ten values beyond that range.

**Where the false positives came from (audit of 999 reassignments, Table 3).** A code-reading model extracted what each run actually executed, and a deterministic script refitted it.

| Audit category | Runs | Rate of p < 0.05 | Share of false positives |
|---|---|---|---|
| Clean and reproduced | 866 (86.7%) | 6.2% | 51.4% |
| Hallucination / fabrication | 52 (5.2%) | 63.5% | 31.4% |
| …of which no model produced output | 32 | 78.1% | 23.8% |
| Design and analysis errors | 32 (3.2%) | 40.6% | 12.4% |
| Not automatically reproduced / other | 43 (4.3%) | 11.6% | 4.8% |
| Execution failure (scored 0.5) | 6 (0.6%) | 0% | 0% |

Errors the audit turned up:
- Logit fitted without an intercept.
- Positional indexing that reported a hospital covariate's coefficient as the treatment effect.
- In 77 runs, adjustment for post-randomization variables, because only the outcome and treatment columns were dropped. This caused complete separation.
- A χ² test run on a table that still included its totals row.
- Some runs modelled the binary outcome with a Cox model.

Transcript review agreed on 15 cases of explicit p-hacking (23 including borderline cases). 14.7% of submissions rounded the p-value against instructions, and 7.9% gave an estimator label that did not match the code. Even among clean runs, the authors say the agent "exhibited a tendency to favor specifications yielding smaller p-values despite receiving a neutral prompt."

**The agentic test itself (realized).**
- On the input data with 999 reassignments, p̂₉₉₉ = 0.493, so the test did not reject.
- Across 25 independent agentic randomization tests with 39 reassignments each, the empirical rejection rate was 4% at α = 0.05.
- Rerunning everything with identical seeds and batch-invariant inference gave identical transcripts in 976 of 1,000 pairs. Most divergences began with a timestamp in a tool response. Reported p-values differed in 18 pairs, but all 999 comparison indicators agreed, giving p̂ = 0.493 both times.

**Potential.** The procedure gives a design-based benchmark to report alongside any agent's findings. It also lets the agent choose test statistics for unstructured or messy data, such as clinical notes or images, without a parametric model. The costs are L + 1 full agent runs, which the sequential version aims to reduce, and a guarantee that covers only the sharp null.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — turns "you can't trust the agent's p-value" into "use the whole agent as the test statistic", with an exact guarantee

**What is new.** Mathematically, Theorem 1 is the Monte Carlo randomization test with a randomized statistic. Its proof is the standard rank-exchangeability argument, and Algorithm 2 adapts Lai's (1988) sequential test, in the spirit of Gandy's sequential Monte Carlo tests. The new step is treating the *entire stochastic agent pipeline*, specification search, bugs and hallucinations included, as the statistic. That moves the trust question from "did the agent analyse correctly?" to "was the design randomization honoured and were the runs independent?" Gunsilius et al. need the agent to implement and report a valid test, and Huang et al. need valid e-values. Here none of that is required, so this is the most assumption-light guarantee for agent analyses in the bank so far. The price is scope: you learn only whether treatment did *anything* to *anyone*, not whether the agent's headline subgroup effect is real.

**Practical takeaways.**
- For experimentation teams that let an LLM analyse A/B tests, this is a cheap-to-state safety rail. Freeze the agent, prompt and scorer, rerun on reshuffled assignments, and report the rank. Assignment logs plus a reproducible randomizer are the only real requirements.
- The audit is an argument for the method in its own right. On a null RCT about half the false positives came from runs that were clean and reproduced, so code review alone would not have fixed the inflation.
- Pre-specify failure handling, such as the p = 0.5 fallback. Dropping failed runs after the fact would break exchangeability.
- Compute is the barrier. With 39 reassignments the smallest attainable p̂ is 0.025, so detecting small effects needs hundreds of agent runs per test. Theorem 4 reduces this but does not remove it.

**Gaps.** The study uses one agent and one open-weights model, on one dataset, and only under the null. No power study, no frontier coding agents, no scoring agent and no test of the sequential procedure appear in this version. The rejection rate of 4% from 25 tests is an imprecise check. The sharp null is weak for products whose effects are almost always non-zero for someone.

### Similar / related work

- [**Inference After Coding Agents**](2026-11-18-arxiv-inference-after-coding-agents-selective-replay.md) (in this bank) — Gunsilius, Van Dijcke & Wüthrich; replay-and-subsample correction for agent selection, which this paper contrasts with because it needs a correctly implemented and reported test.
- [**Lifetime-valid decisions by continually evolving AI analysts**](2026-10-23-arxiv-lifetime-valid-continual-validation-ai-analysts.md) (in this bank) — Sun, Zeng & Wang; validates analyst versions on simulated nulls before deployment rather than giving a per-study guarantee.
- [**Randomization inference with general prediction models**](2026-12-15-arxiv-randomization-inference-general-prediction-models.md) (in this bank) — Wang & Chan; ML-assisted Fisher randomization tests where the prediction task is prespecified, cited as the line of work this generalizes.
- [**Automated hypothesis validation with agentic sequential falsifications**](https://arxiv.org/abs/2502.09858) — Huang et al. (2025); e-value-based error control across agent-designed falsification experiments, requiring valid e-values and nulls implied by the target.

### Jargon buster

- **Fisher's sharp null** — The hypothesis that treatment changes no unit's outcome at all. Under it every outcome is known for any reassignment, which makes exact randomization tests possible.
- **Randomization test** — Recompute a statistic under many treatment assignments re-drawn from the actual design and see how extreme the observed value is among them.
- **Agent-agnostic** — An error guarantee that holds uniformly over every agent and prespecified prompt, so it does not depend on the agent analysing correctly.
- **Within-agent variation** — Run-to-run differences in the analysis that the same agent chooses on the same data and prompt, because of sampling randomness.
- **Exchangeability** — The joint distribution does not change when items are reordered. Here it means the observed run's score is just as likely to land at any rank among the reruns.
- **Co-sufficient sampling** — Generating null datasets conditional on a sufficient statistic, so that an unknown nuisance parameter drops out (e.g. fixing the total count for a Poisson test).
- **ReAct agent** — An LLM loop that alternates reasoning steps with tool actions such as running Python code.
