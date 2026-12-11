---
id: spotify-textual-user-taste-natural-language-profiles
title: "Textual User Taste: Building and Evaluating Natural-Language User Context at Spotify"
source: "Spotify Research"
url: "https://research.atspotify.com/2026/12/textual-user-taste-building-and-evaluating-natural-language-user-context-at-spotify/"
published: "2026-12"
added: "2026-12-11"
category: personalization-recsys
tags: [user-modeling, natural-language-profiles, llm, llm-as-judge, evaluation, behavioral-embeddings, search-ranking, preference-steering, dspy, recsys-2026]
novelty: 4
sourced_via: "full-text fetch"
---

# Textual User Taste: Building and Evaluating Natural-Language User Context at Spotify

**Source:** [Spotify Research](https://research.atspotify.com/2026/12/textual-user-taste-building-and-evaluating-natural-language-user-context-at-spotify/) · Published 2026-12 · Added 2026-12-11
**Category:** Personalization & Recommender Systems · **Tags:** `user-modeling`, `natural-language-profiles`, `llm`, `llm-as-judge`, `evaluation`, `behavioral-embeddings`, `search-ranking`, `preference-steering`, `dspy`, `recsys-2026`

## TL;DR

Spotify describes **Textual User Taste**, a production system that serves structured natural-language taste profiles to millions of users as reusable context for search, conversational recommendation and agents (paper at the RecSys 2026 CARS workshop). The emphasis is on evaluation: seven rubric-based LLM judges for intrinsic quality, plus functional tests of what the text actually enables. Text profiles are weaker than behavioural embeddings alone (MRR 0.937 vs 0.956) but complementary (0.962 combined), carry genuinely personal signal (another user's profile drops MRR from 0.776 to 0.477), and can be steered by positive requests — but "no electronic music" can push recommendations *toward* electronic music.

## 1. Business context

- **The need.** Many surfaces (search ranking, conversational recommendation, agentic discovery) need context about the same listener. Repeatedly asking an LLM to interpret full listening history is expensive and "often exceeds practical context budgets".
- **Why text.** Behavioural embeddings are compact and predictive but not "a language-native interface that models can reason over and listeners can inspect, correct, and help refine".
- **Why it's hard.** A persistent profile shared across consumers changes the risk: an unsupported inference propagates everywhere; a prompt update can help one task and hurt another; regenerating from the same inputs may not give the same profile. So the question is "not just how to generate profiles, but how to evaluate, safeguard, and maintain them as shared production context".

## 2. Technical details

**Generation.**
- A cost-efficient instruction-tuned LLM turns *aggregated* behavioural signals over multiple time horizons (not raw interaction histories) plus content metadata into four fields: **Music Taste, Podcast Taste, Audiobook Taste, Listening Rhythms** — separating content preferences from consumption patterns and avoiding unsupported inferences when evidence is sparse.
- Optional user notes ("more jazz") are filtered for relevance and safety, kept distinguishable from observed behaviour, and folded in at the next regeneration — "a controlled refresh loop rather than unrestricted editing of stored text".
- Input and output safeguards target adversarial feedback, sensitive inferences and unsupported claims. Profiles are stored and reused; model and prompt are versioned together so changes can be evaluated pre-deployment and monitored after.
- **Prompt optimisation.** Halving the prompt's instructions preserved factuality and output validity; more aggressive compression degraded both. A DSPy-optimised prompt reached an 80.2% composite objective (average of the evaluation metrics) at about one-third the length of the best hand-written prompt.

**Intrinsic evaluation.** Seven rubric-based LLM judges score factuality, coherence, coverage, specificity, diversity, relevance and safety; each sees only the evidence it needs. Analysing the scores jointly, two components — *semantic richness* and *factual quality* — explain most of the variation, and factuality and relevance are "even slightly at odds". The team calls these "diagnostic signals rather than definitive quality measures".

**Functional evaluation.** Tests of predictive value, user specificity, search ranking and steering, plus stress scenarios (conflicting feedback, prompt injection, sparse histories). "Improving the description is not necessarily the same as improving the representation."

## 3. Impact — potential & realized

**Realized (offline/representation-level results reported in the post).**
- **Future-track prediction** (same ranking architecture): behavioural embeddings MRR 0.956 vs text alone 0.937; combined 0.962 across five runs, with a statistically significant ROC-AUC gain. About 30% of users get better predictions than with embeddings alone.
- **User-specificity control:** an LLM ranks one later-played track among five candidates. The listener's own profile raises MRR from 0.656 to 0.776 (+18.3%, significant); another listener's profile drops it to 0.477 — so it is *whose* profile, not just extra text.
- **Search ranking:** SessionNDCG@7 vs no user context improves 0.9% with profiles, 1.7% with embeddings, 2.2% with both. The combined gain held on a second temporal partition; standalone gains were inconsistent.
- **Steering:** positive requests steered toward all eight tested genres/moods, raising mean Top-20 precision from 56% to 74%; situational requests ("music for deep focus") moved recommendations even more, and multi-turn refinements narrowed progressively. Appending the request to the profile beat regenerating it. Negative requests failed: "no electronic music" can move recommendations toward electronic music, because "the embedding captures the named concept more strongly than its exclusion".

**Not yet shown (stated by Spotify).** Whether steering improves listener satisfaction in deployed experiences; responsiveness to genuine taste shifts; long-term listener value.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — The most complete evaluation story yet for LLM-written user profiles

Natural-language user profiles are a fashionable idea; what makes this worth reading is the measurement design. The "swap in someone else's profile" control is a simple, convincing test that the text carries personal signal rather than just helping the model. The factor analysis of seven judge scores (two latent dimensions, factuality vs relevance in tension) is a useful warning against collapsing LLM-judge rubrics into one number. And the negation failure is a concrete, reproducible limitation of embedding-based steering that many teams will hit.

For data scientists the takeaways are evaluation patterns: test representations by what they enable downstream, include placebo controls, and treat judge scores as diagnostics. Note that all reported gains are offline; there is no online A/B result yet, and the effect sizes on search (+2.2% NDCG combined) are modest.

### Similar / related work

- [**Causal Representations for Generalisable Recommendation**](2026-12-07-spotify-causal-representations-generalisable-recommendation.md) (in this bank) — Spotify's other recent user/item representation work.
- [**Evaluating Netflix Show Synopses with LLM-as-a-Judge**](2026-09-14-netflix-llm-judge-show-synopses.md) (in this bank) — rubric-based LLM judges for generated text in a media product.
- [**From Generation to Scoring: Scaling LLM-Based Semantic Labeling at LinkedIn**](2026-11-04-linkedin-from-generation-to-scoring-llm-semantic-labeling.md) (in this bank) — another production pipeline that generates text representations and has to evaluate them.

### Jargon buster

- **Behavioural embedding** — A vector learned from what a user listened to or clicked; compact and predictive but not human-readable.
- **MRR (mean reciprocal rank)** — Average of 1/(rank of the correct item); 1.0 means the right item is always first.
- **SessionNDCG@7** — A ranking-quality score over the top 7 search results within a session, giving more credit to relevant results ranked higher.
- **DSPy** — A framework that automatically optimises LLM prompts against a metric instead of hand-tuning them.
- **Preference steering** — Changing recommendations from a user's typed request ("more jazz") by modifying the representation the recommender uses.
