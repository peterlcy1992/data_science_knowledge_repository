---
id: arxiv-beat-it-then-like-it-ratings-completion-bias
title: "Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail"
source: "arXiv (cs.HC) — Chen, Cheng & Gao (Stevens; WPI; Binghamton)"
url: "https://arxiv.org/abs/2612.33965"
published: "2026-12"
added: "2026-12-23"
category: product-analytics
tags: [ratings, selection-bias, composition-effect, simpsons-paradox, empirical-bayes, recommender-calibration, fixed-effects, placebo-test, gaming, metric-design]
novelty: 3
sourced_via: "full-text fetch"
---

# Beat It, Then Like It: What Online Ratings Tell Users Who Might Fail

**Source:** [arXiv (cs.HC) — Chen, Cheng & Gao (Stevens; WPI; Binghamton)](https://arxiv.org/abs/2612.33965) · Published 2026-12 · Added 2026-12-23
**Category:** Product Analytics & Metrics · **Tags:** `ratings`, `selection-bias`, `composition-effect`, `simpsons-paradox`, `empirical-bayes`, `recommender-calibration`, `fixed-effects`, `placebo-test`, `gaming`, `metric-design`

## TL;DR

When a product can be failed (a game level, a course, an AI-assisted task), its average rating mixes how much successful users like it with how many succeed. Using 290.3 million plays of Super Mario Maker 2, the authors find that 52.3% of players who beat a level in the hardest tenth like it, against 5.8% of those who do not. Because few finish, the plain average ranks the hardest levels lowest; at a common completion rate they rank highest. Weighting the two like rates by a new player's predicted chance of finishing nearly halves group-level calibration error (2.15 to 1.14 points). It adds little to a full personalization model.

## 1. Business context

- **The practice.** Platforms compress ratings into one number that steers users, ranking algorithms and creator rewards.
- **The problem.** An average assumes everyone rated the same experience. If some users finish and others fail, the average confounds appeal with accessibility.
- **Who loses.** Creators of hard content: the hardest tenth of levels draws 9.8% of recorded plays but 5.3% of finisher likes. Users lose too, because a rating reflects the past audience's success rate, not theirs.
- **Where else it applies.** Online courses, fitness programs, enterprise software and AI assistants, wherever completion is logged. The paper warns that in utilitarian products a failure may mean the *product* is broken, so non-finishers' ratings should be shown, not discarded.

## 2. Technical details

**The decomposition.** A level's like rate = (share who finish × like rate among finishers) + (share who do not × like rate among non-finishers).

For a new user, the average's error splits exactly into two parts:
- a **composition term**: (their chance of finishing − the past finishing share) × (finisher rate − non-finisher rate);
- a **remainder**: taste differences among people with the same outcome.

**The proposed score** replaces the past finishing share with the user's own predicted chance of finishing. That removes the composition term when the prediction is well calibrated.

**Data.** Public archive of Nintendo server records from February 2022: 290.3 million plays by 4.84 million players on 4.31 million levels, plus 27.5 million timestamped comments. Each comment is flagged by whether its author had beaten the level.

**Three analyses**
1. **Size of the gap.** Player and level fixed effects on 72.4 million plays, by difficulty tenth. Levels are then re-ranked at a common 65% finishing share, with empirical Bayes shrinkage for small samples.
2. **Selection or change of mind?** The same player's comments on the same level, before and after the flag switches, against placebo pairs with no switch. The rarer reverse switch (a past finisher commenting during a later failed attempt) tests whether opinions swing back.
3. **Out-of-sample prediction.** One tenth of players held out. Finishing probability comes from a grid of player ability and level difficulty (AUC 0.884).

## 3. Impact — potential & realized

**Realized: the gap and the ranking**

| Difficulty tenth | Finish it | Like rate, finishers | Like rate, others | Rank by average | Rank at common finishing share |
|---|---|---|---|---|---|
| Hardest | 10.5% | 52.3% | 5.8% | 38th percentile | 78th percentile |
| Middle (5th) | 61.8% | 18.2% | 4.9% | 54th | 52nd |
| Easiest | 95.1% | 12.4% | 11.3% | 56th | 31st |

With player and level fixed effects, the gap on the hardest tenth is still 39.6 points.

**Realized: opinions follow the outcome**
- When the flag switched to beaten, praise rose from 28.1% to 45.2% (+18.1 points net of placebo).
- When a past finisher later commented under an unbeaten flag, praise fell from 47.4% to 32.9% (−14.4 net).
- Selection is present as well: eventual finishers were already warmer before finishing (29.7% praise against 16.2%).

**Realized: prediction for held-out players**
- AUC was 0.596 for the proposed score against 0.568 for the average, with log loss 1.3% lower.
- For players with fewer than 20 past plays, the two scores were within 0.1% of each other on log loss.
- In a full gradient-boosted model, adding the split rates cut log loss by only 0.2%, with AUC unchanged at 0.860.
- Levels that only the new top-1% list recommended were liked more in within-player comparisons: +2.6 points for the most able fifth of players and +6.6 for the least able.

**Limits stated.** One game and one snapshot; very popular levels are excluded; like records carry no timestamp.

**Potential.** A design rule: show pooled, split or personalized scores depending on how large the composition term is.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a familiar composition effect, shown at rare scale and with an unusually good check on mechanism

**What is new.** Mix effects are standard fare, and any analyst who has met Simpson's paradox will recognize the formula. The contributions are the scale, a decomposition that says *when* the average misleads a given user, and the two-way comment test. Finding that opinions cool again on a later failure is hard to explain by fan selection alone.

**Do not oversell the model gain.** The score wins clearly against the plain average, but a rich personalization model absorbs almost all of it. The value is in *displayed* ratings, catalog rankings and creator rewards, where no such model sits between the metric and the decision.

**Caveats**
- *Not randomized.* The switch to "beaten" was not assigned. The placebo pairs handle drift, and not every reason someone comments at that moment.
- *Finishing at a common rate is a hypothetical.* The re-ranked list says hard levels are loved by those who finish them. It does not say more people should be sent there.
- *A missing like is ambiguous.* It can mean dislike, indifference or never having looked at the button.

**What to do on Monday.** For any satisfaction metric on a task that can fail, such as an AI assistant's thumbs-up rate, report it separately for resolved and unresolved sessions, alongside the resolution rate. If the overall number moves, you will know whether people like it more or simply succeed more often.

### Similar / related work

- [**Estimating Product-Specific Information in Online Reviews: Inference and Application to Digital Games**](2026-12-09-arxiv-product-specific-information-online-reviews.md) (in this bank) — also studies feedback on digital games, through review text rather than likes
- [**User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER**](2026-12-18-arxiv-naver-user-satisfaction-ai-summaries.md) (in this bank) — another case where a standard satisfaction signal changes meaning with the user's outcome

### Jargon buster

- **Composition (mix) effect** — A change or difference in an average caused by who is in the group, not by how they behave.
- **Simpson's paradox** — When a pattern within every group reverses or vanishes once the groups are pooled.
- **Selection on persistence** — Fans keep trying until they succeed, so finishers were keener from the start.
- **Fixed effects** — Letting each player and each level have its own baseline, so only within-player and within-level differences count.
- **Empirical Bayes shrinkage** — Pulling noisy small-sample rates toward the overall average.
- **Calibration error** — The gap between predicted and actual rates within groups.
- **AUC** — The chance that a model ranks a liked item above one that was not liked; 0.5 is guessing.
