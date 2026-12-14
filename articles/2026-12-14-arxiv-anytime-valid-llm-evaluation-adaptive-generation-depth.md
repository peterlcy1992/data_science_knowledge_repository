---
id: arxiv-anytime-valid-llm-evaluation-adaptive-generation-depth
title: "Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth"
source: "arXiv (stat.ME) — Tatiana Bielakova (ETH Zurich)"
url: "https://arxiv.org/abs/2612.17256"
published: "2026-12"
added: "2026-12-14"
category: statistical-modeling
tags: [llm-evaluation, e-processes, anytime-valid-inference, agrapa, clustered-data, cluster-sampling, breadth-depth-tradeoff, cost-optimal-allocation, humaneval]
novelty: 3
sourced_via: "full-text fetch"
---

# Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth

**Source:** [arXiv (stat.ME) — Bielakova](https://arxiv.org/abs/2612.17256) · Published 2026-12 · Added 2026-12-14
**Category:** Statistical Modeling · **Tags:** `llm-evaluation`, `e-processes`, `anytime-valid-inference`, `agrapa`, `clustered-data`, `cluster-sampling`, `breadth-depth-tradeoff`, `cost-optimal-allocation`, `humaneval`

## TL;DR

When comparing two LLMs you often sample several generations per task — but generations from the same task are clustered, not independent. This workshop paper (E-values: From Statistics To ML) runs a sequential paired comparison as a task-level aGRAPA e-process, chooses how many generations to draw per task ("depth") from completed tasks only so validity is kept, and connects the classical cost-optimal cluster-sampling rule to e-value growth. On HumanEval, data-driven depth policies were within ~1 percentage point of the best fixed depth chosen in hindsight, and a 25-task pilot was nearly as good as continuous adaptation.

## 1. Business context

- LLM evaluations commonly draw repeated generations per prompt; prior studies report intracluster correlation of 0.3–0.7 under repeat prompting, so treating generations as independent overstates the evidence.
- Under a fixed budget: more generations reduce within-task uncertainty, more tasks reduce between-task uncertainty. The right balance depends on the costs of opening a task (c₀) vs sampling a generation (c₁) and on the two variance components.

## 2. Technical details

- **Test.** Tasks g are independent; paired outcome X_gi = S^A_gi − S^B_gi ∈ [−1, 1]. H₀: Δ ≤ Δ₀ vs H₁: Δ > Δ₀ with Δ = E[θ_g]. Average the J_g generations per task into Y_g(J_g) and make one bounded aGRAPA update per task: E_G = ∏(1 + λ_g(Y_g(J_g) − Δ₀)). Because J_g and λ_g use only completed tasks, the process stays anytime-valid. Var(Y_g(J)) = τ² + σ²/J (between- plus within-task variance).
- **Depth rules.** With cost C(J) = c₀ + c₁J, the classical variance-minimizing depth J*_general = √((c₀/c₁)(σ²/τ²)) = √((c₀/c₁)(1 − ρ)/ρ) also maximizes local log-growth per unit cost (Proposition 1). An **effect-aware** depth J*_EA = J*_general·√(τ²/(τ² + δ²)) accounts for the effect size δ; the two are similar near the null, and the general rule's efficiency loss is O((δ/τ)⁴). Larger model differences favour more tasks; more within-task variation or higher task-opening costs favour more generations per task.
- **Simulation.** The rules have similar median evidence efficiency when δ/τ ≤ 0.5; at δ/τ = 2 the effect-aware-to-general evidence ratio falls from 1.25 at c₀/c₁ = 1 to 1.03 at c₀/c₁ = 100.
- **HumanEval.** 164 tasks; base vs Python variants of CodeLlama-7B/13B/34B; 50 recorded generations per task and model (temperature 0.2, top-p 0.95), 40 used. Cost ratios c₀/c₁ ∈ {1, 5, 10, 20, 50, 100} are **design scenarios, not measured costs**. Six comparisons kept after 200 discovery orderings; results on 1,000 separate validation orderings. Pilot: first 25 tasks at J = 10.

## 3. Impact — potential & realized

**Measured (HumanEval, six comparisons):**
- All four data-driven policies (adaptive/pilot-fixed × general/effect-aware) stayed within about 1.1 pp of rejection probability and 1.5 pp of budget in decision cost of the validation-best fixed depth.
- Badly chosen fixed depths hurt: at c₀/c₁ = 10, J = 1 had a 7.6 pp rejection shortfall and J = 40 a 26.5 pp shortfall; the best fixed depth was J = 5 at c₀/c₁ = 10 and J = 10 at c₀/c₁ = 50.

**Author's limitations:** one benchmark, hypothetical cost ratios; assumes independent tasks and exchangeable generations within tasks. Recommendation: the general rule as a default, effect-awareness when model separation is large relative to between-task variation.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Old cluster-sampling wisdom, correctly ported to sequential LLM evals

The √(c₀σ²/c₁τ²) rule is textbook two-stage sampling; the contribution is showing it's also the right rule for e-value growth and wiring it into an anytime-valid paired comparison. The practical headline is reassuring and cheap to adopt: run a small pilot, estimate the ICC, fix the depth, and you lose very little. Most eval teams simply pick "5 samples per prompt" without reference to cost — this gives them a principled number.

### Similar / related work

- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — variance-component planning for LLM evals, fixed-sample.
- [**Anytime-Valid Inference in Linear Models with Clustered Outcomes**](2026-10-20-arxiv-anytime-valid-clustered-linear-models.md) (in this bank) — anytime validity with clustered data.
- [**Estimating means of bounded random variables by betting**](https://arxiv.org/abs/2010.09686) — Waudby-Smith & Ramdas; the betting framework behind aGRAPA.

### Jargon buster

- **aGRAPA** — An approximate growth-rate-adaptive betting strategy for building e-processes from bounded data.
- **Generation depth** — How many responses you sample from a model per evaluation task.
- **Intracluster correlation (ρ)** — Share of total variance that's between tasks; high ρ means extra generations of the same task add little.
- **Predictable** — Chosen using only data from earlier tasks, which keeps the e-process valid.
