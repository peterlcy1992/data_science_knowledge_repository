---
id: arxiv-severity-tests-confidence-power-intervals
title: "Severity, Tests, Confidence Intervals, and Power Intervals"
source: "arXiv (stat.OT)"
url: "https://arxiv.org/abs/2612.12103"
published: "2026-12"
added: "2026-12-09"
category: statistical-modeling
tags: [severity-testing, confidence-intervals, power-intervals, statistical-power, hypothesis-testing, non-significant-results, frequentist-inference, mayo, falsificationism, study-planning]
novelty: 3
sourced_via: "full-text fetch"
---

# Severity, Tests, Confidence Intervals, and Power Intervals

**Source:** [arXiv (stat.OT)](https://arxiv.org/abs/2612.12103) · Published 2026-12 · Added 2026-12-09
**Category:** Statistical Modeling · **Tags:** `severity-testing`, `confidence-intervals`, `power-intervals`, `statistical-power`, `hypothesis-testing`, `non-significant-results`, `frequentist-inference`, `mayo`, `falsificationism`, `study-planning`

## TL;DR

Jose D. Perezgonzalez (Massey University) writes a primer on Deborah Mayo's severe-testing framework and then extends it to confidence procedures. He proposes reading a two-tailed CI as two one-tailed severity tests, SEV = 1 − (1 − C)/2, which warrants rejecting values *outside* the interval. He pairs it with a new **power interval** (PI = CI bound ± one more margin of error), which warrants claims about values *inside* the interval. A CI heuristic replicated 80 of 83 (96.4%) of Mayo's and Spanos's published severity numbers. The author argues that after accounting for a confirmed error in the 2006 source, the true rate is 98.8–100%.

## 1. Business context

- **The everyday problem.** Analysts reading an A/B test face two questions that a p-value answers badly. After a *significant* result: how large an effect can I actually rule out, not just "not zero"? After a *non-significant* result: can I claim the change is harmless or "flat", or did I just lack data? Treating "not significant" as "no effect" is the classic error the paper's medical example points to. A reading inside a "healthy" interval cannot by itself warrant "healthy", because it may still be probable under an "ill" hypothesis nobody specified.
- **Why severity.** Mayo's requirement is that a claim is warranted only if, with high probability, it would not have passed (or failed) the test so well (badly) were it false (true). That is the question a product team means when it asks "can we trust this read?"
- **Prior state.** Mayo's severity assessments are computed one claim at a time from z-scores against a chosen null, using severity curves. The paper says these are mostly worked in the normal distribution. That is accurate but awkward to put into routine reporting.
- **The bet.** A single confidence procedure (CI plus PI) can give severity warrants for both rejection and retention, across parametric and nonparametric intervals. It can do this without anchoring on μ = 0 or on statistical significance, and it can also inform sample-size planning.

## 2. Technical details

- **Three severity requirements, recast through modus tollens.** (S-3), which the author adds: H provides or informs the test. (S-2), which he reframes negatively: with high probability, H would not have failed the test so badly were H true. (S-1), simplified: H agrees with the data. For single-hypothesis (Fisherian) tests only S-3 and S-2 apply, because no alternative is specified. For Neyman-Pearson tests all three apply.
- **Four-level severity continuum.** **BENT** (bad evidence, no test: no probing, p-hacking, cherry-picking, post hoc tuning) → **weak severity** (exploratory, pilot, observational) → **strong severity** (RCTs, stricter error control) → **CELO** (convergent evidence, lift-off: replication, meta-analysis, triangulation). Statistical severity is only meaningful after methodological "auditing".
- **Rejecting hypotheses (Section 1).** A priori SEV_T0 = 1 − α (eq. 1). Post hoc SEV_T0 = 1 − p (eq. 2): with p = 0.01, the nil failed a test as severe as 99%. Nearby hypotheses μ = 0 + γ that would also fail are rejected with SEV = 1 − α (eq. 3). Points outside a one-tailed CI are rejected with SEV = C, the coverage (eq. 4).
- **Retaining hypotheses (Section 2).** This needs a point alternative H1. A priori SEV_T1 = 1 − β (eq. 5). Post hoc SEV_T1 = 1 − β_post (eq. 6): for example, a non-significant result with post hoc power 0.90 means H0 passed a test with 90% severity. Nearby effects smaller than the alternative are accepted with SEV = 1 − β (eq. 7).
- **Two-tailed CI heuristic (eq. 8).** SEV_CI = 1 − (1 − C)/2, so a 90% two-tailed CI stands in for two one-tailed 95% severity tests, and an 80% CI gives 90% severity. Table 1 reproduces Mayo's 2018 example (x̄ = 0.6). A 68% CI [0.401, 0.799] gives 84% severity for both μ ≥ 0.4 and μ ≤ 0.8. Mayo's directional test gives the first, and her complementary 16% reading points to the second.
- **Replication check.** 83 severity assessments were collated from Mayo (1983, 2012, 2018), Mayo & Spanos (2006, 2011) and Spanos (2014); 80 replicated at the reported decimals. All three misses were in the 2006 paper's varying-sample-size section. Mayo confirmed in a personal communication (2021-09-16) that standard deviations had been switched there. Substituting σ = 1 made two of the three replicate.
- **Power intervals (eq. 10).** At a CI bound, power against the CI is exactly 50%. Moving one further margin of error out gives severity 1 − β equal to the CI's own one-tailed severity. Defined as PI_L = [−∞, B_L − MoE_L] and PI_U = [B_U + MoE_U, ∞], with SEV_PI = 1 − β = SEV_CI. MoEs may differ by side for asymmetric distributions. The PI is fixed by the procedure, not chosen by the researcher.
- **Three regions.** Outside the CI: rejected with SEV_CI. Beyond the PI bounds: the CI is strongly warranted against these values. Between the CI and PI bounds: only weak warrant (>50% but < SEV_PI); set it aside or use Mayo's severity curves. Table 2 example: x̄ = 153, H0 = 151, 94% CI [151.119, 154.881], PI starts at 149.238 / 156.762, 97% severity.
- **Reporting.** The paper proposes a notation, e.g. `x̄ = 153 [94% CI: SEVCI97 {151.119, 154.881}, SEVPI97 {149.238, 156.762}]`, and plots: a solid CI with dashed PI extensions, plus "Eira's / Tower Bridge", "Kisses", "Saddle / Golden Gate" and "Butterfly" graphs (half-probability curves over the weak-power regions).
- **Worked applications.** (a) A water-plant cooling scenario (N(μ, 1), n = 100 probes). Watch the CI upper bound to warn before an alarm threshold of 153°F (arguing from error). Watch the PI to decide when it is safe to resume (arguing from power). (b) n = 10 vs. the t-distribution (df = 9): 80% CI {147.63, 156.37}, PI {143.25, 160.75}. (c) A non-significant x̄ = 151, n = 100 "matches the population" claim. It is only weakly warranted from the CI, but the PI warrants a range of 148–153 at 90%. (d) Planning from a pilot (x̄ = 151, n = 10). At n = 500 the CI just clears 150, but the PI does not strongly rule out μ = 150. At n = 1,000 it does. Against a target effect of μ = 155, the pilot suggests reformulating or abandoning the intervention rather than chasing significance.

## 3. Impact — potential & realized

**Realized (reported by the source).** The two-tailed CI heuristic reproduced 80/83 (96.4%) of published Mayo/Spanos severity values, or 98.8–100% after the acknowledged 2006 errors. Worked numeric examples (Tables 1–2, Sections 3.5 and 4) show CI/PI bounds matching Mayo's severity claims, e.g. μ ≮ 151 at 84% via a 68.25% CI {151, 153} for x̄ = 152. There is no empirical study on real datasets. The paper is conceptual and illustrated with textbook examples.

**Potential.** One CI computation yields both "what we can rule out" and "what we can positively claim", for any interval procedure (t, χ², bootstrap). This could let analysts report non-significant results as bounded claims rather than "no effect", and turn pilot data into sample-size and go/no-go decisions based on practical importance. The author notes it is "no substitute" for Mayo's severity curves, especially in the weak region between CI and PI.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A tidy, CI-native packaging of severity, useful as a reporting habit rather than new statistics

Most of the paper is a primer. The two-tailed CI reading of severity is mathematically the standard test/CI duality, which the author acknowledges Mayo already hinted at. The genuinely new piece is the power interval. Mechanically it is just bound ± MoE, i.e. x̄ ± 2·MoE. In practice it behaves like a wider interval: with a normal model, the PI bounds of an 80% CI sit where a ~99% two-sided CI's bounds would. The author insists this is conceptually distinct, but A/B analysts will reasonably see it as "double your margin before claiming the effect is bounded". That framing is still useful. It gives a principled, procedure-fixed answer to "how flat is flat?" after a null test, much as equivalence testing (TOST) does with a pre-set margin. Two cautions. The retention side leans on post hoc power (1 − β_post), which has well-known critics when it is computed from the observed effect. And the "between CI and PI" region is left fuzzy. Experimentation platforms that already show CIs could add PI markers cheaply. I would not expect broad uptake beyond severity enthusiasts.

### Similar / related work

- [**Monte Carlo Power Analysis for Small-System A/B Trials: Detecting Differences in Newsletter Engagement**](2026-11-26-arxiv-monte-carlo-power-analysis-small-system-ab-newsletter.md) (in this bank) — simulation-based power planning for small A/B tests. It complements the paper's pilot-to-full-study planning with PIs.
- [**This Is How We Do Modern Frequentist Statistics: Using Fake-Data Simulation to Understand What Can Happen in a Study**](2026-09-25-gelman-fake-data-simulation-frequentist.md) (in this bank) — Gelman's argument for design-stage frequentist reasoning, close in spirit to judging what a study could have detected.
- **Lakens (2017), "Equivalence tests: a practical primer for t tests, correlations, and meta-analyses"** — cited by the paper. TOST is the established route to claiming "no meaningful effect", which PIs approach from a different direction.

### Jargon buster

- **Severity (Mayo)** — How well a test could have caught a claim being wrong. A claim passes severely if, had it been false, the test would very probably have shown that.
- **Power interval (PI)** — The paper's region starting one extra margin of error beyond each CI bound. Values out there are ruled out with the same severity as the CI, which warrants claims about what lies inside the CI.
- **Post hoc power (β_post)** — Power computed after the data are in, used here to grade how severe a test a retained hypothesis passed.
- **Modus tollens** — "If H then x; not x; therefore not H". This is the deductive logic behind falsifying a hypothesis.
- **BENT / CELO** — The paper's endpoints of the severity scale: bad evidence with no real test, versus convergent evidence (replication, meta-analysis) giving inferential "lift-off".
