---
id: spotify-when-can-you-ship-on-offline-evals-alone
title: "When Can You Ship on Offline Evals Alone?"
source: "Spotify Engineering"
url: "https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone/"
published: "2026-11"
added: "2026-12-03"
category: experimentation-causal
tags: [offline-evals, surrogate-metrics, a-b-testing, measurement-error, llm-as-judge, decision-gate, meta-analysis, simpsons-paradox, drift-monitoring, spotify]
novelty: 4
sourced_via: "full-text fetch"
---

# When Can You Ship on Offline Evals Alone?

**Source:** [Spotify Engineering](https://engineering.atspotify.com/2026/11/when-can-you-ship-on-offline-evals-alone/) · Published 2026-11 · Added 2026-12-03
**Category:** Experimentation & Causal Inference · **Tags:** `offline-evals`, `surrogate-metrics`, `a-b-testing`, `measurement-error`, `llm-as-judge`, `decision-gate`, `meta-analysis`, `simpsons-paradox`, `drift-monitoring`, `spotify`

## TL;DR

Spotify's Mårten Schultzberg asks when a team can skip the A/B test and ship an LLM feature change on offline evals alone, while keeping the risk of harming the online metric low. The answer is that it is possible only under strong assumptions that are hard to verify and can change over time. Measurement noise can hide a strong offline–online link: in the post's working example a naive estimate says the eval explains 24% of the variation in online effects, against a true 60%. The proposed decision gate has three outcomes (ship, kill, or A/B test), with thresholds that depend on how strong the surrogate relationship is, plus a random audit pool to detect drift.

## 1. Business context

Offline evals (fixed prompt sets, often graded by LLM judges) take hours; A/B tests take days or weeks. Teams iterating on prompts or swapping the underlying LLM want to decide from evals alone. The post formalises what guarantee that decision should carry: **bound the risk of shipping something that actually harms the online metric** (and of killing something that would help). It sets out what has to be known, assumed or estimated to get that guarantee. The full treatment is in the accompanying paper, *When Can You Ship on Evals Alone?*

## 2. Technical details

**What you need.** The conditional distribution of the *true online treatment effect* given the *observed offline eval effect*. Learning it requires (1) a pool of paired offline/online effects that all come from the **same underlying relationship**, and (2) handling **measurement error** in both. Eval scores carry sampling error from the example set and from LLM grading. Online effects carry their own sampling error.

**Working model (strong, stated assumptions).**
- A large, homogeneous pool of paired effects, with future changes exchangeable with past ones.
- True offline and online effects are bivariate normal.
- Measurement errors are mean-zero with known variances and independent across interventions.
- LLM-judge errors are independent of the treatment arm.

**Measurement error attenuates R².** The squared correlation between true effects sets how much uncertainty is left about the online effect once the eval is seen. The naive estimator is attenuated by noise in both measurements (24% vs a true 60% in the example). Classical meta-analytic methods that model the error structure correct for this.

**Decision gate.** From the estimated conditional distribution, set an offline-effect threshold for **ship** and one for **kill**, each bounding the relevant risk. Changes between the thresholds go to an **A/B test**. With perfect surrogacy you could test on the eval at the usual significance levels. The weaker the relationship, the stronger the offline evidence needed. Weakly positive or negative eval effects cannot deliver the guarantee unless R² = 1.

**Failure modes examined.**
- **Heterogeneous corpus → Simpson's paradox.** Pooling programmes with different offline/online relationships can produce a strong pooled relationship where none exists within any class.
- **LLM-judge bias.** Bias that is independent of the arm cancels in the treatment–control difference. **Arm-dependent bias** can distort both the effect and the estimated surrogacy, and can even flip the sign. This is likely when comparing different underlying LLMs, given evidence of judges favouring their own generations (with the caveat from Chen et al. 2025 that apparent self-preference can partly reflect real quality differences).
- **Deployment destroys ground truth.** Once the gate is live, ship/kill-region changes are no longer A/B tested, so drift in those regions cannot be seen. The fix is an **audit pool**: randomly A/B test a small share of changes that would have been shipped or killed directly. This costs some of the speed gain.

## 3. Impact — potential & realized

- **Realized (practice):** Spotify uses offline evals extensively for its LLM and generative-AI features but **continues to pair them with online experiments**. That manages risk and also lets it evaluate longer-term outcomes that evals may not capture.
- **Quantified example:** naive R² 24% vs true 60% (working example in the paper). The post reports no production gate or shipping-rate numbers.
- **Potential:** a principled ship/kill/test triage for LLM feature iteration, a reason to correct offline–online correlations for measurement error before dismissing evals as weak proxies, and an audit-pool design for monitoring surrogate drift.
- **Author's conclusion:** A/B tests bound risk **by design**. Offline evals can only give comparable guarantees through extra assumptions about the offline–online relationship, and those assumptions are often hard to validate and maintain. With weak surrogacy and conservative thresholds, very few changes may qualify.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — The clearest statement yet of what "ship on evals" actually requires

Each ingredient is classical: trial-level surrogacy, errors-in-variables attenuation, meta-analytic correction, and Simpson's paradox. The contribution is assembling them into a decision rule for the most common question LLM product teams ask, and naming the two traps practitioners miss. One is *arm-dependent judge bias*, exactly what happens when you swap the LLM the judge also belongs to. The other is the *loss of ground truth once the gate is deployed*, fixed with a randomised audit. Amazon's same-week [Forecast Information](2026-12-03-arxiv-forecast-information-ai-predictions-ab-tests.md) paper derives the same measurement-error-corrected R² (and cites Schultzberg 2026). Read together, the two pieces make a strong case for "combine and triage, don't replace." Expect experimentation platforms to start shipping eval-surrogacy dashboards with audit pools.

### Similar / related work

- [**Forecast Information: A Practitioner's Guide to Incorporating AI Predictions Into Empirical Measurement**](2026-12-03-arxiv-forecast-information-ai-predictions-ab-tests.md) (in this bank). Amazon's version of the same corrected-correlation idea, applied to LLM forecasts of 1,500+ A/B tests.
- [**Why Spotify Is Not Using Bayesian A/B Testing**](2026-09-16-spotify-bayesian-ab-testing-critique.md) (in this bank). The post itself draws the parallel: both depend on the quality of a historical corpus of experiments.
- [**Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing**](2026-11-24-arxiv-transport-safe-llm-agent-evaluation-judge-error.md) (in this bank). Formalises judge error that depends on what is being judged, plus auditing.

### Jargon buster

- **Surrogate (proxy) metric** — a quickly measured outcome used to predict the outcome you actually care about.
- **Attenuation bias** — noise in measured variables shrinks their observed correlation toward zero.
- **Exchangeability** — future changes behave like draws from the same population as past ones.
- **Arm-dependent judge bias** — an LLM judge's error that differs between control and treatment outputs, so it does not cancel in the difference.
- **Audit pool** — a random sample of gate decisions still sent to A/B tests to keep ground truth flowing.
