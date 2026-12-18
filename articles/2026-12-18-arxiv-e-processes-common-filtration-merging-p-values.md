---
id: arxiv-e-processes-common-filtration-merging-p-values
title: "E-processes in a Common Filtration: A Dependence Structure for Merging P-values"
source: "arXiv (math.ST) — Yury Tavyrikov, Jelle J. Goeman & Rianne de Heide (Vrije Universiteit Amsterdam; Leiden University Medical Center; University of Twente & CWI)"
url: "https://arxiv.org/abs/2612.26661"
published: "2026-12"
added: "2026-12-18"
category: statistical-modeling
tags: [e-values, e-processes, anytime-valid-inference, simes-test, p-value-merging, multiple-testing, false-discovery-proportion, closed-testing, sequential-testing, ab-testing, multiple-metrics, martingales]
novelty: 4
sourced_via: "full-text fetch"
---

# E-processes in a Common Filtration: A Dependence Structure for Merging P-values

**Source:** [arXiv (math.ST) — Tavyrikov, Goeman & de Heide](https://arxiv.org/abs/2612.26661) · Published 2026-12 · Added 2026-12-18
**Category:** Statistical Modeling · **Tags:** `e-values`, `e-processes`, `anytime-valid-inference`, `simes-test`, `p-value-merging`, `multiple-testing`, `false-discovery-proportion`, `closed-testing`, `sequential-testing`, `ab-testing`, `multiple-metrics`, `martingales`

## TL;DR

Suppose you monitor K metrics or endpoints continuously. Each metric has an e-process, and you combine the anytime-valid p-values (1 / running maximum). Under arbitrary dependence, Simes' test then needs Hommel's correction H_K ~ log K. The authors show that the correction drops to κ_K ~ log log K when all e-processes are valid in the filtration of the whole experiment ("joint validity"). Joint validity can be checked from the protocol and the null model, without knowing how the metrics are correlated. The exact values are κ₂ = 4/3 and κ₃ = 3/2. For K = 200 the paper certifies a correction of 4.14, against Hommel's 5.88. The paper also gives FDP-exceedance control for step-up procedures in which the correction depends only on ⌈xK⌉ (for example κ₁₀ instead of κ₂₀₀ at x = 0.05).

## 1. Business context

- **The monitoring setting.** The paper's examples are a clinical trial in which each patient contributes several endpoints, and "online experiments that monitor several metrics on the same users" (citing Johari et al. 2022). Each metric gets an e-process: bets placed on its observations, with each bet chosen using earlier units. The reciprocal of the running maximum is a p-value that "remains valid under continuous monitoring and optional stopping".
- **Why combine running maxima.** The average of the e-processes needs no correction in a common filtration. But "evidence against different hypotheses may be strongest at different times": a signal may fade before another one builds up, or monitoring of an endpoint may already have ended. Running maxima keep each metric's best evidence without a per-metric stopping rule. Their p-values can then feed Simes, Benjamini–Hochberg or closed testing. In some experiments the anytime-valid p-values are themselves the reported data.
- **The cost.** In the authors' earlier work (Tavyrikov et al. 2026), applying e-BH or Simes to running maxima of two test martingales in a common filtration rejected with probability about 1.08α. The only general fix was the arbitrary-dependence correction H_K, which is conservative.
- **The question.** How large a correction does Simes' test need when the e-processes share a filtration, and how does it grow with K?

## 2. Technical details

**Two notions of validity (Definition 2.1).**
- *Separate validity*: each e-process is valid only in its own natural filtration.
- *Joint validity*: all are e-processes in one common filtration, so stopping rules for one process may use the history of all of them.
- **Sufficient design (Example 2.2).** Joint validity holds when four conditions are met. Units (patients, users) are independent under each null. Each bet is fixed by the past before the unit arrives. A bet uses the current unit only through its own coordinate, with conditional expectation ≤ 1 under that coordinate's null. Stopping decisions use complete units only. The measurements within a unit may be dependent in any way, and their joint law need not be known.
- **Failure modes (Remark 2.3).** Joint validity can fail if the coordinates of a unit are revealed one at a time (an early coordinate predicts later ones). It also fails if a bet uses other coordinates of the current unit, such as a nuisance parameter estimated from the whole vector, or if units are dependent.

**What joint validity means for p-values (Section 3).**
- Under separate validity, any joint law of p-variables is attainable up to arbitrarily small rounding. Separate validity is therefore the same as arbitrary dependence.
- Under joint validity, independent and comonotone p-values are allowed, but the laws that attain Hommel's bound are excluded.
- Theorem 3.5 characterises such p-values in a given filtration through "canonical processes".
- Proposition 3.6 gives a joint Ville inequality; for uniform marginals it reads C(tu) ≤ t·C(u).
- Joint validity is distinct from positive regression dependence (PRDS): neither implies the other (Examples 2.4 and 3.7).

**Correction table (Table 1).**

| Dependence structure | Checked on | Simes correction |
|---|---|---|
| Independence | design and null model | 1 |
| Positive regression dependence | joint law of the p-values | 1 |
| Joint validity | protocol and null model | κ_K ~ log log K |
| Arbitrary dependence | nothing | H_K ~ log K |

**Main result (Theorem 1.1)**, with ψ = log log K:
- ψ + log ψ − log log ψ − log 2 + o(1) ≤ κ_K ≤ ψ + 2 log ψ + 1 + o(1), so κ_K ~ log log K.
- For every K ≥ 3: κ_K ≤ ψ + 2 log(1+ψ) + 9/4.
- κ_K is nondecreasing, κ_K < H_K for all K ≥ 2, κ₂ = 4/3 and κ₃ = 3/2.
- Under separate validity the sharp correction is H_K for every K.

**How the upper bound works: the potential inequality (Theorem 4.8).**
- A *stopping-budgets* lemma (Lemma 4.4): if each process is stopped at several times with weights summing to ≤ 1, the expected total collected value is ≤ K. This is the only place where the common filtration is used, because the weights for one process may depend on all the others.
- A *potential* Φ is a sum over levels y of terms φ_y(N(y)), where N(y) counts how many maxima have reached y. Its rate a caps each increase: φ_y(i) − φ_y(i−1) ≤ a·y·φ_y(i). The result is P{Φ(V) ≥ 1} ≤ aK / (1 − Φ(0)).
- For K = 2, the potential ¼·2^{N(1/2)} + ½·1{N(1) ≥ 1} gives κ₂ ≤ 4/3.
- For general K, masses at levels 1/j grow geometrically with each arrival, which gives the log log K order (Propositions 5.2–5.3, Theorem 5.5).

**How the lower bound works.** Test martingales are built from "lotteries" in which tickets are examined in turn, and these lotteries are composed recursively (Lemma 5.10). With 2, 4, 5 and 5 blocks on 200 processes, the factor is f₅(f₅(f₄(f₂(1)))) > 2.1, so κ₂₀₀ > 2.10363.

**When no correction is needed (Propositions 2.5, 2.6).**
- If test supermartingales move one at a time (for example bandit or adaptive sampling), any monotone test that is valid for independent p-values stays anytime valid. Simes needs no correction.
- The same holds if their moves are conditionally independent given the past, for example when measurements within a unit are independent.
- For two processes, conditional positive quadrant dependence of the moves also suffices.
- For three processes it does not: conditionally comonotone moves can give a rejection probability of 49α/48.

**Further results.**
- **Maximal inequality (Theorem 6.1).** κ_K is also the sharp constant in a weak-type inequality for the coordinatewise Doob maximal operator in a common filtration; with separate filtrations the constant is H_K.
- **Other merging functions (Table 2).** For fixed-rank tests such as Bonferroni there is no gain. For the harmonic mean the correction is ~ log K under both notions of validity. Step-up tests with weights r/log(e + log r) need a bounded correction under joint validity, against order log K / log log K under arbitrary dependence.
- **First m ranks (Proposition 5.12).** Restricting Simes to the first m ranks gives exactly κ_m, whatever K is.
- **Closed testing (Section 7.2).** Simes local tests with c₁ = 1, c₂ = 4/3, c₃ = 3/2 and κ-type corrections for larger sets give true-discovery lower bounds that hold simultaneously over all sets and all monitoring times. A "potential test" (Proposition 7.1) rejects whenever corrected Simes does, and sometimes more often.
- **FDP exceedance (Theorem 7.2).** For self-consistent sets (for example BH) on running p-values, P{FDP ever ≥ x} ≤ κ_{m_x}·αK₀/(xK) with m_x = min{K₀, ⌈xK⌉}. Running BH at level xα/κ_{⌈xK⌉} therefore controls this probability at α.
- **Expected maximum FDP (Section 7.4).** This criterion behaves differently. Joint validity constrains only the true-null processes, so a factor H_{L+1} (L = number of false hypotheses) cannot be removed (Example 7.3).

## 3. Impact — potential & realized

**Realized (simulations, K = 200, α = 0.05; Section 8 and Appendix G).** There is no production deployment; the evidence is theory plus simulations with Gaussian measurements.
- **Designs.**
  - *Persistent signals*: 2,000 units, Robbins normal-mixture martingales, with measurements independent, equicorrelated (0.5), correlated in blocks (0.9) or in negative pairs (−0.9).
  - *Transient signals*: 48 segments of 100 units with non-overlapping signal windows.
  - *Coordinated bets*: the lower-bound construction.
  - 2,000 replications per scenario (20,000 for coordinated bets).
- **Tests compared.** Bonferroni, Simes–Hommel (H_K = 5.878), grid harmonic merger, Simes with joint correction 4.1384, the potential test, path averaging, a mixture of stopped averages, a level test and uncorrected Simes.
- **Size.** Under the global null, the valid tests rejected at most 0.025 (persistent) and 0.032 (transient). With coordinated bets, uncorrected Simes rejected in 2,105 of 20,000 replications, matching the 2.1036α ≈ 0.1052 of the construction. Both corrected Simes tests, the grid harmonic merger and the potential test never rejected there.

| Persistent scenario (selected) | Bonf | Simes-Hommel | Grid harmonic | Simes-joint | Potential | Avg |
|---|---|---|---|---|---|---|
| Weak, independent | .911 | .643 | .711 | .722 | .851 | .960 |
| Weak, blocks | .424 | .241 | .326 | .281 | .361 | .592 |
| Cap 1000, independent | .000 | .232 | .631 | .941 | .984 | 1.000 |
| Cap 1000, blocks | .000 | .394 | .552 | .709 | .776 | .993 |
| Stopped at 500, independent | .000 | .332 | .934 | 1.000 | 1.000 | 1.000 |

- **Where the gain is largest.** It appears when many maxima have similar size. With capped persistent signals and independent measurements, joint-corrected Simes rejected 0.94 against 0.23 for Hommel's correction. The authors note this compares "the cost of the two corrections in a design where neither is required", because uncorrected Simes is valid there.
- **Weak signals.** With weak uncapped signals one large maximum decides, and Bonferroni was the most powerful p-value-only test. Under block correlation, the grid harmonic merger beat joint-corrected Simes by 0.045 (paired SE 0.005).
- **Potential test.** It rejected at least as often as both corrected Simes tests and the grid harmonic merger in every signal scenario.
- **Transient signals** (cap 1000, 32 signals of mean 1): potential test 0.63, joint Simes 0.49, grid harmonic 0.03, Simes–Hommel 0.01. Plain averaging rejected at most 0.06 with caps, because evidence had decayed before the next signal arrived. The mixture of stopped averages kept the earlier evidence.
- **Path-based tests win when paths are available.** In every signal scenario, at least one of averaging and the mixture matched or beat all five p-value-only tests. The choice between them must be made in advance.
- **Code.** Python/NumPy in a `simulations` folder, with fixed seeds and an exact-arithmetic check (`exact_check.py`) of the K = 200 bound.

**Potential.**
- The bound applies to any multi-metric sequential experiment where only anytime-valid p-values are reported or a step-up procedure is wanted. Examples are A/B platforms with many metrics and multi-endpoint trials. The analyst gets a smaller, dependence-agnostic correction, justified by the protocol rather than by the correlation structure.
- The FDP-exceedance result makes anytime BH-type reporting cheap. The correction is set by the target FDP, not by K.

**Limits stated by the authors.**
- The exact κ_K is unknown for K ≥ 4.
- There is no characterisation of joint validity in terms of the joint law of the p-values, even for K = 2.
- It is unknown whether uncorrected Simes is valid in the correlated Gaussian designs.
- For expected maximum FDP the improvement is limited.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a sharp, new rate (log log K instead of log K) for a correction practitioners actually apply, built on a new and reusable proof device

**What is new.** E-process combination usually takes one of two routes: average at a common time (no correction), or treat p-values as arbitrarily dependent (Hommel). This paper finds the middle ground and pins down its first-order constant exactly. The potential inequality, a pathwise way to build stopping weights for many maxima, looks reusable beyond Simes. The paper already applies it to step-up weights, intersection tests and a maximal inequality. The point that dependence alone does not decide the correction, and that the data-revelation protocol matters too, is conceptually useful.

**Practical takeaways.**
- If your experimentation platform computes per-metric e-processes on the same users and reports always-valid p-values, check the Example 2.2 conditions. Independent users, bets fixed before each user arrives, each bet using only its own metric, and decisions on complete units are close to how many such platforms already compute per-metric e-processes. If they hold, you can replace H_K with 4/3, 3/2 or the certified 4.14 (K = 200).
- Watch the failure modes. Variance or nuisance estimates pooled across metrics within the current unit break the guarantee, as do metrics that land at different times for the same user.
- If you have the full paths and can commit in advance, averaging or stopped-average mixtures are often stronger. Use the corrected Simes or potential test when you only have p-values, need BH-style discovery sets, or signals are transient.
- For "probability FDP ever exceeds 5%" guarantees, κ_{⌈xK⌉} is a small, easy constant.

**Adoption barriers.** Beyond K = 3 you need numerically computed masses (Section G.3 gives the recursion) or the loose closed-form bound. Practitioners must reason about filtrations, which is unfamiliar. In weak-signal regimes the gain over Bonferroni or Hommel is modest or absent.

### Similar / related work

- [**Multivariate Betting: Leveraging the Covariance for Sequential Mean Testing**](2026-12-11-arxiv-multivariate-betting-sequential-mean-testing.md) (in this bank) — anytime-valid testing across several metrics on the same units, using joint betting instead of merging per-metric evidence.
- [**A General Framework for E-process Stopping Rules in Best-Arm Identification**](2026-12-03-arxiv-e-process-stopping-rules-best-arm-identification.md) (in this bank) — e-processes in adaptive sampling, the "one process moves at a time" case where this paper shows Simes needs no correction.
- [**Moving-Window FDP-Guided Adaptive Online Multiple Testing**](2026-12-15-arxiv-moving-window-fdp-online-multiple-testing.md) (in this bank) — another FDP-over-time criterion, in the online-testing-with-feedback setting.
- [**Online Control of the Family-wise Error Rate (FWER) for Multi-stage Platform Trials**](2026-11-05-arxiv-group-sequential-addis-spending-online-fwer-platform-trials.md) (in this bank) — multiplicity control under sequential monitoring in trials.
- [**Multiple comparisons: More comparisons, more problems**](2026-10-01-statsig-multiple-comparisons-more-problems.md) (in this bank) — the practitioner-level Bonferroni/BH view that this paper refines for anytime-valid metrics.
- [**Anytime-valid simultaneous lower confidence bounds for the true discovery proportion**](https://arxiv.org/abs/2505.17803) — Preusse (2025); the anytime closed-testing guarantee this paper equips with valid Simes corrections.
- [**The FDR-linking theorem**](https://arxiv.org/abs/1812.08965) — Su (2018); the fixed-sample FDP–Simes link extended here to running maxima.
- [**Admissible anytime-valid sequential inference must rely on nonnegative martingales**](https://arxiv.org/abs/2009.03167) — Ramdas, Ruf, Larsson & Koolen; the Ville's-inequality and martingale-domination background.
- [**Bringing closure to false discovery rate control: a general principle for multiple testing**](https://arxiv.org/abs/2509.02517) — Xu et al. (2026); e-value-based multiple testing via closure.
- **Carefree multiple testing with e-processes** — Tavyrikov, Goeman & de Heide (EJS 2026); the authors' earlier result that e-BH on running maxima can exceed its level (about 1.08α).
- **Combining evidence across filtrations** — Choe & Ramdas (JRSS-B 2026); adjusters that obtain validity in a larger filtration.

### Jargon buster

- **E-process** — A nonnegative running "wealth" from betting against a null hypothesis, whose expected value at any stopping time is at most one; large values are evidence against the null.
- **Anytime-valid p-value** — 1 divided by the running maximum of an e-process (capped at 1); it stays valid however often you peek or whenever you stop.
- **Common filtration / joint validity** — All e-processes remain valid even when you are allowed to stop each one based on everything observed in the experiment, not just its own path.
- **Simes' test** — Rejects the global null if the r-th smallest p-value is at most rα/K for some r; valid under independence or positive dependence, but needs a correction otherwise.
- **Hommel's correction H_K** — The harmonic number 1 + 1/2 + … + 1/K (about log K), the factor Simes' thresholds must be divided by under arbitrary dependence.
- **Potential** — A score built from how many processes have crossed each level; the paper's device for turning arrival counts into valid stopping weights and tail bounds.
- **FDP exceedance** — The event that the false discovery proportion of the reported set reaches a threshold x at some point during the experiment.
