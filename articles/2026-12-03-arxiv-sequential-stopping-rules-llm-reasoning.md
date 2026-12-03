---
id: arxiv-sequential-stopping-rules-llm-reasoning
title: "Sequential Stopping Rules for LLM Reasoning"
source: "Hunter College CUNY & Rutgers (arXiv stat.ME)"
url: "https://arxiv.org/abs/2612.04034"
published: "2026-12"
added: "2026-12-03"
category: llm-genai
tags: [self-consistency, e-processes, anytime-valid-inference, sequential-testing, test-time-compute, law-of-iterated-logarithm, gsm8k, test-supermartingales]
novelty: 3
sourced_via: "full-text fetch"
---

# Sequential Stopping Rules for LLM Reasoning

**Source:** [Hunter College CUNY & Rutgers (arXiv stat.ME)](https://arxiv.org/abs/2612.04034) · Published 2026-12 · Added 2026-12-03
**Category:** LLMs & Generative AI · **Tags:** `self-consistency`, `e-processes`, `anytime-valid-inference`, `sequential-testing`, `test-time-compute`, `law-of-iterated-logarithm`, `gsm8k`, `test-supermartingales`

## TL;DR

The paper treats "how many LLM samples or steps are enough?" as a sequential test of positive drift, with Type I error controlled at any data-dependent stopping time via Ville's inequality. It compares a closed-form **Beta-mixture e-process** with a rate-optimal **Robbins-stitched betting e-process**. Theory favours the stitched one asymptotically, but at practical sample sizes the simpler Beta-mixture is usually as good or better. On 60 GSM8K problems with Claude Haiku 4.5, both certified the plurality answer on 59/60, including one wrong answer, because self-consistency certifies the mode, not correctness.

## 1. Business context

Test-time scaling (more samples, longer context, more reasoning steps) improves quality but costs compute. The usual stopping heuristics (fixed budgets, confidence thresholds despite miscalibration, entropy-based early exit) have no error control. They can stop too early when signal is weak and waste compute when it is strong. Classical sequential analysis (Wald's SPRT, Robbins, Farrell, Lai) and modern e-processes offer stopping rules with exact finite-sample guarantees.

## 2. Technical details

- **Framework.** Evidence accumulates as Sₙ. Test H₀: no positive drift. The formal guarantees cover **self-consistency** (responses conditionally i.i.d. given the prompt, forming a leader-vs-runner-up ±1 vote stream) and a specified **PaTH-attention ensemble**. Chain-of-thought and long-context streams are explicitly treated only as motivating examples, because their increments are dependent and drift is non-stationary.
- **Beta-mixture e-process.** Instantiates the Martingale Majority Certificate of Cordero-Encinar & Duncan (2025). Boundary O(√(n log n)). Closed form, no tuning.
- **Robbins-stitched betting e-process.** Adapts the Waudby-Smith & Ramdas hedged-capital betting martingale over geometric scales (Howard et al. stitching). Attains the LIL rate O(√(n log log n)). Rate-optimal against the Farrell–Lai lower bound, but **not constant-optimal**.
- **Theory.** Validity, stopping-time bounds under the alternative, and regret versus the true SPRT oracle.
- **PaTH certificate.** A cross-context content-sensitivity test. A per-input certificate is shown to be precluded by within-context dependence and left open.

## 3. Impact — potential & realized

**Measured.**
- **Validity (null, 4,000 reps, ε = 0.05):** Type I 0.0385 (Beta) and 0.0400 (stitched). Both are mildly conservative.
- **Efficiency (paired, 2,000 reps):** both reach power ≈1. The stitched process is *worse* at small drift (−2.5% expected stopping time at θ = 0.05, −3.6% at 0.10) and better only at large drift (+6% at 0.20, +12.5% at 0.30). A grid sweep traces the reversal to mixture mass spread over too many components. Coarser grids and lighter weight decay recover a positive gain.
- **GSM8K (Claude Haiku 4.5, temp 1.0, K = 40 samples, 60 problems):** both certify 59/60. The median stop is 7 decisive votes (Beta) vs 10 (stitched), a −41% gap. Leader accuracy against gold is 59/60, and one certified plurality was wrong (135 vs gold 81). The authors flag this as a large-drift, near-unanimous regime that is "proof-of-life", not a stress test.
- **PaTH (untrained random directions, 200 contexts, L = 64):** cross-context certificate Type I 0.000, power 0.994. Cross-context variance ratio 7.4× the displacement-only reference at t = 8.

**Recommendations (authors).** Default to the Beta-mixture. Use the stitched process for large drift or very large n, and tune it. Calibrate the null reference on representative data. Report stopping times. Remember the certificate is statistical, not a correctness guarantee. Code is available on request and to be deposited.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Honest, useful engineering of known anytime-valid tools onto LLM sampling

Certified self-consistency already exists (Cordero-Encinar & Duncan). The new parts are the stitched comparison and the candid finding that asymptotic optimality does not pay at the n practitioners use. That is a familiar lesson for anyone who has run sequential A/B tests, and it is good to see it measured. The GSM8K run barely exercises the method because pluralities are near-unanimous. The interesting regime is ambiguous tasks with near-tie votes, which the authors defer. For DS teams the transferable point is the "mode ≠ correct" warning: stopping rules save compute but certify only consistency, so they need a separate correctness evaluation.

### Similar / related work

- [**Certified self-consistency: Statistical guarantees and test-time training for reliable reasoning in LLMs**](https://arxiv.org/abs/2510.17472) (Cordero-Encinar & Duncan). The Martingale Majority Certificate this paper's Beta-mixture instantiates.
- [**Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing**](2026-11-24-arxiv-transport-safe-llm-agent-evaluation-judge-error.md) (in this bank). Another anytime-valid procedure applied to LLM evaluation.
- [**A General Framework for E-process Stopping Rules in Best-Arm Identification**](2026-12-03-arxiv-e-process-stopping-rules-best-arm-identification.md) (in this bank). E-process stopping rules for choosing the best arm, a sibling use of the same machinery.

### Jargon buster

- **Self-consistency** — sample an LLM several times and take the most common answer.
- **E-process / test supermartingale** — a running "wealth" that, under the null, has expected value at most 1 at any stopping time; stop when it exceeds 1/ε.
- **Ville's inequality** — bounds the chance a nonnegative supermartingale ever exceeds 1/ε by ε, which makes peeking safe.
- **Law of the iterated logarithm (LIL) rate** — the smallest possible growth of a valid boundary, √(n log log n).
- **Drift θ** — average per-vote evidence; near-unanimous votes mean large drift and fast stopping.
