---
id: arxiv-reranking-weights-accuracy-budget-kuairec
title: "Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec"
source: "arXiv (cs.IR)"
url: "https://arxiv.org/abs/2612.13864"
published: "2026-12"
added: "2026-12-10"
category: personalization-recsys
tags: [offline-evaluation, re-ranking, diversity, calibrated-recommendation, mmr, accuracy-budget, hyperparameter-selection, exposure-bias, kuairec, beyond-accuracy-metrics, kendall-tau]
novelty: 4
sourced_via: "full-text fetch"
---

# Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec

**Source:** [arXiv (cs.IR)](https://arxiv.org/abs/2612.13864) · Published 2026-12 · Added 2026-12-10
**Category:** Personalization & Recommender Systems · **Tags:** `offline-evaluation`, `re-ranking`, `diversity`, `calibrated-recommendation`, `mmr`, `accuracy-budget`, `hyperparameter-selection`, `exposure-bias`, `kuairec`, `beyond-accuracy-metrics`, `kendall-tau`

## TL;DR

Teams often tune the weight λ of a diversity or calibration re-ranker on offline logs, keeping the λ that gives the most diversity within a small accuracy budget. Zhe Dong (University of Maine at Presque Isle) checks whether that budget actually holds, using KuaiRec's nearly fully observed matrix (1,411 users × 3,327 short videos, 99.6% dense) as ground truth. With a 2% NDCG@10 budget, weights chosen on other users' logs lose more than twice the budget on held-out users in 23% of checks, against 5% for weights chosen on fully observed feedback. For calibrated re-ranking of positive-trained models the figures are 56% against none. A uniform 1% subsample ranks base models well (Kendall's τ = 0.79 for NDCG, against 0.36 for the logs), yet gets the sign of a re-ranker's NDCG effect wrong in 28% of comparisons. The paper's summary: ranking models rests on large differences, while tuning λ rests on far smaller ones.

## 1. Business context

- **The decision being audited.** Recommenders ranked by relevance alone fill lists with similar, popular items, so many add a re-ranking step. **MMR** penalises items similar to those already listed. **Calibrated re-ranking** pulls the list's category mix toward the user's history. Each has a weight λ, chosen offline. A typical rule: accept at most a 2% loss in mean NDCG versus λ = 0, then, among the λ values that pass on validation logs, keep the one with the highest diversity.
- **Why it can fail.** The budget is meant to hold for real users but is checked on logs. Logs are sparse, and they are not random: users choose what to play, and only among items the platform's own recommender showed them. If logs misstate the accuracy cost of re-ranking, a λ that passes on logs can break the budget on users' complete feedback.
- **The gap in prior work.** Earlier studies showed that sparsity, biased exposure and sampled candidate sets distort *comparisons between models*. The cost of re-ranking is a different quantity: the accuracy difference between two lists from the *same* model. Two earlier KuaiRec studies (Parajuli et al.; Pereira et al.) tested how well sparse evaluation ranks models, but only on accuracy metrics. Neither looked at beyond-accuracy metrics or a tuning decision.
- **Framing.** Following Beel's call for stability-aware offline evaluation, the paper treats a chosen λ as a "conclusion". It survives if the weight chosen on sparse data still keeps its budget under full observation.
- **Two research questions.** RQ1: does a λ chosen on sparse data by the budget rule keep its budget under full observation, and how much diversity does it buy? RQ2: how well do accuracy and beyond-accuracy metrics on sparse data reproduce the fully observed ranking of base models, and the direction of each re-ranker's effect?

## 2. Technical details

**Data (KuaiRec, from Kuaishou).**
- **Small matrix (reference):** 1,411 users × 3,327 videos, 4,676,570 interactions, 99.6% density. The KuaiRec authors built it by inserting missing videos into users' feeds over 15 days.
- **Large matrix (training and logs):** 7,176 users × 10,728 videos, 12,530,806 interactions, partially observed. Only the first play of each user–video pair is kept (10,300,969 distinct pairs).
- **Relevance label:** watch ratio > 2 (play time over duration), following the KuaiRec authors. 4.6% of small-matrix and 7.7% of large-matrix first plays are positive.
- **The label depends strongly on duration.** In the small matrix, Spearman(duration, positive share) = −0.95: 17% positives in the shortest tenth of videos, 0.2% in the longest. In the logs the correlation is only −0.64. The paper reads this as suggesting the platform showed long videos mainly to users likely to watch them repeatedly.
- **Temporal split per user:** last 20% test, previous 10% validation, rest training (7,210,626 / 1,030,102 / 2,060,241 pairs).
- **A construction quirk.** The 1,411 fully observed users have *no* logged records on the 3,327 fully observed videos, because those interactions were removed from the large matrix. Scoring the same users on their own logs against their full feedback would compare positives on disjoint video sets (τ = −0.16 for NDCG). So log settings mainly use the 5,765 *other* users. The paper notes any study pairing the two matrices for the same users faces this. Also, 88.5% of small-matrix interactions precede the same user's last training play, so the reference is retrospective, not post-training.

**Models and re-rankers.**
- **Seven families × two training inputs = 14 base models.** Families: popularity, item mean, ItemKNN, UserKNN, EASE, WMF, BPR. Each is trained on *all plays* and on *positive plays only*. Hyperparameters are tuned on the validation segment by NDCG@10.
- Six of seven all-plays models reach only 0.02–0.06 NDCG@10 under full observation, about the random level (0.05). There, a 2% budget is an absolute change of just 0.0004–0.0012. The exception is all-plays item mean (0.67), whose mean watch ratio uses the same signal as the label.
- **Two greedy re-rankers** over 31 coarse video categories, on each model's top-100 candidates with min–max normalised scores. MMR uses Jaccard similarity of category sets. Calibrated re-ranking uses KL divergence from the user's training-play category distribution (smoothing α = 0.01).
- **λ grid:** 14 values (0 to 0.5 in 0.05 steps, then 0.6, 0.7, 0.8). That gives 28 model–re-ranker pairs and 27 configurations per base model.

**Metrics (k = 10), 13 in total.** Accuracy: NDCG, Recall. List-only (no labels): ILD, Novelty, Miscal-Train, Coverage. Feedback-based beyond-accuracy: Ser-Pop, SPADE, SPADE@k, ILD-Liked, ILD-Liked0, ILD-Rel, Miscal-Test.

**Selection rule (fixed before any selection was run).**
- **Rule A:** among λ whose validation NDCG ≥ (1 − t) × NDCG(λ = 0), choose the largest **ILD-Liked0**, the diversity among liked items, scored 0 for lists with fewer than two hits. Ties go to the smaller λ. If nothing passes, keep λ = 0. Main budget t = 2%; 1% and 5% are in an appendix.
- **Rule B:** the same, but maximise Ser-Pop, which can move with a single hit.
- **Outcomes:** the true NDCG loss on fully observed labels. A choice *exceeds* the budget at > 2% and *exceeds it severely* at > 4%. Also tracked: ILD-Liked0 gain and regret against the λ* the rule would pick on full labels.
- **Disclosed protocol change.** The original objective, ILD-Liked, reached the 30-user threshold for only 58 of 126 configurations, so it was replaced by ILD-Liked0 before any selection outcome was computed. The severe-violation share, the held-out check and the own-logs setting were added after first results.

**Held-out check.** The 1,411 users are split at random into halves of 705/706, 100 times, and each split is used in both directions. λ is chosen on half A data or on logs, and always checked on half B's fully observed labels. Settings:
- **Dense, half A:** all of half A's labels. Its errors show how far a budget transfers between two ~700-user groups.
- **Uniform 1/5/16%; Pop and Pos 1/16%:** cell subsamples of half A, with Pop and Pos weighted by training play or positive counts. Each uses three seeds.
- **Log-Full:** the 5,765 other users, all 10,728 videos.
- **Log-Small:** the same users restricted to the 3,327 reference videos.
- **Own logs, half A:** half A's own validation logs, covering only the 7,401 videos outside the reference.

## 3. Impact — potential & realized

**Realized — RQ1, choosing λ (Table 3, 2% budget, held-out half B, mean of 100 splits).**

| Setting | keeps λ=0 | loss > 2% | loss > 4% | > 4%, pos.-trained calibrated | mean NDCG loss | ILD-Lk0 gain |
|---|---|---|---|---|---|---|
| Dense, half A | 0.12 | 0.20 | 0.05 | 0.00 | −2.5% | 0.021 |
| Uniform 16% | 0.40 | 0.14 | 0.07 | 0.00 | −0.7% | 0.012 |
| Uniform 1% | 0.93 | 0.04 | 0.02 | 0.03 | +0.2% | 0.003 |
| Log-Small | 0.14 | 0.28 | 0.17 | 0.24 | +2.4% | 0.014 |
| Log-Full | 0.21 | 0.38 | 0.23 | 0.56 | +4.1% | 0.013 |
| Own logs, half A | 0.65 | 0.25 | 0.21 | 0.55 | +4.1% | 0.007 |

- **Log choices break the budget and buy less diversity.** Log-Full choices also raise ILD-Liked0 less than dense choices (0.013 vs 0.021).
- **Same users don't fix it.** Choosing on half A's own logs gives 55% severe violations for positive-trained calibrated pairs; choosing on half B's own logs gives 54%. Among own-log choices that do re-rank, 60% exceed twice the budget, against 6% for dense choices that re-rank.
- **Which pairs fail.** Applied once to the complete Log-Full data and checked on all 1,411 users, 11 of 28 pairs lose > 2% and 7 lose > 4%. For calibrated re-ranking of the positive-trained models, 6 of 7 lose > 2% and 4 lose > 4%, with a maximum of 23.7%. One MMR case, ItemKNN (all plays), loses 30.0%.

**Why the logs overshoot (Section 5.3).**
- At λ = 0.8, calibrated re-ranking keeps a median 0.68 of base NDCG under full observation, but appears to keep 0.93 on Log-Full. Uniform 1% shows 0.62. For MMR the medians are close (0.94 vs 0.91).
- For 77 of 91 non-zero calibrated configurations of positive-trained models, Log-Full shows a smaller loss than the truth.
- Of 167 configurations that pass the budget on Log-Full, 73 exceed it in truth and 53 exceed it twofold. Of passing configurations with λ ≥ 0.3, 71% lose > 4% in truth, against 5% of those with smaller λ.
- **The duration link.** For positive-trained models, the true cost ratio and the change in mean duration correlate at −0.96. At λ = 0.8, list duration rises by 25% under full observation but only 10% on the logs. The understatement is largest where re-ranking lengthens lists most (Spearman 0.82). The author is explicit that larger weights raise both duration and loss, so "these correlations cannot isolate duration as the cause". The conclusion says the pattern is "consistent with the platform showing long videos mainly to users who liked them".
- **Duration-adjusted label (per-decile watch-ratio thresholds).** The median ratios move from 0.93 (logs) and 0.68 (truth) to 0.90 and 0.81, but the severe Log-Full share falls only from 23% to 21%. For positive-trained calibrated pairs it is 37% against 4% dense. Because the adjustment is fitted on logs, the author notes it "inherits the platform's exposure process".
- **Medians don't protect choices.** Log-Small's median cost ratio (0.71) is close to the truth, yet 17% of its choices are still severe violations.

**Uniform subsamples are noisy, not biased (Section 5.4).** At 1%, only 0.1% of users with a known positive have two hits in a top-10 list (82.9% under full observation). ILD-Liked0 therefore ties across weights and rule A keeps λ = 0 in 93% of choices: few violations, almost no diversity. Under rule B (Ser-Pop), Uniform 1% choices are severe in 10% of checks, with errors in both directions. On Log-Full, rule B errs one way: λ is too large in 68% of checks, 35% are severe and the mean true loss is 6.1%.

**Regret would hide it.** The median regret of Log-Full choices (1.8%) is *lower* than Uniform 1% (3.7%), even though 23% vs 2% of their choices are severe violations. With a 1% budget, severe shares are 35% (Log-Full) vs 9% (dense); with 5%, 20% vs 3%.

**Realized — RQ2, ranking models (Kendall's τ vs full observation, 14 base models).**
- **NDCG:** Log-Full 0.36, Log-Small 0.69, Uniform 1% 0.79, Uniform 16% 0.96. Split-half agreement within the reference is 0.98.
- **Positive-trained models only:** Uniform 1% keeps the order (0.78), while Log-Full largely reverses it (−0.52). The two best models under full observation (item mean, popularity) are the worst two on Log-Full.
- **SPADE**, which averages over hits, barely agrees on logs (0.05 Log-Full; 0.12 Log-Small), against 0.54 and 0.76 for **SPADE@k**. On logs, many positives fall on videos that were unpopular in training and gained plays later.
- **List-only metrics differ on logs too** (ILD 0.29, Novelty −0.01 on Log-Full), because lists are built for other users and seen videos are removed.
- **Sign flips of a re-ranker's NDCG effect** (112 configurations): 55% on Log-Full, 34% on Log-Small, 28% at Uniform 1%, 12% at Uniform 16%. On Log-Full most flips are true losses that look like gains.
- **Candidate sets matter.** Ranking only test-played videos raises Log-Full NDCG agreement from 0.36 to 0.67. The paper reproduces Parajuli et al.'s negative agreement on KuaiRec (τ = −0.16 vs their −0.25) under a random 5-item hold-out.

**Robustness.** Across thresholds 1 and 3, k = 20, finer categories (186) and the duration label, 21–48% of Log-Full choices are severe violations, always at least 13 points above dense choices.

**Potential — the author's recommendations.**
- **Check the cost curve near the budget on randomised exposure**, for the model that will actually ship. In an exploratory hybrid (a uniform subsample screens the budget, logs supply the objective), going from 1% to 5% (about 33 → 166 videos per user) cut severe violations from 21% to 12%, and from 31% to 6% for positive-trained calibrated pairs.
- **Report violations and gains on held-out users, not regret alone.**
- **Pair hit-averaging metrics with count-preserving versions** (SPADE with SPADE@k, ILD-Liked with ILD-Rel). Check label adjustments on randomly exposed data.

**Limitations (stated).**
- The data come from one short-video platform. The reference is 1,411 selected users × 3,327 selected videos, completed by feed insertion, and users may watch inserted videos differently.
- Log settings differ from the reference in exposure, population and time. Own logs remove the population difference but cover a different catalog.
- The setup is fixed models offline, not post-deployment performance. The repeated hold-out does not test new users.
- Relevance is a duration-sensitive proxy.
- The study covers only seven classical families, two greedy category re-rankers and two rules.
- τ over 14 models has limited resolution, and ILD-Liked is unreliable even between fully observed halves (split-half τ = 0.72).

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Moves the "is offline eval trustworthy?" question from model ranking to tuning decisions, and finds a sharper failure there

Most offline-evaluation audits ask whether sparse data rank models correctly. This paper asks a question practitioners make every week and rarely audit: does the knob I tuned under a guardrail actually respect the guardrail? The answer is that the logs can be *systematically* wrong in one direction for specific model–re-ranker pairs. That is worse than noise, because a budget rule is a constraint screen, and a biased screen lets through exactly the weights that break it. Three findings are worth acting on. First, "ranks models well" does not imply "can tune λ" (τ 0.79 alongside 28% sign flips). Second, regret looked *better* for the most violating procedure. Third, a small randomised-exposure slice is a far better budget screen than a large log. The design is careful: pre-fixed rules, the protocol change disclosed, held-out users, and both own-user and other-user logs. The duration story is suggestive, and the author rightly declines to call it causal. The main caveats are external validity (one platform, classical models, a watch-ratio proxy label) and the fact that six of fourteen base models are near-random, which inflates some aggregate shares. For experimentation-minded teams, this is the offline analogue of "check your guardrail on randomised traffic". Expect it to be cited by anyone advocating small uniform-exposure buckets.

### Similar / related work

- [**When Early Offline Evaluation Rejects Better Conversion Models**](2026-12-09-arxiv-early-offline-evaluation-rejects-better-conversion-models.md) (in this bank) — a sibling audit of an offline *decision*: there, immature labels bias CVR model selection, checked against mature labels on Criteo; here, exposure-biased logs bias a re-ranker's accuracy-cost screen, checked against a fully observed matrix.
- [**Learning the Platform, Not the Learner: Sequencing Shortcuts in the Offline Evaluation of Educational Recommender Systems and LLM Rankers**](2026-11-26-arxiv-learning-platform-not-learner-educational-recsys-offline-eval.md) (in this bank) — an audit of eight public educational logs showing that offline accuracy can reward imitating the platform's own policy, the same "logs reflect what was shown" mechanism this paper measures on KuaiRec.
- [**When the Best Items Disappear First: Availability Bias in Recommender Systems**](2026-12-09-arxiv-availability-bias-recommender-systems.md) (in this bank) — another source of structural bias in offline evaluation (items closing as demand depletes them), with theory plus a DonorsChoose replay showing it flips a feature-selection decision.
- **Parajuli, Vaez Barenji & Ekstrand (RecSys '26), "On the convergent validity of offline evaluation designs for recommender systems"** and **Pereira, Said & Santos, "On the reliability of sampling strategies in offline recommender evaluation"** — cited by the paper. These are the two prior KuaiRec dense-matrix studies: an empirical comparison of sparse designs, and simulated uniform/popularity/positivity logging with nine candidate-sampling strategies. Both measured accuracy-metric model rankings only.

### Jargon buster

- **Accuracy budget** — The largest relative accuracy loss (here 2% of NDCG@10 vs. no re-ranking) a team accepts in exchange for diversity. Weights that lose more are meant to be excluded.
- **Calibrated re-ranking** — Greedily building the top-10 so its category mix matches the user's history (via KL divergence), traded off against relevance by λ.
- **MMR (maximal marginal relevance)** — Greedily adding the item with the best mix of high score and low similarity to items already in the list.
- **Fully observed matrix** — Feedback for (nearly) every user–item pair. KuaiRec got it by inserting the missing videos into users' feeds, which removes the platform's choice of what to show.
- **Kendall's τ / sign flip** — τ measures how well two rankings of models agree (1 = identical, −1 = reversed). A sign flip means sparse data say a re-ranker raises a metric when it truly lowers it, or vice versa.
