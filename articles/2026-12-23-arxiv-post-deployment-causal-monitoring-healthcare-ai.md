---
id: arxiv-post-deployment-causal-monitoring-healthcare-ai
title: "Post-Deployment Causal Monitoring of Healthcare AI"
source: "arXiv (stat.AP) — Shi, Feng, Xia et al. (University of Michigan; UCSF; Penn)"
url: "https://arxiv.org/abs/2612.32890"
published: "2026-12"
added: "2026-12-23"
category: experimentation-causal
tags: [proximal-causal-inference, synthetic-control, staggered-adoption, post-deployment-monitoring, ai-scribes, continuous-treatment, falsification-test, difference-in-differences, healthcare, panel-data]
novelty: 4
sourced_via: "full-text fetch"
---

# Post-Deployment Causal Monitoring of Healthcare AI

**Source:** [arXiv (stat.AP) — Shi, Feng, Xia et al. (University of Michigan; UCSF; Penn)](https://arxiv.org/abs/2612.32890) · Published 2026-12 · Added 2026-12-23
**Category:** Experimentation & Causal Inference · **Tags:** `proximal-causal-inference`, `synthetic-control`, `staggered-adoption`, `post-deployment-monitoring`, `ai-scribes`, `continuous-treatment`, `falsification-test`, `difference-in-differences`, `healthcare`, `panel-data`

## TL;DR

After an AI tool is rolled out to everyone, no clean control group is left. This paper builds a synthetic control for each clinician from colleagues who took up the tool but rarely used it, and uses proximal causal inference to handle unmeasured time trends. At Michigan Medicine, ambient AI scribes were associated with an estimated 51 seconds less electronic health record (EHR) time per visit (95% CI 28 to 74 seconds), about 6% of the 2024 level. There was no clear change in weekly visits or total weekly EHR time. In a period before anyone had the tool, before-and-after, difference-in-differences and least-squares comparisons each found a false effect on at least one outcome; the proposed method did not.

## 1. Business context

- **The question.** Health systems are paying for AI scribes that draft visit notes. They want to know whether clinicians save time, and whether the saving lasts.
- **Why ordinary comparisons fail**
  - *Controls vanish.* Licences roll out in stages until nearly everyone has one.
  - *Use is not on or off.* Adopting clinicians used the scribe in about 41% of visits over the last six months, ranging from 6% to 74% across departments.
  - *Trends differ by clinician.* Staffing, workflow and patient mix affect both AI use and time in the EHR, and are rarely recorded.
- **Selection was built in.** Early licences were scarce and went preferentially to opted-in clinicians with heavy workloads, so people who never adopted are a different group.
- **Beyond healthcare.** The authors note that the same problem arises whenever a technology is adopted gradually and at varying intensity.

## 2. Technical details

**Target.** For each clinician and week: the outcome under actual AI use minus the expected outcome with no AI that week.

**How the comparison is built**

1. **Outcome proxies (W).** Average outcomes of *low-dose donors* in other departments. These are adopters who used the scribe in at most 10% of visits during their first eight weeks.
2. **Instrument proxies (Z).** Outcomes of clinicians with no recorded AI use through the training period, from yet other departments. They are needed only before adoption.
3. **The bridge.** A linear function of W predicts the clinician's no-AI outcome. It is fitted on pre-adoption weeks using Z as instruments (generalized method of moments). Plain least squares would be biased, because W measures the shared trend with error.
4. **Monitoring.** After adoption, the effect is the observed outcome minus the bridge's prediction. Forty random choices of proxy departments are averaged.

**What the theory adds**
- **Theorem 1** bounds the error from donors who use the tool a little. The bound scales with how much their own outcomes are affected and how sensitive the bridge is.
- **Theorem 2** gives conditions for exact identification even after every clinician has adopted, whatever the donors' usage. The conditions are different, and can be restrictive.
- Neither needs parallel trends. The application still assumes a linear bridge that stays valid over time.

**Inference** combines uncertainty from fitting the bridge with shared weekly shocks and serial correlation.

**Data.** 752 adopting physicians in 28 specialties at one health system, observed from January 2024 to September 2026.

## 3. Impact — potential & realized

**Realized: final 26 weeks, March to September 2026**

| Outcome | Estimated change | 95% CI |
|---|---|---|
| EHR time per visit | −0.85 min (−50.9 s), 6.2% of the 2024 level | 0.47 to 1.23 min saved |
| Visits per week | −0.05 | −0.68 to 0.57 |
| Total EHR time per week | −2.1 min | −36.1 to 31.9 |

- **It lasted.** The per-visit reduction emerged during 2025 and stayed at roughly 4–7% through 2026.
- **Two donor groups agreed.** While later adopters were still untreated, they gave a saving of 0.54 minutes, against 0.56 with low-dose donors. Low-dose donors then extended monitoring by 22 weeks.

**Realized: a falsification test before launch.** In eight weeks of autumn 2024, when the true effect was zero:
- Synthetic controls built from never-adopters underpredicted adopters' weekly visits by 4.0% and weekly EHR time by 6.8%, both statistically significant. With low-dose donors the gaps were 0.4% and 2.6%, with intervals including zero.
- Before-and-after and least squares failed on both weekly outcomes. Difference-in-differences failed on all three.
- The authors caution that their method's intervals are relatively wide.

**Limits stated.** The key assumptions cannot be fully tested. Past AI use is assumed not to carry over. Spillovers across departments are possible. The sample is established physicians at one institution.

**Potential.** A template for measuring any internal tool after full rollout, when a randomized test is no longer feasible.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a workable answer to "everyone has the tool now, so what is the control group?"

**What is new.** Proximal synthetic control exists. The extensions are the parts practitioners need: many adopters at different dates, partial use, and donors who are lightly treated rather than untreated. The point that instruments are needed only *before* adoption is simple and very useful.

**The falsification test is the most portable idea.** Hold out some pre-launch weeks, run your whole pipeline, and see whether it finds an effect that cannot exist. It costs almost nothing. Here it caught difference-in-differences on all three outcomes, and never-adopters as a control group on two.

**How I read the result.** Fifty-one seconds per visit at about 16 visits a week is roughly 13 minutes a week. The weekly interval spans about ±34 minutes, so the study could not have seen that saving in total EHR time. "No clear change in weekly workload" is a statement about precision, not evidence that the time was reabsorbed.

**Caveats**
- *Passing with wide intervals is a weak pass.* The gap in weekly EHR time was still 2.6% with low-dose donors.
- *Low use may itself be a signal.* Clinicians who tried the tool and mostly stopped may differ from those who kept going.
- *Per-visit time is a ratio.* It can move because the mix of visits changes.

**Who should copy it.** Teams evaluating coding assistants, support copilots or sales tools after a full rollout. Log usage intensity from day one, and keep a pre-launch window for the placebo test.

### Similar / related work

- [**Risk-Set Transported Synthetic Control with Difference-in-Differences Adjustment under Staggered Treatment Adoption**](2026-10-02-arxiv-rt-sc-did-staggered-synthetic-control.md) (in this bank) — synthetic control for staggered adoption, combined with a difference-in-differences adjustment
- [**Proximal Difference-in-Differences for Causal Learning under Confounding and Outcome Drift**](2026-11-12-arxiv-proximal-did-long-term-effects-outcome-drift.md) (in this bank) — brings the same proxy idea to difference-in-differences
- [**Causal inference in staggered adoption panels: The correct comparison set depends on your intervention**](2026-10-30-arxiv-staggered-adoption-comparison-set-momentary-vs-longitudinal.md) (in this bank) — on who belongs in the comparison group when adoption is staggered
- [**Approximately Parallel Trends**](2026-12-10-arxiv-approximately-parallel-trends.md) (in this bank) — relaxes the parallel-trends assumption that failed the falsification test here
- [**Difference-in-Differences with Multiple Time Periods**](https://arxiv.org/abs/1803.09015) — the standard staggered-adoption estimator, which relies on parallel trends
- [**Identifying Causal Effects With Proxy Variables of an Unmeasured Confounder**](https://arxiv.org/abs/1609.08816) — foundational result behind the proxy approach

### Jargon buster

- **Synthetic control** — A weighted mix of comparison units built to mimic what the treated unit would have done without treatment.
- **Proximal causal inference** — Using measured stand-ins (proxies) for a confounder that cannot be observed directly.
- **Bridge function** — The formula that converts the proxies into a prediction of the untreated outcome.
- **Staggered adoption** — Units start treatment at different times.
- **Parallel trends** — The assumption that treated and control groups would have moved together without treatment.
- **Falsification (placebo) test** — Running the analysis where the true effect is known to be zero, to see whether it reports one.
- **GMM** — Generalized method of moments: choosing parameters so that conditions implied by the model hold on average in the data.
