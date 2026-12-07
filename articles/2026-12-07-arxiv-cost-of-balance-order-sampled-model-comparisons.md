---
id: arxiv-cost-of-balance-order-sampled-model-comparisons
title: "The Cost of Balance in Order-Sampled Model Comparisons"
source: "TU Darmstadt (arXiv stat.ME, Ricardo Fitas)"
url: "https://arxiv.org/abs/2612.04425"
published: "2026-12"
added: "2026-12-07"
category: statistical-modeling
tags: [llm-evaluation, multiple-choice, option-order-bias, latin-squares, williams-design, minimax-design, finite-population-sampling, variance-reduction, paired-comparison, preregistration]
novelty: 4
sourced_via: "full-text fetch"
discovered_via: "backlog stub (catalog.json)"
---

# The Cost of Balance in Order-Sampled Model Comparisons

**Source:** [TU Darmstadt (arXiv stat.ME, Ricardo Fitas)](https://arxiv.org/abs/2612.04425) · Published 2026-12 · Added 2026-12-07
**Category:** Statistical Modeling · **Tags:** `llm-evaluation`, `multiple-choice`, `option-order-bias`, `latin-squares`, `williams-design`, `minimax-design`, `finite-population-sampling`, `variance-reduction`, `paired-comparison`, `preregistration`

## TL;DR

When two LLMs are compared on multiple-choice benchmarks and each question can only be shown in k of the n! answer orders, which orders should they share? The paper treats this as finite-population design and shows that exact balance has a price. With n options and n shared orders, every position-balanced design has worst-case variance of at least (n−2)/(n²−3n+1) times one random order. Adding directed-adjacency balance can push the worst case all the way to 1 (no variance reduction). On seven four-option panels, eight precedence-balanced orders match the precision of 15–18 uniformly sampled orders. A preregistered calibration pilot for choosing the design did not beat simply always using precedence balance once its calibration calls were charged.

## 1. Business context

- LLM accuracy on multiple-choice benchmarks depends on the order the answers are shown in. Evaluators who want the "all-order" accuracy gap between two models can't afford all n! orders (24 at four options, 120 at five), so they sample a few, often with cyclic rotations or Williams (row-complete Latin square) schedules that balance position and adjacency.
- The target is Δ, the mean over questions of model A's correctness minus model B's, averaged over all n! orders. Both models share an independently drawn block of k distinct orders per question. Each order has inclusion probability k/n!, so the estimate is unbiased; the design question is only about variance.
- The paper's point: balance removes the variance of the features it balances, but it also restricts which orders can be seen together. An order effect that depends on a relation the balanced block holds constant (e.g. "these two answers sit in mirrored slots") keeps all its variance. Six calls that balance position and adjacency can have the same variance as one uniform draw.

## 2. Technical details

- **Risk measure.** For one item with correctness-difference profile d over all orders, R_D(d) = Var(block mean) / v(d), where v(d) is the variance over all n! orders. R = 1 means "as good as one random order". Minimax risk = best achievable worst case over profiles.
- **Theorem 1 (position balance, k = n).** For every n ≥ 4, every position-balanced design with uniform order marginals has a correctness difference, depending only on the slots of two options, with risk ≥ L_n = (n−2)/(n²−3n+1). This exceeds the unrestricted optimum (n!−n)/(n(n!−1)). Explicit samplers (mixtures of two Latin squares) attain L_n for 6 ≤ n ≤ 10, n = 12, and every n = 2p with prime p ≥ 131, so L_n is the exact minimax risk there. Example: at n = 12, two squares mixed with probabilities 23/109 and 86/109 attain 10/109.
- **Theorem 2 (connectivity).** Connect two orders if they can appear in the same allowed block. Minimax risk equals 1 if and only if this graph is disconnected. At six options, exactly 2 of 9,408 reduced Latin squares are row-complete; their rows generate a subgroup of size 24, splitting the 720 orders into 30 components. The indicator "two given options occupy opposite slots" (mean 1/5) keeps all its variance, so requiring adjacency raises the optimum from 4/19 to 1 (a factor of 4.75).
- **Minimax table (k = n).** Position balance / with adjacency: n=4 1/2 / 1; n=5 9/25 / [7/15, 0.47087]; n=6 4/19 / 1; n=7 5/29 / full coverage infeasible; n=8 6/41 / [69/280, 1); n=9 7/55; n=10 8/71. At five options the relative cost of maximum adjacency is at least 8/27 (≈29.6%).
- **Four options across budgets (Theorem 3).** Unrestricted / position / +precedence / +adjacency: 4 calls 5/23, 1/2, 3/4, 1; 8 calls 2/23, 1/7, 2/11, 2/5; 12 calls 1/23, 1/14, 1/11, 1/6; 16 calls 1/46, 1/28, 1/22, 1/10; 24 calls 0 for all. At eight calls, only 15 blocks satisfy all three constraints (unions of two of the six Williams blocks); pairing two disjoint four-call precedence blocks gives 3/14 against the optimized 2/11.
- **Exact fixed-panel test.** Let E_P be the profile energy left after projecting out constant, position and precedence features, and E_W the energy retained by within-Williams-block means. The eight-call MSEs are (2/11)E_P/(24N²) and (2/5)E_W/(24N²), so adjacency beats precedence exactly when E_W/E_P < 5/11 (45.45%).
- **Sparse calibration.** An unbiased estimate of the design risk difference from eight shared orders per labeled calibration question (one signed contrast from two Williams blocks plus six that adjacency removes); choose adjacency if the mean is positive.
- **Experiments.** Qwen2.5-3B vs SmolLM3-3B (Q4_K_M, one RTX 4060 Ti) on all 24 orders: 992 questions each from MMLU, LogiQA 2.0 and HellaSwag (95,232 calls for the first two). A preregistered HellaSwag run with Qwen2.5-1.5B-Instruct vs Granite-3.3-2B-Instruct on 6,144 items. A prospective transfer test on ARC-Challenge, OpenBookQA, Cosmos QA and RACE (896 questions). CommonsenseQA with five options (192 questions, 46,080 calls). Few-shot demonstration ordering on SST-2 and AG News. Four-option certificates verified in Lean 4; code at github.com/ricardofitas/cost-of-balance.

## 3. Impact — potential & realized

**Measured.**
- *Budget equivalence:* eight precedence-balanced calls match a precision that needs 16 (HellaSwag, MMLU, ARC-Challenge, Cosmos QA, OpenBookQA), 15 (LogiQA) or 18 (RACE) uniformly sampled orders. Against eight randomized rotations and reversals, precedence wins on five panels, ties on RACE (0.0%) and loses on HellaSwag (−2.3%).
- *Preregistered HellaSwag (1.5B/2B):* full-order accuracies 44.15% vs 37.90%. Williams had lower point MSE than all four comparators (gains 5.61% vs ordinary cyclic, 2.12% vs all balanced, 2.69% vs position minimax, 1.17% vs precedence minimax), but the frozen rule ruled out joint superiority at the 5% practical margin.
- *Matched 3B, four calls, Williams vs precedence minimax:* MMLU −3.41%, LogiQA +2.32%, HellaSwag −0.25%; Williams beat cyclic by 12.20%, 20.57% and 6.66%. No rank reversals across the discrete block distributions on MMLU/LogiQA.
- *Doubling to eight calls:* Williams vs precedence becomes −7.99% (HellaSwag), −9.68% (MMLU), −1.69% (LogiQA). All three residual shares (49.09%, 49.85%, 46.22%) exceed 5/11, consistent with the threshold. Doubling cuts precedence MSE by 61.58–62.87% (exactly 60% for Williams and unrestricted sampling).
- *Prospective design selection:* precedence had lower held-out MSE on all four transfer panels (W gains −3.02% to −8.27%; only OpenBookQA's interval excludes zero). The registered pilot picked precedence all four times, but repeating its order draws gives a correct choice only 49.6–63.8% of the time, and charging calibration questions to the budget raised full-panel MSE by 4.50–7.39% over fixed precedence.
- *CommonsenseQA (5 options):* maximum adjacency 1.29% lower MSE than position minimax (95% CI −0.14% to +2.75%); ordinary cyclic was worst (10.851 vs ~10.0–10.15 ×10⁻⁵).
- *Demonstration order:* precedence gave 21.66% (SST-2) and 31.82% (AG News) higher MSE than rotations and reversals.

**Potential.** A design table for evaluators: pick a certified position template and relabel it if you need a worst-case guarantee; balance a specific order effect only if independent evidence says it exists. The author lists open problems: multi-budget curves at five or more options, L_n outside the proved sizes, and the five-option adjacency optimum.

**Stated limits.** Benchmark results depend on the frozen prompts, 3B-scale checkpoints and scoring rules; overlap with training corpora is unknown; retrospective diagnostics on 17 earlier panels found no rule based on prompt type or model scale that predicted which design wins.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Classical design theory gives a sharp answer to a messy LLM-eval habit

Williams squares and balanced sampling are decades old, but nobody had put a price on balance for a paired LLM accuracy gap. The paper gives exact minimax bounds, a clean connectivity criterion for when balance kills all variance reduction, and an unusually honest empirical section in which its own adaptive selector fails to pay for itself. For a data scientist running model bake-offs on multiple-choice evals, the practical takeaways are simple. Share the same order samples across both models (it's a paired design). Don't assume "more balanced" is better. Eight precedence-balanced orders per question is a strong default that roughly halves the calls needed for a given precision. The heavy group-theory proofs will limit how many people read past the abstract, but the tables are directly usable.

### Similar / related work

- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — also budget-planning for LLM eval precision, but over clustered problem sources (design effect) rather than answer orders.
- [**Statistical Detection of Positional Bias in LLM-Based Recommender Systems**](2026-11-04-arxiv-statistical-detection-positional-bias-llm-recommender.md) (in this bank) — tests whether position effects exist (chi-square and permutation tests); this paper takes such effects as given and designs samplers to average over them.
- [**One bias score, two factors: How mitigations affect option bias in multiple-choice evaluation**](https://arxiv.org/abs/2610.20993) — Ok et al. (2026), cited as evaluating position-balanced schedules on flip rates and pooled choices.

### Jargon buster

- **Latin square / position balance** — a set of n orders in which every option appears in every slot exactly once.
- **Williams design (row-complete Latin square)** — a Latin square in which every ordered pair of options is also adjacent exactly once; borrowed from crossover trials, where it balances carryover effects.
- **Precedence balance** — each option appears before each other option equally often across the sampled orders.
- **Minimax risk** — the best variance a design can guarantee against the worst possible pattern of order effects.
- **Finite-population target** — the quantity of interest is an average over a fixed, enumerable set (here all n! orders), so sampling without replacement and inclusion probabilities matter.
- **Paired comparison** — both models are scored on the same sampled orders, so shared order effects cancel in the difference.
