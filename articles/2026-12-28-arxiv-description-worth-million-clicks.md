---
id: arxiv-description-worth-million-clicks
title: "A Description is Worth a Million Clicks"
source: "arXiv (cs.IR) — Cruz, Bjerre-Nielsen, Kleinberg & Abebe (Max Planck, Copenhagen, Cornell)"
url: "https://arxiv.org/abs/2612.27582"
published: "2026-12"
added: "2026-12-28"
category: personalization-recsys
tags: [recommender-systems, preference-elicitation, collaborative-filtering, llm, natural-language-profiles, stated-preferences, revealed-preferences, interpretability, demand-estimation]
novelty: 4
sourced_via: "full-text fetch"
---

# A Description is Worth a Million Clicks

**Source:** [arXiv (cs.IR) — Cruz, Bjerre-Nielsen, Kleinberg & Abebe (Max Planck, Copenhagen, Cornell)](https://arxiv.org/abs/2612.27582) · Published 2026-12 · Added 2026-12-28
**Category:** Personalization & Recommender Systems · **Tags:** `recommender-systems`, `preference-elicitation`, `collaborative-filtering`, `llm`, `natural-language-profiles`, `stated-preferences`, `revealed-preferences`, `interpretability`, `demand-estimation`

## TL;DR

How many clicks and purchases does a recommender need before it beats a language model that has only read a user's reviews? On six Amazon and Goodreads datasets, the answer is roughly one million. The text model had no task-specific training; the traditional model was heavily tuned. The authors also turned reviews into short, readable tags for each user and item. A small model on those tags matched the text model on average. Combining all three signals was best, or tied for best, everywhere.

## 1. Business context

- **The habit.** Recommenders learn from ratings, clicks and purchases because these are plentiful and easy to process. They record *what* someone chose, not *why*.
- **What changed.** Language models can now read free text at scale.
- **The practical question.** When can a new platform rely on words alone, and when does an incumbent's behaviour log start to pay off?
- **Control for users.** People can read, correct or withhold a written profile. They cannot do that with hidden factors learned from clicks.

## 2. Technical details

**Three ways to represent a user, from the same data**

| Representation | How it is built | Scoring model |
|---|---|---|
| Interactions | Matrix of who bought or read what | Matrix factorization, best of 154 tuning trials per point |
| Text | A model summarizes past reviews into up to three paragraphs | GPT-5 scores each user–item pair from 0 to 10, with no training |
| Tags | A model extracts short preferences such as "epic-fantasy", about 17 per user | Small neural network, trained on 39,000–85,000 interactions |

**The test.** For each of 1,000 test users per dataset, models rank 50 items: 10 the user really chose and 40 popular-weighted others. The main score is NDCG@10, which rewards putting the real ones near the top.

**What varies.** Only the amount of data used to train the interaction model, up to one million interactions.

**Guarding against memorization.** The public data predate the language model. The scorer never sees the user's reviews or identity. Removing items whose author, series or title appears in the profile or reviews lowered the text model's AUC by only 0.01–0.04.

## 3. Impact — potential & realized

**Realized: accuracy (NDCG@10)**

| Dataset | Text | Tags | Interactions, 1M, tuned | Interactions, 100K, tuned |
|---|---|---|---|---|
| Amazon Toys & Games | 0.567 | 0.595 | 0.461 | 0.282 |
| Amazon Movies & TV | 0.584 | 0.679 | 0.606 | 0.394 |
| Amazon Music | 0.713 | 0.699 | 0.498 | 0.294 |
| Goodreads History | 0.464 | 0.505 | 0.466 | 0.359 |
| Goodreads Fantasy | 0.497 | 0.531 | 0.538 | 0.447 |
| Goodreads Thriller | 0.479 | 0.535 | 0.536 | 0.411 |

- **Tuning matters.** Default settings cost the one-million-interaction model 0.11 to 0.16.
- **Tags need local data.** Trained only on other users' data, the tag model fell below the text model on five of six datasets.

**Realized: cost.** GPT-5 scoring cost 1.45 US cents per user–item pair. On the movies dataset, a cheaper model cut API cost by 98% for a loss of 0.02 in NDCG@10 and AUC. Cheaper profiles plus tag scoring took the API cost of evaluating 1,000 users from $675 to $1.

**Potential.** Tags give named, readable characteristics for items and tastes. The authors link this to a classic economic view of goods as bundles of characteristics, and suggest uses in demand estimation.

**Limits stated by the authors.** Only people who write reviews, on two platforms with well-known items. How the text model does on items released after its training cutoff is untested. Stored profiles raise privacy concerns, and sellers could plant instructions in item text.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a memorable exchange rate between words and clicks, fairly measured

**What stands out.** Text profiles for recommendation are not new. Expressing their worth in units of training interactions, with the opponent properly tuned, is. It turns a debate into a planning number.

**Read the million carefully**

- *It is the platform's data, not the user's.* Both models see the same history for the person being served. The million is what everyone else contributes.
- *The opponent is matrix factorization.* A modern sequence model on richer signals might cross over earlier or later.
- *Reviewers are unusual.* They tell you what they like in detail. Most users never write a word, so the exchange rate for them is unknown.
- *Items are descriptive.* The authors expect less from things that vary by visit, such as restaurants.

**The practical winner is the tags.** They match the text model on average, cost far less to score, and people can read them.

**What to do on Monday.** If you have reviews, support chats or search queries, extract 15–20 preference tags per user and add them to your current ranker as features. Check the gain for users with long and short histories separately.

### Similar / related work

- [**Textual User Taste: Building and Evaluating Natural-Language User Context at Spotify**](2026-12-11-spotify-textual-user-taste-natural-language-profiles.md) (in this bank) — production text profiles, weaker than behavioural signals alone but complementary
- [**Generative Recommendation at Netflix with Semantic IDs**](2026-12-24-netflix-generative-recommendation-semantic-ids-llm.md) (in this bank) — language models applied to recommendation at scale
- [**Neural Collaborative Filtering vs. Matrix Factorization Revisited**](https://arxiv.org/abs/2005.09683) — why a well-tuned simple baseline is hard to beat

### Jargon buster

- **Collaborative filtering** — Recommending items liked by people with similar histories.
- **Matrix factorization** — A standard way to do that, by learning a short list of hidden numbers per user and item.
- **Zero-shot** — Using a model on a task with no examples or training for it.
- **NDCG@10** — A 0-to-1 score for how close to the top of a ten-item list the right items appear.
- **Revealed vs. stated preference** — What people do versus what they say they like.
