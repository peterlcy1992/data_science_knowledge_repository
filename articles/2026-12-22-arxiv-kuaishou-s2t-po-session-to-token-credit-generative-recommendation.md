---
id: arxiv-kuaishou-s2t-po-session-to-token-credit-generative-recommendation
title: "From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation"
source: "arXiv (cs.IR) — Guo et al. (City University of Hong Kong; Kuaishou)"
url: "https://arxiv.org/abs/2612.35210"
published: "2026-12"
added: "2026-12-22"
category: personalization-recsys
tags: [generative-recommendation, semantic-ids, credit-assignment, reinforcement-learning, grpo, long-term-engagement, critic-ensemble, offline-rl, kuaisim, advertising, online-ab-test, kuaishou]
novelty: 4
sourced_via: "full-text fetch"
---

# From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation

**Source:** [arXiv (cs.IR) — Guo et al. (City University of Hong Kong; Kuaishou)](https://arxiv.org/abs/2612.35210) · Published 2026-12 · Added 2026-12-22
**Category:** Personalization & Recommender Systems · **Tags:** `generative-recommendation`, `semantic-ids`, `credit-assignment`, `reinforcement-learning`, `grpo`, `long-term-engagement`, `critic-ensemble`, `offline-rl`, `kuaisim`, `advertising`, `online-ab-test`, `kuaishou`

## TL;DR

Generative recommenders pick items token by token, but the feedback that matters (did the user stay, did the session go well) arrives for the whole session. S2T-PO is a post-training method that splits a page's estimated long-term value into credits for each item and each semantic-ID (SID) token. It masks one item, reveals its tokens one at a time, and records how a critic's page value changes. The token credits only redistribute: they always sum to the page's overall advantage. Total Reward rose 2.38%–3.94% over the strongest baseline on three KuaiSim benchmarks. In a seven-day device-randomized A/B test against a GRPO-trained policy at Kuaishou, Advertiser Value rose 2.56% in mini-games and 9.36% in the novel reader, with exposure and cost each up less than 1%. The paper gives no confidence intervals for the online results.

## 1. Business context

- **The setting.** Generative recommendation represents each item as a short token sequence, a Semantic Identifier (SID), and generates items or whole pages autoregressively. Early tokens select a coarse region of the catalog; later tokens narrow to an item.
- **The problem.** Long-term engagement is observed per session, while the model makes N×L token decisions per page (6 items × 4 SID levels = 24 in the experiments). The authors call bridging the two "a fundamental credit assignment problem".
- **Why uniform credit fails.** Their example: a football highlight may help a diverse sports page but add little to one that already has several clips of the same goal. Within one video's SID, an early token may choose a relevant group while a later token picks a redundant clip. Penalizing every token on a poor page discourages both choices.
- **Prior state.** SID generators are trained by next-token imitation, and post-training such as DPO or GRPO gives one advantage to the whole sequence. HRPO, by an overlapping author team, assigns token credit from *item* feedback. Long-term RL recommenders mostly optimize at item, page or continuous-action level.
- **Two stated challenges.** (1) Page-to-token credit: a page value does not show which decisions produced it, and a generator can exploit optimistic value estimates for rarely seen pages. (2) Cross-level consistency: local credits must not overturn the page-level preference.

## 2. Technical details

**Setup.** A session is a finite-horizon MDP. The page reward is a weighted sum of feedback types averaged over the N items, and the critic target is the discounted session return R_t. The base generator is TIGER, trained by next-token prediction, with trie-constrained decoding so every token path is a valid item.

**Four steps**

1. **Conservative page critic.** Eight critics are trained on bootstrap samples with Huber loss to predict session return from the context and the page's SID tensor. The value used is the ensemble mean minus β times the ensemble standard deviation (best β = 0.5), so pages the critics disagree on are discounted.
2. **Group-relative page advantage.** For one user context, a frozen rollout policy proposes a shared pool of valid items and assembles W = 8 candidate pages. Page scores are normalized within the group to give the page advantage A_w.
3. **Pathwise credit.** For each item on a page, replace its SID with PAD tokens, then reveal the tokens left to right while every other item stays fixed. Each change in critic value is that token's credit; the credits sum to the item's credit.
4. **Zero-sum redistribution.** The token advantage is A_w/(NL) plus the token's centred, scaled credit. By construction the token advantages sum to A_w, so a token can be reinforced on a page that is penalized overall, "while preserving the page's total advantage".

**Policy update.** A PPO-style clipped loss on these token advantages, plus a KL penalty to the frozen policy (best λ = 0.03, clip 0.20). The rollout policy is an exponential moving average of the learner (0.98).

**Critic supervision for partial pages.** Critics must score pages with masked tokens, which are never shown to users. Three auxiliary losses calibrate them: item targets that split the return in proportion to observed item feedback, prefix targets that split an item's share equally over its tokens, and a pairwise item-ranking loss. Against page-only regression, item MAE fell from 0.221 to 0.136 and pairwise item-ordering accuracy rose from 58.4% to 70.4%.

**Cost.** Training needs N·L + 1 critic evaluations per page per critic. Serving is unchanged: no critic calls and no extra credit computation.

**Evaluation.** Three KuaiRand datasets in the KuaiSim simulator (up to 4.37M candidate items), and MovieLens-1M and Amazon Beauty in an Agent4Rec-style environment with gpt-5.4 as the simulated user. There are 13 baselines plus a random lower bound; KuaiSim results average 600 episodes over three seeds.

## 3. Impact — potential & realized

**Realized: simulators**

| Setting | Metric | Strongest baseline | S2T-PO | Gain |
|---|---|---|---|---|
| KuaiRand-Pure | Total Reward | 5.13 (GRPO) | 5.26 | +2.38% |
| KuaiRand-1K | Total Reward | 7.21 (GRPO) | 7.42 | +2.82% |
| KuaiRand-27K | Total Reward | 6.31 (S-DPO) | 6.55 | +3.94% |
| MovieLens-1M | Exit Page | 16.18 (TD3) | 16.74 | +3.46% |
| Amazon Beauty | Exit Page | 15.36 (HAC) | 15.62 | +1.69% |

- Gains over the imitation-only TIGER base were 9.67%–9.92% in Total Reward. Session depth rose 0.72%–1.07% over the best baseline. SASRec kept the highest Precision in the two Agent4Rec settings.
- **Ablation (Total Reward, KuaiRand-Pure).** No item or token attribution: 4.98. Item credit only: 5.11. Full method: 5.26. Using a single critic instead of the ensemble: 4.97.
- **Do the credits mean anything?** With the context, other items and continuation policy fixed, the authors ran 64 session rollouts per item replacement or token prefix. Item credits correlated with return changes at Spearman 0.58–0.63 across the three KuaiRand datasets. Token credits correlated at 0.55 (95% CI 0.40–0.67) on KuaiRand-Pure.

**Realized: Kuaishou ads A/B test.** Seven days, device-level randomization, equal traffic, same backbone and serving. The control was the deployed GRPO-post-trained policy.

| Metric | Mini-games | Novel reader |
|---|---|---|
| Exposure (guardrail) | +0.65% | +0.83% |
| Cost | +0.54% | +0.62% |
| Advertiser Value (primary) | +2.56% | +9.36% |

- Advertiser Value (ADVV) is defined as "the amount the platform can reasonably charge for delivered traffic". Per impression it rose about 1.90% and 8.46%.
- Each arm had tens of millions of ad impressions in mini-games but only hundreds of thousands in the novel reader.
- Rollout across multiple ad scenarios was completed in September 2026. It serves over 300 million ad retrieval requests a day, on inventory with daily ad spend above RMB 10 million.

**Not reported.** Confidence intervals or p-values for the A/B test, and any online *user* long-term metric such as retention or session length: the online evidence is about advertising value.

**Potential.** The authors argue that "the granularity of user feedback need not limit the granularity of learning". The recipe applies wherever a structured output gets one delayed score and a critic can score partial outputs.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — gives each semantic-ID token its own share of a long-term page reward, and checks those shares against rollouts

**What is new.** The parts are familiar: difference rewards, path attribution, critic ensembles with an uncertainty penalty, GRPO-style group normalization. What is new is applying them along the SID decoding path in the context of the full page, with a projection that guarantees the token credits never change the page-level verdict. The rollout check is the part I would copy first. Few credit-assignment papers test whether the credits predict what happens when you change the item.

**Read the ablation closely.** Without item and token attribution the method scores 4.98 / 7.08 / 6.24 on the three KuaiRand sets, *below* plain GRPO at 5.13 / 7.21 / 6.28. So the conservative critic and page advantage do not beat GRPO on their own; the attribution supplies the whole margin. That supports the paper's thesis, and it also means the result depends on how well critics score half-masked pages that no user has seen.

**Where I would push back as a data scientist**
- *Online precision.* No intervals are given, and +9.36% comes from the arm with only hundreds of thousands of impressions. I would treat the direction as more credible than the size.
- *The metric moved is not the metric in the title.* The paper is framed around long-term user engagement. The online win is Advertiser Value, with near-flat exposure and cost, over seven days. Whether users stayed longer is not shown.
- *ADVV versus cost.* Advertiser Value rose several times faster than cost. I would want to know how much of ADVV is model-estimated before reading it as realized value.
- *Simulated effects are small.* In the appendix's matched comparison, the credit residuals add about 0.02 to a discounted return near 2.30, roughly 1% over joint-page policy gradient.

**Who should care.** Teams already post-training SID-based generators with GRPO: serving does not change, and the cost is all in training.

### Similar / related work

- [**Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation**](2026-11-18-arxiv-better-rankers-worse-retrievers-rl-generative-recommendation.md) (in this bank) — also studies RL post-training of generative recommenders, and reports a retrieval cost that is worth checking for here
- [**MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services**](2026-11-30-meituan-mt-star-spatiotemporal-generative-recommendation.md) (in this bank) — another production SID-based generative recommender
- [**Reward Innovation for Long-Term Member Satisfaction**](2026-09-12-netflix-reward-innovation-long-term-satisfaction.md) (in this bank) — approaches long-term satisfaction by designing the reward rather than by splitting credit
- [**DeepSeekMath**](https://arxiv.org/abs/2402.03300) — introduced GRPO, the control policy's training objective in the A/B test
- [**OneRec**](https://arxiv.org/abs/2502.18965) — session-wise generative recommendation with iterative preference alignment, cited as prior work

### Jargon buster

- **Semantic Identifier (SID)** — A short sequence of discrete tokens that stands for an item, ordered from coarse to fine, so similar items share early tokens.
- **Credit assignment** — Working out which of many decisions deserves the praise or blame for one delayed outcome.
- **Critic** — A model that predicts the long-term return of a decision, used to train the policy that makes the decisions.
- **GRPO** — Group Relative Policy Optimization: sample several outputs for the same input and score each relative to the group average.
- **Advantage** — How much better an action is than a reference; positive values are reinforced, negative ones discouraged.
- **Zero-sum residual** — An adjustment that adds up to zero, so it changes how credit is shared without changing the total.
- **Trie-constrained decoding** — Limiting each generated token to those that can still lead to a real catalog item.
