---
id: arxiv-naver-user-satisfaction-ai-summaries
title: "User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER"
source: "arXiv (cs.IR) — Jina Lee, Young-In Song, Jung Ah Park, Hee-Cheol Seo & Tetsuya Sakai (Waseda University; NAVER Corporation)"
url: "https://arxiv.org/abs/2612.28886"
published: "2026-12"
added: "2026-12-18"
category: search-ranking
tags: [search-satisfaction, llm-as-judge, session-level-evaluation, ai-generated-summaries, good-abandonment, behaviour-logs, user-study, quadratic-weighted-kappa, implicit-feedback, naver]
novelty: 3
sourced_via: "full-text fetch"
---

# User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER

**Source:** [arXiv (cs.IR) — Lee, Song, Park, Seo & Sakai (Waseda / NAVER)](https://arxiv.org/abs/2612.28886) · Published 2026-12 · Added 2026-12-18
**Category:** Search & Ranking · **Tags:** `search-satisfaction`, `llm-as-judge`, `session-level-evaluation`, `ai-generated-summaries`, `good-abandonment`, `behaviour-logs`, `user-study`, `quadratic-weighted-kappa`, `implicit-feedback`, `naver`

## TL;DR

NAVER's AI Briefing (AIB) answers many queries at the top of the results page, so a satisfied searcher and one who gave up can leave the same click-free trace. The authors turn each search session into a compact "session card" built from behaviour logs only. An off-the-shelf LLM (GLM-5.3-Flash, temperature 0, no fine-tuning) rates the session on a 5-point satisfaction scale and explains its rating. Against 109 participants' own ratings of 1,523 sessions, the judge reaches QWK 0.484, which the authors call moderate agreement, and 87.3% of its labels fall within one point. It then ran unchanged on 21,258 production sessions, where judged satisfaction fell from 4.05 (head queries) to 3.59 (hard-tail queries).

## 1. Business context

- **The measurement problem.** Since March 2025, an AI-generated summary (AIB) has sat at the top of NAVER's SERP. Searchers "can now get an answer without clicking anything", so "a user who reads the summary and leaves satisfied produces the same trace as one who gives up". "Good abandonment" existed before, but the paper cites studies finding that with AI summaries users click fewer results and more often end the session on the SERP.
- **Why clicks break.** Click-based measures "treat a click as a sign of success". If many good outcomes produce no click, those measures "become unreliable".
- **Why sessions, not documents.** Prior LLM-labelling work (TRUE, CLUE) predicts *document-level usefulness*. The authors argue the platform cares about the whole session, from first query through every SERP. Satisfaction "also reflects the comfort or effort involved", and a session can yield useful information yet still be rated low.
- **Why prior methods don't transfer to production.** TRUE and CLUE "take explicit user feedback—session satisfaction ratings—among their prompt inputs". Those exist only in lab studies, so "neither method can be applied where the measurement is most needed". Concurrent work (Wang et al. 2026b) predicts satisfaction with AI overviews from behaviour, but for the overview shown for a single query.
- **The bet.** A judge that uses only what production logs contain, and outputs an explanation as well as a label, would let the platform "trace a low satisfaction label to a specific point in the session rather than relying on an aggregate metric".

## 2. Technical details

**User study.**
- 109 NAVER employees from engineering and research teams, over roughly 10 days. Each recorded at least 4 and up to 20 sessions.
- Three task types:
  - **Task 1 (high AIB exposure):** queries containing one of seven AIB-triggering terms (meaning, comparison, recommendation, method, recipe, how to, storage method) or a close variant.
  - **Task 2 (hard):** 10 queries per participant drawn from NAVER logs where sessions had multiple reformulations, used "as a behavioural proxy for difficulty".
  - **Task 3:** free search on self-chosen topics.
- At session end, participants answered whether they found the information, a 5-point satisfaction label (1 very dissatisfied to 5 very satisfied), and a reason. Each level is defined by "how comfortable or frustrating the search felt overall, rather than whether the information need was met". Participants could discard sessions with extension issues or recording mistakes.

**Logging (Whale browser extension).** Whale is NAVER's Chromium browser. The extension recorded page loads, clicks, scroll positions, hovers (pointer rests of at least 100 ms) and text selection. It also stored every SERP "block" (rank, area name, number of documents), which block each click or hover fell in, result titles, snippets and dates, the full AIB text, and HTML plus a screenshot of every new page.

**Block states.** Each block gets one of four states:

| State | Definition |
|---|---|
| never_on_screen | No part of the block entered the viewport |
| passed | On screen for less than 1,000 ms |
| considered | On screen for 1,000 ms or more, not clicked or interacted with |
| used | Clicked or interacted with |

**Session cards.** A processing script condenses each session into a JSON card with one step per query. Each step holds the query, the deepest scroll depth, every block with type, rank, state and time on screen, the AIB text, titles/snippets/dates for blocks the user looked at or used, and opened documents with text, date and time on screen. Raw timestamps and document content are pre-processed in code "so that the LLM judges the card rather than having to measure it". The card omits anything that could leak the ground truth (e.g. whether the need was resolved, or the participant's reason).

**LLM judge.**
- GLM-5.3-Flash, no fine-tuning, temperature 0, via a batch API, with a prompt describing how to judge a session from behaviour and the content the user interacted with.
- The prompt was tested in a preliminary stage with 6 participants and 30 sessions.
- Since temperature 0 is not deterministic, each card is judged twice. The two labels are averaged and rounded half down, by analogy with using two or more human assessors.
- Output: a satisfaction label, a need_resolved flag and free-text reasoning naming where the session succeeded or struggled.

**Metrics.** QWK (primary, because labels are ordinal and QWK corrects for chance and label distribution), accuracy, macro- and weighted-F1, MAE.

## 3. Impact — potential & realized

**Realized: agreement with participants' labels (Table 1).**

| Task | n | Accuracy | QWK | Macro-F1 | Weighted-F1 | MAE |
|---|---|---|---|---|---|---|
| 1 | 710 | 0.459 | 0.475 | 0.330 | 0.451 | 0.683 |
| 2 | 465 | 0.413 | 0.501 | 0.309 | 0.410 | 0.729 |
| 3 | 348 | 0.391 | 0.463 | 0.306 | 0.387 | 0.764 |
| Overall | 1,523 | 0.429 | 0.484 | 0.320 | 0.425 | 0.716 |

- 87.3% of judged labels are within one point of the participant's label.
- The judge is "most reliable at the top of the scale": 87% of sessions rated 5 by participants are judged 4 or 5.
- Low labels are rare: label 1 is 2.8% of all data.
- Two worked examples (a multi-query insurance-comparison session rated 2, a single-query WiFi-rental session rated 5) show the judge matching both label and rationale. These are illustrations, not a systematic rationale evaluation.

**Realized: behaviour vs. satisfaction in single-query sessions (Table 2, participants' labels).**

| Group | n | Mean label | Resolved | Deepest scroll | Docs opened |
|---|---|---|---|---|---|
| Scroll ≤25% | 433 | 4.37 | 96% | 10% | 0.71 |
| Scroll 26–50% | 252 | 4.03 | 94% | 39% | 1.77 |
| Scroll 51–75% | 182 | 3.77 | 91% | 63% | 2.37 |
| Scroll >75% | 234 | 3.30 | 78% | 88% | 2.68 |
| AIB used | 606 | 4.18 | 96% | 38% | 1.40 |
| AIB not shown | 361 | 3.60 | 83% | 53% | 2.32 |

- Top-quarter vs bottom-quarter scroll: a 1.07-point difference (95% CI [0.82, 1.32]).
- AIB used vs not shown: 0.58 points (95% CI [0.42, 0.73]). The authors say "part of this difference may reflect the effort saved by the AIB". They note it contrasts with Google experiments where AI Overviews' presence had no statistically significant effect on satisfaction.
- Across all sessions, mean participant label falls from 4.01 (no document opened) to 3.64 (three or more opened). Here "more clicks go with lower satisfaction", the opposite of the click-as-success assumption.
- These are observational associations within a study population of NAVER employees. Sessions where the AIB was shown but not used are not reported in this table.

**Realized: production run (Table 3).** All card fields could be recovered from NAVER's search logs. The judge ran on 21,258 sampled production sessions "without any modification to the prompt or the structure of the card".

| Tier | n | Mean | Resolved | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|
| Head | 1,990 | 4.05 | 96.8% | 7.3% | 21.3% | 41.0% | 30.4% |
| Torso | 7,277 | 3.96 | 96.0% | 8.1% | 25.2% | 41.1% | 25.6% |
| Tail | 5,446 | 3.85 | 93.8% | 10.4% | 27.4% | 40.9% | 21.3% |
| Hard tail | 6,545 | 3.59 | 87.7% | 16.5% | 34.0% | 35.8% | 13.6% |
| All | 21,258 | 3.83 | 93.0% | 11.2% | 28.1% | 39.4% | 21.2% |

- Production logs have no satisfaction labels, so "the judge's accuracy cannot be measured on them". The evidence is that the label distribution follows the known pattern that rarer queries are harder to serve.
- The sample leans toward rare queries: 9% head, more than half tail, 31% hard tail.

**Potential.**
- A label-free, explainable session-satisfaction metric for SERPs where clicks no longer signal success. The authors say it can "reveal where searchers struggle, helping the platform identify their pain points".
- The card format is the portable part: "any log source from which the card can be assembled is sufficient".
- Not shown in the paper: use as an A/B test metric, comparison against a click-based or supervised baseline, or calibration of the judge's label distribution against ground truth in production.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a clean, production-transferable recipe for session-level LLM satisfaction labels, with modest agreement and limited validation

**What is new.** Two design choices make this useful compared with TRUE/CLUE-style judges. The judge's input contains nothing production logs lack, and the unit is the whole session rather than a document. The "session card" idea is the real contribution: do the measuring in code (block states, dwell, scroll depth), and give the LLM only a compact narrative to judge. The finding that AIB use goes with *higher* satisfaction on NAVER, while Google studies found no significant effect, is interesting but associational.

**How strong is the evidence?** QWK 0.484 is moderate. Macro-F1 of 0.32 says the judge does poorly on individual classes, especially the rare low labels, which are the ones a platform most wants to find. There is no baseline (a click/dwell model, or a simple regression on scroll depth and docs opened), so we cannot tell how much the LLM adds over a few features. Table 2 suggests those features alone carry a lot of signal. Participants were NAVER engineers and researchers on assigned tasks, and the production check is only face validity (head > tail), not accuracy.

**What a working data scientist would do with it.**
- If your SERP or app now answers in place (AI summaries, answer cards), stop treating CTR or "has click" as success. Build block-level visibility states (never seen / passed / considered / used) from viewport logs. They are useful features even without an LLM.
- Use the card-plus-LLM judge as a *diagnostic* layer: sample low-rated sessions, read the reasons, cluster them into pain points. Its explanations are the most actionable output.
- Before using judged satisfaction as an experiment metric, collect a small labelled set from real users and check it, and test sensitivity on known-good and known-bad launches. Report agreement by label, not just QWK. Judged-label means may be shrunk toward the middle.
- Copy the "judge twice, average" trick for temperature-0 nondeterminism, and log the disagreement rate.

### Similar / related work

- [**LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest**](2026-10-08-pinterest-llm-relevance-assessment-search-evaluation.md) (in this bank) — LLM judges for search evaluation at scale, at the query–result relevance level rather than session satisfaction.
- [**Can Programs Replace LLM Judges? Executable Program Judges for Scalable and Efficient Relevance Labeling**](2026-11-19-arxiv-execjudges-program-judges-relevance-labeling.md) (in this bank) — another angle on cheap, scalable labelling; relevant to the "do the measuring in code" design of session cards.
- [**Measuring AI Search Visibility for AEO and GEO**](2026-11-30-arxiv-measuring-ai-search-visibility-citation-metrics.md) (in this bank) — measurement questions raised by AI answers on search pages, from the publisher's side.
- [**Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing**](2026-11-24-arxiv-transport-safe-llm-agent-evaluation-judge-error.md) (in this bank) — how LLM-judge error can shift between a validation set and deployment, which applies to the user-study-to-production move here.
- [**From User Behaviors to Satisfaction Judgments: Reasoning about User Satisfaction with AI Overviews**](https://arxiv.org/abs/2611.10715) — Wang et al. (2026b); concurrent work predicting satisfaction with the AI overview of a single query.
- [**AI in Search Reduces Publisher Referrals Without Improving User Experience: Experimental Evidence**](https://arxiv.org/abs/2608.18352) — Wang et al. (2026a); a Google experiment finding no significant satisfaction effect from AI Overviews, which the paper contrasts with its AIB result.
- **CLUE: Using LLMs for judging document usefulness in web search evaluation** — Wang et al. (CIKM 2025); document-level usefulness with ordinal cascaded prompting, uses explicit feedback as input.
- **LLM-driven usefulness judgment for web search evaluation (TRUE)** — Dewan et al. (ICTIR 2026); task-aware rubric for document usefulness labels.
- **Good abandonment in mobile and PC internet search** — Li, Huffman & Tokuda (SIGIR 2009); the original framing of no-click success.

### Jargon buster

- **Good abandonment** — A session that ends without a click because the user already got the answer on the results page; it looks like failure in click logs.
- **Session card** — The paper's condensed JSON summary of one search session (queries, scroll depth, block states and dwell, opened documents) that the LLM reads instead of raw logs.
- **Block state** — A label for each SERP section: never on screen, passed (<1 s), considered (≥1 s, no interaction) or used (clicked/interacted).
- **Quadratic Weighted Kappa (QWK)** — An agreement score for ordinal labels that corrects for chance and penalizes disagreements by the square of their distance; 0 is chance, 1 is perfect.
- **Head / torso / tail / hard tail** — Query-frequency tiers, from very common queries to extremely rare ones.
- **LLM-as-a-judge** — Using a language model with a rubric prompt to assign labels that humans would otherwise assign.
