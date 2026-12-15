---
id: arxiv-correlation-mirage-benchmark-tail-dependence
title: "The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs"
source: "arXiv (cs.CL) — Raj Firke (Red Hat) & Rajeswari Kannan"
url: "https://arxiv.org/abs/2612.19047"
published: "2026-12"
added: "2026-12-15"
category: llm-genai
tags: [llm-evaluation, benchmarks, copulas, tail-dependence, spearman, open-llm-leaderboard, benchmark-redundancy, range-restriction, emnlp-2026]
novelty: 3
sourced_via: "full-text fetch"
---

# The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs

**Source:** [arXiv (cs.CL) — Firke & Kannan](https://arxiv.org/abs/2612.19047) · Published 2026-12 · Added 2026-12-15
**Category:** LLMs & Generative AI · **Tags:** `llm-evaluation`, `benchmarks`, `copulas`, `tail-dependence`, `spearman`, `open-llm-leaderboard`, `benchmark-redundancy`, `range-restriction`, `emnlp-2026`

## TL;DR

Benchmark suites often drop a benchmark that correlates highly (Spearman ρ > 0.8) with another. Using 4,497 models from the Open LLM Leaderboard v2, the authors show that pairs with ρ > 0.73 can have near-zero or reversed ranking agreement among the top models: conditional Spearman falls 50–97% at the top 5%, and BBH × MUSR goes from 0.73 to −0.52. 7 of the 15 pairs are best fit by a Frank copula, which has zero asymptotic tail dependence. The paper proposes a three-step screen: compute conditional Spearman above the 80th percentile, and flag the pair if it falls below half the global ρ. Accepted at EMNLP 2026.

## 1. Business context

Practitioners pruning evaluation suites, and teams choosing which leaderboard numbers to trust for model selection, routinely treat highly correlated benchmarks as redundant. The paper argues that this throws away exactly the information that separates frontier models, which are the ones being deployed. Among the top 20 models on MATH vs MMLU-Pro (ρ = 0.84), 54% of head-to-head comparisons produce opposite rankings.

## 2. Technical details

- **Data.**
  - Open LLM Leaderboard v2: 6 benchmarks, 15 pairs, 4,497 models, deduplicated to 779 models / 714 base-model families.
  - Replications: BenchPress (316 benchmarks, 398 pairs, n = 25–158) and kensho/WILD (27 benchmarks, 65 independent-organisation models).
- **Conditional Spearman (ρ_up).** Spearman ρ among models above a percentile on *either* benchmark (union conditioning).
- **Copula fits.** Several copula families are fitted to rank-transformed scores, and families are compared by BIC (ΔBIC up to 585). The candidate set was also expanded to 30+ families as a robustness check.
- **Upper tail dependence.** λ_U = lim P(U₁ > u | U₂ > u). The Frank copula has λ_U = 0 despite strong association in the bulk.
- **Nonparametric check.** Empirical tail concentration at the 5th percentile ranges from 0.06 (IFEval × MUSR) to 0.61 (BBH × MMLU-Pro).
- **Robustness.**
  - Cluster bootstrap at base-model-family level: ≥96% stability for two of the three headline pairs.
  - Effective sample size n_eff = 390, p < 0.001.
  - 11 of 15 pairs give identical conclusions at thresholds from the 70th to the 95th percentile.
  - Calibrated Gaussian, Student-t and permutation null simulations are used to rule out ceiling effects, range restriction and Berkson's paradox.
- **Protocol.**
  1. Screen pairs with ρ > 0.7.
  2. Compute conditional Spearman above the 80th percentile; flag the pair if it is below 0.5·ρ.
  3. Keep both benchmarks or run the copula analysis.

  A step 3b diagnoses noise vs specialisation: if every pairing of a benchmark collapses, suspect noise; if the collapse is selective, suspect genuine specialisation.

## 3. Impact — potential & realized

**Realized.**
- 47% of OLLM v2 pairs (7/15) are best fit by Frank copulas. Across datasets the Frank share is 38–47%.
- Conditional Spearman collapses by a mean of 58% in WILD.
- No scalar measure (Spearman, distance correlation, mutual information) detects the split between bulk and tail.

**Limitations (stated).**
- OLLM v2 has only 6 benchmarks, all reasoning/knowledge-focused.
- λ_U = 0 is a parametric claim; the finite-n nonparametric estimate can't separate "exactly zero" from "small".
- The mechanism (capability specialisation vs training data) is open.
- A classical-test-theory explanation (near-ceiling noise attenuating correlations) is argued against but not fully ruled out.

**Potential.** A cheap diagnostic for any metric suite, not only LLM benchmarks, where decisions are made at the top of the distribution.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a classic statistical lesson (restriction of range / tail dependence), well applied to LLM benchmarks

Selecting on the top of a distribution shrinks correlations; psychometricians call it range restriction. The authors are aware of this and use calibrated nulls to argue the collapse exceeds what restriction alone produces, and that it is selective across pairs. The practical message is right: ranking decisions among strong models should rely on metrics that disagree *at the top*, not on global correlation matrices.

Data scientists will recognise the same trap in offline metric suites for recommenders or search. Two metrics can correlate across all candidate models yet disagree on the shortlist you actually choose between. The 80th-percentile check is a one-liner worth adding.

### Similar / related work

- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — another statistical caution about reading the top of a leaderboard.
- [**What a Forecasting Leaderboard Can Establish: Resolution Reporting for Zero-Shot Time-Series**](2026-11-25-arxiv-forecasting-leaderboard-resolution-zero-shot-time-series.md) (in this bank) — what leaderboard differences can and cannot resolve.
- **Embrechts, McNeil & Straumann (2002), "Correlation and dependence in risk management"** — the classic argument that correlation misleads about tails.

### Jargon buster

- **Copula** — A function describing how two variables depend on each other, separated from their individual distributions.
- **Tail dependence (λ_U)** — The probability that one variable is extreme given that the other is, in the limit. It is zero for a Frank copula even when the overall correlation is high.
- **Conditional Spearman** — Rank correlation computed only among the top performers.
- **Range restriction** — Correlations shrink when you look only at a narrow, selected slice of the data.
