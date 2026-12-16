---
id: arxiv-are-llm-rankers-worth-it-financial-retrieval
title: "Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks"
source: "arXiv (cs.IR) — Hu, Pham & Kim (University of Houston)"
url: "https://arxiv.org/abs/2612.23681"
published: "2026-12"
added: "2026-12-16"
category: search-ranking
tags: [llm-reranking, cross-encoder, minilm, fine-tuning, financial-retrieval, fiqa, finagentbench, incomplete-labels, first-stage-recall, inference-cost, hard-negatives, lora]
novelty: 3
sourced_via: "full-text fetch"
---

# Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval Tasks

**Source:** [arXiv (cs.IR) — Hu, Pham & Kim (University of Houston)](https://arxiv.org/abs/2612.23681) · Published 2026-12 · Added 2026-12-16
**Category:** Search & Ranking · **Tags:** `llm-reranking`, `cross-encoder`, `minilm`, `fine-tuning`, `financial-retrieval`, `fiqa`, `finagentbench`, `incomplete-labels`, `first-stage-recall`, `inference-cost`, `hard-negatives`, `lora`

## TL;DR

The authors ask whether paying for query-time LLM reranking is justified, and argue the answer depends on two things: whether relevant evidence reaches the candidate set, and whether reliable labels exist. On open-corpus FiQA, fine-tuning a 22M-parameter MiniLM reranker barely moves nDCG@10 (best 0.351 vs 0.347 pretrained), and in the published PRISM ablation the gain comes from a stronger embedding retriever, not GPT-5 reranking. On FinAgentBench, where every passage of a filing is expert-graded, a pipeline of three fine-tuned MiniLM models placed 2nd of 50 teams (nDCG@5 0.723), above the GPT-5-based PRISM (0.712). It runs in about 1 s per question with no API fees, against PRISM's 84.6 s and $0.146.

## 1. Business context

- **Setting.** Financial document retrieval supports compliance, risk analysis and investment research, where systems must find evidence in long, structured documents such as SEC filings.
- **The cost question.** LLMs can judge relevance without task-specific training, but query-time inference is costly and "its outputs can vary across runs". Compact MiniLM bi-encoders and cross-encoders can instead learn relevance offline from labels and score passages "efficiently and deterministically".
- **The hypothesis.** Whether LLM rankers are worth their cost depends on (a) **evidence accessibility**: how often relevant passages are in the candidate set at all, and (b) **supervision quality**: how completely the training data is labelled.
- **Why two benchmarks.** The two benchmarks differ on both axes:

| | FiQA (BEIR) | FinAgentBench |
|---|---|---|
| Task | Answer retrieval | Evidence retrieval (plus document-type ranking) |
| Candidates | Open corpus, 57,638 passages | One filing, median 143 passages |
| Labels | Relevant only (median 2 per query) | Every candidate graded by experts |
| Relevance | Binary | Graded 0–2 (passages), 0–4 (document types) |
| Metric | nDCG@10 | nDCG@5 |

- **For a data scientist.** This is really a paper about *where to spend an evaluation and modelling budget*. Measure first-stage recall and label completeness before deciding whether a costly reranker, more labels, or a better retriever is the right investment.

## 2. Technical details

**Study I: FiQA (open corpus).**
- **Data.** BEIR FiQA: 5,500 train, 500 dev and 648 test queries. 550 training queries are held out for validation, leaving 4,950.
- **Candidates.** BM25 top 100 per query; every run reranks the same candidates.
- **Model.** Pretrained `ms-marco-MiniLM-L-6-v2` cross-encoder (about 22M parameters, trained on MS MARCO).
- **Grid.** Full fine-tuning versus LoRA at ranks 4, 8 and 16, on 50, 200, 500, 2,000 and 4,950 training queries, with seeds 42 and 123 (40 adapted runs).
- **Training.** Binary cross-entropy on each positive with up to four BM25 negatives; AdamW, batch 32, at most 10 epochs, early stopping on validation nDCG@10. Learning rates 2×10⁻⁵ (full) and 10⁻⁴ (LoRA on query and value projections).
- **Leakage fix.** The original training code also used validation and test labels when choosing negatives. The authors reran full fine-tuning at 50, 500 and 2,000 queries with training labels only, verified no held-out label reached training, and locked checkpoints before testing.
- **Label diagnostics.** 24.7% of test queries have no labelled relevant passage in the BM25 top 100. 98.7% of BM25 top-100 candidates are unlabelled, and 90.7% of a fine-tuned reranker's top 10 are unlabelled.

**Study II: FinAgentBench (within one filing).** Three compact MiniLM models, all fine-tuned on the benchmark's expert labels; "no LLM is used at inference".
- **Document-type ranker.** A bi-encoder from `multi-qa-MiniLM-L6-cos-v1` ranks five types (10-K, 10-Q, 8-K, DEF 14A, earnings reports) by cosine similarity to the question. Each type is represented by its identifier alone. Training has two phases: contrastive loss with in-batch negatives (types graded 2 or higher as positives), then a margin-MSE loss that matches score gaps to expert-grade gaps, so the model learns the full ordering.
- **Hybrid passage retriever.** A bi-encoder (same checkpoint) trained with in-batch negatives on up to three relevant passages per question from anywhere in the filing. Passages are split into 400-token sub-passages with a 50-token overlap. Each sub-passage is ranked by the dense model and by BM25L with a finance-specific tokenizer that keeps dollar amounts, percentages, tickers and form IDs intact. The two rankings are fused with reciprocal rank fusion (k = 60), each passage takes its best sub-passage score, and the top 140 passages are kept.
- **Cross-encoder reranker.** From `ms-marco-MiniLM-L-6-v2`, trained with a pairwise margin loss in two steps:
  - **Step 1, focused training:** pairs only from the first 80 passages of each filing, where relevant passages are about 1.7× denser (6.7% vs 3.9%). At most 5 negatives per positive and 50 pairs per question.
  - **Step 2, light refinement:** each epoch the current model re-scores training passages, and irrelevant ones above the 75th percentile become hard negatives (ANCE-style). They are mixed with easy negatives and run on only about 1% of training questions.
- **Inference.** Each of the 140 candidates is represented by up to five sub-passages; a passage takes its highest score and the top 5 are returned.
- **Setup.** Kaggle release: 4,986 document-ranking and 18,855 passage-ranking training examples, with 5% held out for validation. Final results come from the official private leaderboard (200 document and 200 passage queries). The public leaderboard was "not used for training, checkpoint selection, or tuning". Training all three models takes about 1 h on a single RTX 4080.

## 3. Impact — potential & realized

**FiQA: fine-tuning does not reliably help.**
- **Baselines.** BM25 scores 0.236 nDCG@10 and the pretrained cross-encoder 0.347.
- **Best configuration.** Full fine-tuning on all 4,950 queries reaches 0.351 (0.363 and 0.340 for the two seeds). Several configurations fall below 0.347. Full-data runs improve 170 of 648 test queries and hurt 163. The paired-bootstrap 95% CI of the mean change, [−0.008, 0.016], includes zero.
- **A dip, not leakage.** The dip at 200–500 queries also shows up in the leakage-free rerun (0.349, 0.317, 0.347 at 50, 500 and 2,000 queries), so "label leakage does not explain them". The authors' readings of why are explicitly "tentative".
- **Not only a retrieval problem.** Fine-tuning still does not help on queries whose top 100 *does* contain a labelled relevant passage (0.421–0.465 vs 0.461 pretrained). Incomplete labels are offered as a possible cause, but "we did not test these explanations directly".

**FiQA: retrieval matters more than reranking.**

| System | nDCG@10 | Recall@100 |
|---|---|---|
| Pretrained MiniLM (22M) on BM25 top 100 | 0.347 | 0.539 |
| LiT5 base (220M) / RankZephyr (7B) / LiT5 XL (3B), published, BM25 candidates | 0.365 / 0.387 / 0.417 | (BM25) |
| PRISM ablation: text-embedding-3-small retriever | 0.550 | 0.778 |
| + Cohere rerank-v4.0-fast | 0.626 | 0.812 |
| + GPT-5 reranking | 0.624 | 0.831 |

Candidate pools are "not verified to match across studies, so these comparisons are indicative".

**FinAgentBench (official private leaderboard, nDCG@5, 50 teams).**

| Rank | Team | Approach | nDCG@5 |
|---|---|---|---|
| 1 | memex | LLMs + fine-tuned embedder (five LLMs, 65 agents) | 0.72497 |
| 2 | Authors | 3 fine-tuned MiniLM | 0.72328 |
| 3 | PRISM | Training-free LLM | 0.71181 |
| 12 | DanT | Multi-stage LLM pipeline | 0.68571 |
| – | Organizer baseline | Sample submission | 0.58068 |

- **Fine-tuning effect (validation).** Passage nDCG@5 rises from 0.322 to 0.688 and document-type nDCG@5 from 0.70 to 0.91. The authors note the pretrained pipeline used depth 80, not 120, so this "does not isolate fine-tuning". Retriever recall at depth 120 goes from 0.928 to 0.949 (0.964 at 140).
- **Reranker steps.** Step 1 alone scores 0.655 nDCG@5 and Step 2 refinement 0.688. Refining on all training questions instead of about 1% *lowered* nDCG@5 by 0.007.
- **LLM descriptions.** Adding LLM-written descriptions of each filing type did not help: 0.68 vs 0.70 pretrained, both 0.91 after fine-tuning.
- **Cost.** About 1 s per question on an RTX 4080, or at most 3.5 s on a free Kaggle T4 (693 s for 200 questions including model loading), with $0 API cost. PRISM's submitted GPT-5 configuration takes 84.6 s and $0.1462 per question through Azure-hosted APIs; its cheapest reported configuration (gpt-oss-120b) takes 15.4 s and $0.0083. PRISM's latencies include service and network overhead, so the comparison is "end-to-end deployment cost rather than a hardware-matched comparison".
- **Not a statistical win.** PRISM's nine submissions of the same configuration span 0.70491–0.71818. That range (0.01327) exceeds the gap between PRISM's selected submission and the authors' (0.01147), so the comparison is "descriptive rather than evidence of statistical superiority".
- **Where LLMs do help.** Within PRISM, the LLM step improves on a dedicated reranker for FinAgentBench passages (0.613 vs 0.546 nDCG@5). The authors' guidance is that "without such labels, LLM reranking is likely the stronger choice".

**Order of investment the authors propose.** First measure first-stage recall. If relevant evidence rarely reaches the candidate set, improve retrieval. If retrieval is not the bottleneck and expert labels exist, try fine-tuning compact rankers before LLM reranking.

**Stated limitations.** Only two benchmarks, which differ in many ways besides the two hypothesised factors, so the comparison "cannot isolate either factor". The experiments use few seeds, one fine-tuning recipe, and published rather than matched LLM baselines.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — no new model, but a well-controlled cost-versus-quality audit with a useful decision rule

**What's worth taking away.**
- **Nothing new methodologically.** MiniLM cross-encoders, RRF hybrid retrieval, margin-MSE and ANCE-style hard negatives are all standard.
- **The value is the framing and the honesty.** The paper does three things many LLM-reranking papers skip:
  - it reads a competitor's own ablation to show where the gain actually came from (the retriever, not GPT-5);
  - it reports and fixes its own label leakage;
  - it concedes the leaderboard margin is inside the LLM pipeline's run-to-run noise.
- **A practical heuristic.** "Check recall, then check label completeness, then decide whether to pay for LLMs" is a decision rule worth keeping, and it mirrors the recall-ceiling argument other recsys papers make.

**Where I'd push back.**
- **The hypothesis is suggestive, not tested.** The two benchmarks also differ in corpus type (community Q&A vs filings), query style and metric, so "accessibility and supervision" is one of several plausible explanations. The authors say as much. The obvious experiment, removing most FinAgentBench labels and re-running, is left as future work.
- **The FiQA result may be an evaluation artefact.** With 98.7% of candidates unjudged, flat FiQA results could partly mean that fine-tuning *is* helping but the labels can't credit it. FiQA is a weak test of "does fine-tuning work" for that reason.
- **The cost comparison has an unpriced side.** The $0 vs $0.146 per query is real, but the compact pipeline depends on expert grades for 18,855 passage-ranking and 4,986 document-ranking training examples that someone paid for. A fair total cost of ownership would amortise that labelling. For a team without such labels, the authors' own advice points the other way.

**Who should use this.** Teams building retrieval-augmented systems over regulated documents (finance, legal, compliance), where determinism and reproducibility matter as much as cost.

### Similar / related work

- [**The Recall Ceiling of LLM Recommendation Reranking**](2026-09-28-arxiv-recall-ceiling-llm-reranking.md) (in this bank) — the same "a reranker can't rank what retrieval never surfaced" argument, made for recommendation evaluation.
- [**Using Small Language Models to Serve More Relevant DoorDash Search Ads**](2026-09-16-doordash-small-language-models-search-ads.md) (in this bank) — the industrial counterpart: an LLM is used offline for labels while a compact model serves online.
- [**Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking**](2026-10-19-arxiv-jev-llm-judge-reranker-portuguese-ir.md) (in this bank) — the opposite case, where LLM reranking of BM25 candidates gives large lifts.
- [**RankZephyr: Effective and Robust Zero-Shot Listwise Reranking is a Breeze!**](https://arxiv.org/abs/2312.02724) — the 7B open listwise LLM reranker whose published FiQA score (0.387) the paper uses as a reference point.
- [**PRISM: Prompt-refined In-context System Modeling for Financial Retrieval**](https://aclanthology.org/2026.emnlp-industry.99/) — the training-free LLM pipeline (EMNLP 2026 Industry) whose published ablation and cost tables the paper reanalyses.

### Jargon buster

- **Cross-encoder reranker** — A model that reads the query and a passage together and outputs one relevance score. It is more accurate than embedding similarity but too slow to run over a whole corpus, so it rescores a short candidate list.
- **First-stage recall (Recall@k)** — The share of relevant passages that make it into the top-k candidates handed to the reranker. It caps what any reranker can achieve.
- **Unjudged / incomplete labels** — Candidates nobody has labelled. Treating them as irrelevant can mislabel true positives as negatives in training and hide real gains in evaluation.
- **Reciprocal rank fusion (RRF)** — Combines several rankings by summing 1/(k + rank) for each item, so items ranked high by any method rise to the top.
- **Hard negatives** — Irrelevant passages that the current model still scores highly. Training on them sharpens the model's boundary, but using them alone can destabilise training.
