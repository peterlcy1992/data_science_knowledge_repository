---
id: arxiv-ai-visibility-score-geo-brand-noise
title: "What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO"
source: "arXiv (cs.IR) — Pratyush Kumar & Nisha Kumari (Ranqo Labs)"
url: "https://arxiv.org/abs/2612.20318"
published: "2026-12"
added: "2026-12-16"
category: product-analytics
tags: [generative-engine-optimization, ai-visibility-score, brand-tracking, generalizability-theory, variance-components, minimum-detectable-change, measurement-reliability, preregistration, regression-to-the-mean, share-of-voice, claude]
novelty: 3
sourced_via: "full-text fetch"
discovered_via: "daily refresh backlog (catalog.json)"
---

# What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO

**Source:** [arXiv (cs.IR) — Kumar & Kumari (Ranqo Labs)](https://arxiv.org/abs/2612.20318) · Published 2026-12 · Added 2026-12-16
**Category:** Product Analytics & Metrics · **Tags:** `generative-engine-optimization`, `ai-visibility-score`, `brand-tracking`, `generalizability-theory`, `variance-components`, `minimum-detectable-change`, `measurement-reliability`, `preregistration`, `regression-to-the-mean`, `share-of-voice`, `claude`

## TL;DR

Ranqo ran its own AI-visibility tracker on Claude in an experiment whose analysis plan was hashed before data collection.
- **Scale.** 2,016 answers to 96 buyer questions in 12 categories, each checked for 30 roster brands: 60,480 brand checks. Seven tracker setups ran over three days.
- **What the score is made of.** A generalizability-theory decomposition finds:
  - about half the variance in whether an answer names a brand is the brand itself (51.4% with the tracking instruction);
  - 29.6% is how the brand fits the particular questions;
  - the day of the run is 3.0%.
- **How big a real change must be.** At 20 questions, a brand named in 20–40% of answers must move about **18.1 points** before a change is real, and about **30.6** if the question list changed.
- **Design rule.** Adding questions beats repeating them.
- **Tracker settings matter.** Moving from Sonnet 5 to Sonnet 5.5 reordered brands more than a rerun did.
- **Search and stature.** There was no evidence that web search helps little-known brands more (p = 0.137).

## 1. Business context

- **The product being measured.** AI visibility trackers keep a fixed list of buyer questions per category. They ask one or more engines each question on a schedule, often weekly, and report the share of answers that name the brand. That share is the visibility score that generative engine optimization (GEO) tries to raise. Trackers often add share of voice and the brand's position in the answers.
- **The decision problem.** A marketing team sees its score fall a few points, launches pages or outreach, and later reports a rise as the result. To read either move, the team needs to know:
  - how much of the score belongs to the brand and how much to the particular question list;
  - how big a change must be before it exceeds the noise of asking again;
  - what the tracker's own settings (instruction, web search, model version) put into the number.
- **The gap.** Prior work (cited as Kirsten et al., Grossman et al., Mizrahi et al., Chen et al.) shows a single answer is a noisy draw. To the authors' knowledge, no study had split a brand's score into components in one crossed design that also varies the tracker's settings, or reported detectable change by brand level.
- **Prior study.** The authors' earlier *GEO at Scale* (Kumar, 2026) measured 102,025 answers from five engines in Ranqo's tracking data. Global brands were named in 73% of unbranded answers, mid-market brands in 44% and niche brands in 11%. This paper asks how much of such a score is real.
- **Why this matters for analysts.** This is a textbook measurement-reliability exercise for a new marketing KPI:
  - variance components;
  - decision studies (how many questions, how many repeats);
  - minimum detectable change (MDC) by level band;
  - an explicit list of what a vendor must disclose with every score.
- **Conflict of interest, disclosed.** The authors are co-founders of Ranqo, and the tracker, its instruction and its parser are Ranqo's product. The model and analysis plan were fixed and SHA-256-hashed on 30 November 2026, before collection. Each analysis script was hashed before it first read the main data. Every confirmatory test is reported whichever way it came out.

## 2. Technical details

### Measurement model

- **Visibility score.** V_b is the question-balanced share of answers naming brand *b*, in points. An answer that only asks a clarifying question counts as naming no brand.
- **Other reported metrics:**
  - roster named rate (share of the 30 roster brands an answer names);
  - mean reciprocal rank;
  - share of voice over a stated brand set K. Its level depends on K, so levels are compared only within one K.
- **G-study.** Brands are crossed with questions and days, and asks are nested in question-days:
  Y_bqor = μ + brand + question + day + all their interactions + ask + residual.
  - Components are estimated by expected mean squares on 0/1 data, pooled over categories, with negatives left untruncated.
  - Intervals use a delete-one-category jackknife.
- **D-study.** Projects relative error (for ranking brands) and absolute error (for a brand's level) to other numbers of questions *n_q* and answers per question *n_a*. It yields:
  - Eρ², the reliability of the brands' order;
  - Φ, the reliability of a brand's level.
- **Change over time for one brand:**
  - same question list: Var_same = 2(σ²_o:b + σ²_qo:b/n_q + σ²_e:b/(n_q·n_a));
  - new list each run: Var_new = Var_same + 2σ²_q:b/n_q.
  - MDC95 = 1.96·√Var and MDE80 = 2.80·√Var.
  - A parallel "gap" variance gives the margin two brands read on the same answers must exceed before one leads.

### Three propositions (proofs in the appendix)

- **P1, questions beat repeats.** Var(V_b) = Var_q(p_bq)/n_q + E_q[p(1−p)]/(n_q·r).
  - At a fixed answer budget, variance is smallest at r = 1.
  - With costs, r\* = √(E[p(1−p)]/Var_q(p) · c_q/c_a), which is Cochran's two-stage allocation.
  - Repeating a question shrinks only the answer-to-answer term.
- **P2, stability is not accuracy.** Repeated runs of one fixed list reveal only the day and question×day terms, because the list term cancels in every difference. A tracker's week-to-week noise band therefore understates how far a score can sit from the brand's true visibility. Two trackers with different lists can disagree by more than either's noise band.
- **P3, splitting brands by the same answers manufactures a stature effect.** Regress the search effect (Y₁ − Y₀) on the search-off score Y₀ and the slope is −(1 − ρ₀) even when search helps every brand equally. This is the classic change-on-initial-value artifact (Oldham 1962; Blomqvist 1977). On an outside stature measure the slope is 0. So stature is measured from outside the answers.

### Design

- **Categories and questions.** 12 buyer categories:
  - software: CRM, project management, email marketing, accounting;
  - apps and services: VPN, language learning, budgeting;
  - consumer goods: running shoes, headphones, skincare;
  - travel and finance: hotel chains, online brokers.
  
  Each category has eight unbranded English questions asking for a choice: four from Google's People Also Ask and four from Ranqo's question generator. That gives 96 questions.
- **Rosters.** 30 brands per category (360 brands in all), frozen before any question was asked. Each category has ten brands per third of an **outside stature** measure: the mean of within-category z-scores of log Wikipedia pageviews, log branded Google search volume and negative log Tranco rank.
- **Seven setups,** all built by the tracker's own code:

| Setup | Tracking instruction | Web search | Model | Role |
|---|---|---|---|---|
| none_on | none | on | claude-sonnet-5-5 | base |
| none_on_repeat | none | on | claude-sonnet-5-5 | placebo repeat |
| none_off | none | off | claude-sonnet-5-5 | search contrast |
| full_on | full | on | claude-sonnet-5-5 | base with instruction |
| full_on_repeat | full | on | claude-sonnet-5-5 | placebo repeat |
| full_off | full | off | claude-sonnet-5-5 | search contrast |
| full_on_s5 | full | on | claude-sonnet-5 | model release |

  - The "full" instruction among other things points the engine to community and review sites by name.
  - Search is offered through Anthropic's web search tool.
- **Collection.** Each setup asked each question once a day on 30 Nov, 1 Dec and 2 Dec 2026, in a seeded random order interleaved across setups. That is 288 answers per setup and 2,016 in all; no answer failed.
- **Readers.** Each answer was read three ways, blind to setup:
  1. **Ranqo's production parser** (built on Claude models);
  2. **a plain alias matcher**, matching whole-word names after removing web addresses;
  3. **a "class check"** (claude-sonnet-5 with thinking), labelling answer status, "no winner named" and a "source caveat".
  
  The plan fixed in advance that the parser would be the reader of record unless its F1 on a 100-answer selection set fell below 0.85. It scored 0.995; the alias matcher scored 0.956.
- **Gold labels.** 350 seeded answers (10,500 brand-level labels):
  - **Coders:** four AI coders, two on claude-opus-5-5 and two on claude-fable-5-2, working independently from a written label guide.
  - **Settlement:** 153 cells were settled, 88 by three-coder agreement and 65 by the first author, blind to coder values, setup and model.
  - **Agreement (Krippendorff's α):** 1.000 for "named", 0.992 for status, 0.985 for source caveat, 0.913 for sentiment and 0.913 for no winner named.
  - The authors flag that these are AI labels and that coders and readers are both Claude models. The alias matcher serves as the reader that is not a model.
- **Inference.**
  - **Setup contrasts:** a studentized sign-flip test over the 96 per-question differences (100,000 flips), with paired-t intervals and a category-stratified question bootstrap.
  - **Multiple testing:** Holm correction within four test families.
  - **Placebos:** repeat-vs-repeat contrasts.
  - **Equivalence:** TOST at ±2 points.
  - **Rank agreement:** Kendall's τ_b, with RBO as a secondary measure (500 random tie-breaks).
  - **Planned hypotheses:**
    - H2: the instruction raises Reddit searches, Reddit citations and source caveats;
    - H3: search helps little-known brands more;
    - H5: brand scores agree less across the two question sources;
    - H6: Sonnet 5 vs. 5.5 agree less than repeats.

## 3. Impact — potential & realized

### What a score is made of (variance components, % of total)

| G-study | Brand | Question | Brand × question | Residual | Day (jackknife upper bound) | SE at 20 questions (pts) |
|---|---|---|---|---|---|---|
| none (pooled with repeat) | 50.1 | 2.6 | 32.8 | 13.0 | 1.4 (3.7) | 5.4 |
| full (pooled with repeat) | 51.4 | 2.6 | 29.6 | 13.3 | 3.0 (5.2) | 5.7 |
| none_off | 50.7 | 2.0 | 31.9 | 15.4 | −0.1 (0.1) | 5.1 |
| full_off | 53.0 | 2.7 | 30.2 | 14.0 | 0.0 (0.4) | 5.4 |
| full_on_s5 | 50.1 | 1.4 | 26.2 | 22.0 | 0.2 (0.7) | 5.4 |

- **Two planned expectations held:**
  - brand × question exceeds the residual in both two-ask studies (difference 0.0231 [0.0135, 0.0327] without the instruction; 0.0203 [0.0107, 0.0300] with it);
  - day components stay under 5% in all five studies, judged as planned by the point estimate.
- **Design rule from P1.** The optimal asks per question, when a new question costs as much as an answer, is 0.63 [0.54, 0.72] without the instruction and 0.67 [0.55, 0.79] with it. Both are below one, so **ask each question once and spend extra answers on more questions.**
- **Reliability of brand order.** At 20 questions asked once, Eρ² = 0.955. A 20-question score orders brands of different stature reliably, but a small change or a close rivalry needs the larger margins below.

### How much change can be detected (MDC95, points, 20 questions asked once per run)

| Setup | List | Under 20% band (mean level 1.7–2.5%) | 20–40% band | 40–60% band | All brands |
|---|---|---|---|---|---|
| Without instruction | same list | 6.2 | 13.5 | 14.4 | 8.1 |
| Without instruction | new lists | 8.6 | 27.9 | 31.0 | 15.0 |
| With instruction | same list | 6.1 | **18.1** [15.0, 20.9] | 19.2 | 9.8 |
| With instruction | new lists | 9.2 | **30.6** | 33.2 | 15.8 |

- **Leading a rival.** Two brands in the 20–40% band, read on the same answers, must differ by about **23.5 points** [20.6, 25.7] before one leads (8.9 for rarely named brands). Because that is more than the band's width, "at 20 questions no lead inside the band can be told from noise."
- **Power.** MDE80 at 20–40% is 25.9 points.
- **More questions help, especially across lists:**

| Design (20–40% band, with instruction) | MDC95 same list | MDC95 new list |
|---|---|---|
| 20 questions asked once | 18.1 | 30.6 |
| 20 questions asked three times (60 answers) | 13.9 | 28.4 |
| 60 questions asked once | 13.1 | 19.4 |
| 50 questions asked once | 13.6 | 20.8 |

- **Against the plan's expectation.** The plan expected a same-list MDC95 near 20 points. Across all brands it is lower (8.1–9.8) because most roster brands are rarely named. In the middle bands it is close to 20 with the instruction.
- **Band caveats.** The 40–60% band rests on 11–12 brands, and its bootstrap may understate uncertainty.

### What the tracker's settings change

- **Instruction (H2, partly supported).**
  - **Reddit in a query:** 91.0% of answers with the instruction searched for Reddit [85.6, 96.4], against 0% without.
  - **Reddit citations:** Claude's search tool returned **no Reddit page in any setup**, so no answer cited one. H2 is not supported for citations.
  - **Source caveat:** up 52.8 points with search [44.4, 61.1] and 27.1 without [20.2, 34.0]. The interaction is 25.7 points.
  - **Named rate:** rose slightly but significantly (+0.98 points with search, +1.56 without). It was equivalent within ±2 points for the with-search contrast (TOST p = 0.001).
  - **Exploratory:** distinct pages retrieved per answer roughly doubled (9.6 → 18.1), and review-site citations rose from 2.8% to 11.5%.
- **Search (descriptive).**
  - No significant change in roster named rate: +0.68 points without the instruction, +0.10 with it; both within ±2 in an exploratory equivalence check.
  - Brand order agreed less between search on and off (τ_b 0.77 / 0.76) than between repeats (0.90), in 11 of 12 categories. These rank comparisons were not tested.
- **Model release (H6, supported).**
  - Sonnet 5 vs. Sonnet 5.5: mean τ_b 0.78 vs. 0.90 for repeats, a difference of −0.121 (p = 0.007, exact), lower in 9 of 12 categories.
  - Secondary RBO: −0.049 at persistence 0.9 (p = 0.046) and −0.048 at 0.8 (p = 0.157).
  - Sonnet 5.5 names 1.87 more roster-brand points [1.12, 2.63].
  - Sonnet 5 gave the source caveat in 0 of 288 answers; Sonnet 5.5 in 52.8%.
- **Question source (H5, not supported).**
  - Agreement across Google-PAA vs. generated questions was not detectably lower than within a source (Δτ_b −0.013, p = 0.681).
  - The within-source baseline is partly a cross-intent comparison, which the authors note.
- **Placebos.** Neither repeat contrast found a difference. C0f passed TOST at ±2 points.

### Search and stature (H3, not supported)

- **Outside-stature slope.** The slope of the search effect on outside stature, with category effects and SEs clustered by category, is **+1.31 points per unit** (SE 0.81, p = 0.137; wild cluster bootstrap p = 0.124). It is positive, against the prediction.
  - 95% interval: −0.48 to 3.10.
  - A search gain above 0.13 points for the least-known third is ruled out at the 95% level.
  - A pre-unblinding null simulation rejected 5.05% of the time, so the test keeps its false-positive rate.
- **By stature third,** the mean search effect is 1.39 points (best-known), 1.04 (middle) and −0.38 (least known).
- **P3 in action.** Using the search-off score from the same answers as "stature" gives a slope of −0.071 (SE 0.019), which reads as "search helps the little-known". An instrumental-variable slope using a third day's search-off answers is still −0.047, because those answers share the same brand × question deviations. Only the outside measure is free of that error.

### Reading the answers

- **Production parser.** F1 0.998 [0.996, 1.000] on whether a brand is named. At answer level, precision is 0.999 and recall 0.998. First-mention order is exact in 95.3% of cases and list rank in 88.8%.
- **Alias matcher.** F1 0.959. Recall is only **0.440 on brands whose names are everyday words**, against 0.983 for the parser.
- **Share of voice.** The parser's error is 0.011 points, against 0.466 points between repeats. The alias matcher's is 0.416, close to that run-to-run noise.
- **Sentiment is weak.** Ordinal α is 0.40. The parser calls neutral 184 of 904 mentions the coders read as positive, a −9.1-point bias on a 0–100 scale that repeats do not show.
- **Class check.** Agreement with the gold labels: status 100%, source caveat 98.0%, no winner named 91.2%. Rogan–Gladen corrections are reported; for Sonnet 5 the correction gives an impossible −4.4%.

### The authors' reading rules and reporting minimum

**Rules for reading a score** (Claude, with the instruction and search on):
1. Judge a change against the MDC for the brand's own level: about 6.1 points for a rarely named brand and 18.1 at 20–40%.
2. Use the new-list figure (30.6) when the questions have changed, and before trusting a gap between two tools.
3. A lead over a rival in the 20–40% band needs about 23.5 points.
4. Ask more questions rather than repeating them.
5. Treat any change of model, search or instruction as a break in the trend.

**Worked example.** A brand that falls from 35% to 27% (8 points) on 20 questions has not changed beyond noise. A fall to 15% (20 points) clears the bar on an unchanged list but not on a changed one. At 50 questions the 18.1-point bar falls to 13.6.

**What a tracker should report with each score:**
- the number of questions, the asks per question and whether the list is fixed;
- the MDC for the brand's level;
- parser accuracy, plus the answers themselves;
- the brands its share of voice counts;
- engine and model version, collection dates, search setting and whether an instruction is sent.

### Limitations (as stated)

- **Narrow scope.** One engine (Claude) in two model versions, English, no location set, three days. Twelve chosen categories, with brands and questions drawn by seed from fixed-rule pools, so the estimates apply to these categories.
- **Unvalidated.** Criterion validity against an outside measure of visibility is out of scope.
- **Future work.** A later version will fit log-odds (logistic mixed) models, check the new-list figures on separate question lists, and report agreement of brands' true scores across setups.
- **Data access.** Data and code are available on request; the answer text and Ranqo's production code are not shared.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — classical G-theory done carefully on a hot KPI, producing the error bars the AI-visibility industry has been missing

**What's new and what isn't.**
- **Not new:** the methods are classical — generalizability theory (Cronbach; Brennan), Cochran's two-stage allocation, minimum detectable change and regression to the mean.
- **New:**
  - a crossed design that varies the tracker's *own* knobs (instruction, search, model);
  - MDC broken out by brand-level band, same-list vs. new-list;
  - a clean demonstration (P3) that the popular "search helps small brands" finding can be a regression-to-the-mean artifact when stature is read off the same answers.
- **Rigor.** The pre-registration, with hashes, placebos, TOST and reporting of null results, is better than most industry measurement work. That matters given the authors' commercial stake.

**Why a product/marketing analyst should care.**
- **The core lesson transfers directly to any KPI built from sampled LLM outputs.** The brand × question term (about 30%) only shrinks with *more questions*, never with more repeats, and it does not show up in week-over-week noise (P2).
- **Most weekly movements are noise.** An 8–10-point weekly move for a mid-visibility brand on a 20-question tracker is indistinguishable from noise.
- **Vendors disagree by construction.** Two vendors with different question lists can legitimately disagree by about 30 points.
- **Model upgrades break the series.** Treat a model-version change like a metric-definition change: annotate the series break and do not read through it.

**Caveats.**
- **Generalizability.** One engine (Claude), three days, an English roster and 12 categories. The MDCs are only as general as those components; other engines and longer horizons (drift) may have larger day terms.
- **Linear scale.** Variance components were estimated on the linear 0/1 scale, and the authors plan logistic mixed models next.
- **Model-made ground truth.** The gold labels are AI-coded by Claude models, with the readers also Claude-based, partly offset by the non-model alias matcher.
- **Conflict of interest.** The reporting checklist conveniently favours trackers with good parsers, though the parser's numbers are strong on the evidence shown.

**Likely copiers.** AI-visibility vendors, as a reporting standard, and in-house brand and marketing-analytics teams deciding question-list size and alert thresholds.

### Similar / related work

- [**Query Trees: A Measurement Theory for Auditing Brands in Generative Answers**](2026-12-16-arxiv-query-trees-brand-audits-generative-answers.md) (in this bank) — sibling paper from the same day. Its theory organises prompts into a tree and decides at which level a KPI can be reported, and its three-engine Japanese study reaches the same "more phrasings beat more reruns" conclusion via a repetition-ceiling theorem.
- [**Ask Again: Answer-List Instability in Generative Engines**](2026-11-24-arxiv-ask-again-answer-list-instability-generative-engines.md) (in this bank) — 200 prompts × 50 runs on three engines; documents the rerun noise and close-leader detection problem this paper turns into MDC bars.
- [**Measuring AI Search Visibility for AEO and GEO**](2026-11-30-arxiv-measuring-ai-search-visibility-citation-metrics.md) (in this bank) — a measurement model and identification results for citation metrics, with a reporting checklist; a close conceptual neighbour.
- [**Agentic RAG Evaluation: Budget Allocation Across Questions, Trajectories, and Reads**](2026-10-06-arxiv-agentic-rag-evaluation-budget-allocation.md) (in this bank) — the same generalizability-theory "questions vs. repeats" budget logic applied to agentic-RAG evaluation.
- [**Generative Engine Optimization at Scale: Measuring Brand Visibility Across AI Search Engines**](https://arxiv.org/abs/2606.20065) — Kumar (2026); the authors' earlier observational study (102,025 answers from five engines) whose stature ladder this paper interrogates.
- [**The Popular Get More Popular: Auditing Brand Bias in Generative Search**](https://arxiv.org/abs/2611.07614) — Monaco, Lenti & Pierri (2026); a brand-popularity-bias audit whose search-volume comparison is repeated descriptively in the appendix.

### Jargon buster

- **Generalizability theory (G-study / D-study)** — A framework that splits a score's variance into parts due to each facet of the measurement design (brand, question, day, answer). A G-study estimates the parts; a D-study projects how precise the score would be with other numbers of questions or repeats.
- **Brand × question variance** — How much a brand's visibility depends on which particular questions are on the list, beyond its overall level. It falls only as more questions are added.
- **Minimum detectable change (MDC95)** — The smallest change in a score that can be distinguished from noise at the 95% level, here 1.96 × the standard deviation of the difference between two runs.
- **Regression to the mean (change-on-initial-value artifact)** — Regressing a change on its own noisy starting value yields a negative slope even when nothing changes. That is why "search helps low-visibility brands" can appear spuriously.
- **TOST (two one-sided tests)** — An equivalence test: a difference counts as "practically zero" if its 90% interval lies entirely inside a pre-set margin, here ±2 points.
