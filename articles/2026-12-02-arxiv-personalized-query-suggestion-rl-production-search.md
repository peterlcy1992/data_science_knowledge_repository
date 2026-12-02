---
id: arxiv-personalized-query-suggestion-rl-production-search
title: "Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop"
source: "Choi et al., Roblox (arXiv cs.IR)"
url: "https://arxiv.org/abs/2612.02013"
published: "2026-12"
added: "2026-12-02"
category: search-ranking
tags: [query-suggestion, pre-search, reinforcement-learning, gdpo, grpo, set-level-reward, search-in-the-loop, small-llm, gemma, lora, gaming, offline-evaluation]
novelty: 3
sourced_via: "full-text fetch"
---

# Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop

**Source:** [Choi et al., Roblox (arXiv cs.IR)](https://arxiv.org/abs/2612.02013) · Published 2026-12 · Added 2026-12-02
**Category:** Search & Ranking · **Tags:** `query-suggestion`, `pre-search`, `reinforcement-learning`, `gdpo`, `grpo`, `set-level-reward`, `search-in-the-loop`, `small-llm`, `gemma`, `lora`, `gaming`, `offline-evaluation`

## TL;DR

A ~2B-parameter LLM (Gemma-4-E2B-IT) is trained with on-policy RL to write a set of pre-search query suggestions from a user's 14-day play history. The reward comes from running every query through the live production game-search engine and checking how many games the user plays over the next 7 days show up in the results. Two rewards are used: mean per-query recall and set-level coverage of the union, normalised separately (GDPO). On unseen users in later weeks, the query-level reward lifts Hit@10 by 9.5% and Recall@10 by 11.3%. Adding the set reward lifts set recall@10 by 9.5% (all p<0.01). **There is no online A/B test.** The evaluation replays production logs, and the authors call an A/B test "a natural next step".

## 1. Business context

Pre-search suggestions are the chips shown under an empty search bar. The system has to guess what to search from user context alone. Most generative suggesters are trained on signals about the *query text*, usually predicted click-through. The paper argues that an appealing query is worth little if its results do not interest the user. Earlier work that used search outcomes either ranked logged candidate queries or rewarded a single generated query against an offline retrieval sandbox (QueryAgent-R1). Here the setting is a large online gaming platform with a fast-growing catalog, where search is one of the main entry points next to recommendation feeds. The paper withholds the platform's name, but four of the five authors are at Roblox and the first author was a Roblox intern. For data scientists, the useful idea is to make the *downstream system's output* the reward and the metric. Because the black-box ranker that will serve the queries also scores them, the training target matches what users would actually see after clicking.

## 2. Technical details

- **Task.** Input H_u: up to 20 engaged games per day over n=14 days, from any entry point. Each game is given as title, feature-store overview, play time and a co-play flag. Output: a JSON list of m queries, with m not fixed. Target P_u: games the user plays in the next k=7 days, using the same engagement threshold. P_u is a proxy for upcoming interest. About three quarters of target games do not appear in the input window.
- **Environment.** The production multi-stage retrieve-and-rank engine, treated as a black box, returns TopK(q) with K=100 during training. With a smaller K, most queries would get zero reward and leave little signal for group-relative comparison.
- **Rewards.** Query level: r^q = mean over queries of |P_u ∩ TopK(q_i)|/|P_u|. This average drops when a weak query is added. Set level: r^set = |P_u ∩ ∪TopK(q_i)|/|P_u|. This one rewards queries that complement each other, but it can never fall as more queries are added, so r^q acts as the counterweight.
- **GDPO advantages.** Each reward is standardised within the group of G sampled sets (a reward that is constant within the group gets zero advantage). The two advantages are summed with equal weight and re-standardised, so the reward with the larger scale cannot dominate. With r^q alone, this reduces to standard GRPO-style normalisation. The loss is the advantage-weighted log-probability plus a KL penalty (β=0.1) toward the frozen initial model.
- **Training.** LoRA on every linear layer (rank 32, α=64, dropout 0.05), AdamW at lr 5e-6, bf16. G=4 completions per prompt at temperature 1. Groups where every reward ties are discarded. One prompt per step, 1 epoch, checkpoint at step 4,000 chosen on validation. Inference uses greedy decoding.
- **Data.** 26 weeks of 2026 logs from 15,000 users. Splits are both user-disjoint (10k/2k/3k, stratified by active days) and time-disjoint (weeks 1–13 / 14–17 / 18–26). Windows slide weekly, giving 21,185 / 1,440 / 4,430 instances. Each instance needs at least one input play and at least one target game that is new relative to the input window.
- **Metrics.** Hit, NDCG and Recall@K are computed per query and then averaged over queries, then instances, then users, so adding queries cannot inflate them. Set recall@K is computed on the union of results. Query alignment is word-overlap P/R/F1 against the user's own non-navigational searches in the target window. Controls: *Popular* (the 11 most frequent queries in the input window) and *Shuffled* (Base queries generated for a different user).

## 3. Impact — potential & realized

**Measured (offline replay on production engine; test set = unseen users, weeks 18–26):**

| @10 | Hit | NDCG | Recall | Set recall |
|---|---|---|---|---|
| Popular | 9.5 | 1.85 | 1.41 | 8.1 |
| Shuffled | 6.4 | 1.00 | 0.86 | 6.3 |
| Base (untrained) | 16.8 | 3.32 | 3.00 | 16.8 |
| + r^q | 18.4* | 3.68* | 3.34* | 17.0 |
| + r^q + r^set | 18.1* | 3.69* | 3.31* | 18.4* |

\* p<0.01 vs Base, paired t-test over users.

- r^q alone improves every query-level metric at every K∈{10,30,50,100}. Gains are largest at small K: Hit +9.5%, Recall +11.3%, NDCG +10.8% at K=10. At K=100, Recall goes from 8.50 to 9.04. Set recall barely moves.
- Adding r^set raises set recall at every K: +9.5% at K=10 and +4.7% at K=100 (38.3→40.1). Most of the query-level gains are retained.
- **Set-size confound checked.** Sets grow from 10.47 to 11.29 queries. When each set is truncated to the Base set's length (first-n or random-n over 20 draws), set recall@10 still gains +0.68 and +0.58 points (p<0.01).
- Queries get slightly longer: three-word queries rise from 37.6% to 42.1% under r^q. A gpt-4o-mini display-suitability judge flagged 1 set from Base, 2 from r^q and 0 from the full model, and all flagged sets were acceptable on manual inspection.
- Word-overlap alignment with users' own searches is low in absolute terms but follows the rewards. Precision goes from 0.0128 to 0.0133 with r^q. Recall goes from 0.0579 to 0.0646 with both rewards, partly because sets are larger.
- **Serving cost.** One A100 80GB in BF16 (median 1,944 input tokens, about 95 output tokens): 0.52 s per single request, peak 15.52 users/s at concurrency 128. That works out to about 18 hours on 100 GPUs to refresh 100M users in periodic batches.

**Potential / not measured.** No online A/B test, so there is no evidence yet on engagement, CTR or play-through. Future plays are only a proxy for interest, and they come from all entry points, not just search. New and returning users were excluded. The authors leave combining query-level engagement signals with result-based rewards to future work.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Clean, honest application of multi-reward GRPO with a live engine as the reward model

None of the ingredients is new: RL with retrieval feedback (Search-R1, query rewriting), GDPO-style decoupled normalisation, and coverage-style set rewards. What the paper adds is wiring them to the *production* ranker for pre-search suggestions. The two-level reward design is the transferable lesson: per-item quality alone did not improve set coverage, and the coverage reward alone would pad the set. The evaluation is careful: time- and user-disjoint splits, user-level averaging, a set-size-matched check and a shuffled-user control. The effects are modest in absolute terms (Recall@10 goes from 3.00 to 3.34), and without an A/B test the business value is unproven. The headline "9.5%" is reported twice for different things, Hit@10 under r^q and set recall@10 under both rewards, so cite it carefully. Teams that already have a callable search API and an LLM suggester can copy this cheaply.

### Similar / related work

- [**Bypassing Inference Bottlenecks: Accelerating Complex AI Search with Retrieve-for-Train**](2026-09-24-google-retrieve-for-train-fanout-retrieval.md) (in this bank). Also trains a small LLM with RL to emit a *set* of queries rewarded by what retrieval returns.
- [**From Relevance to Utility: Rubric Alignment in Yuanbao Search**](2026-11-18-tencent-yuanbao-rubric-aligned-search.md) (in this bank). Also uses a set-level reward on top of per-item signals, though it has an online test.
- [**QueryAgent-R1**](https://arxiv.org/abs/2606.05671) (Sun et al. 2026). Rewards a single generated e-commerce query against an offline retrieval sandbox, the closest prior work.

### Jargon buster

- **Pre-search query suggestion** — queries shown near an empty search box, inferred only from user context before any typing.
- **GRPO** — RL that scores several sampled outputs per prompt and uses each one's reward relative to the group mean as its advantage, so no value network is needed.
- **GDPO** — a GRPO variant that normalises each reward separately within the group before summing, so one reward's scale cannot swamp another.
- **Set recall@K** — fraction of the user's future games that appear in the union of the top-K results of all suggested queries.
- **KL penalty to reference** — a term that keeps the trained policy close to the frozen starting model, which helps preserve fluency.
- **LoRA** — fine-tuning small low-rank adapter matrices while the base weights stay frozen.
