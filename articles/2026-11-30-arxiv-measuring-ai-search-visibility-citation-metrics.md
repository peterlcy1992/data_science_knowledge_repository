---
id: arxiv-measuring-ai-search-visibility-citation-metrics
title: "Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure"
source: "Elementera AI (arXiv cs.IR)"
url: "https://arxiv.org/abs/2611.36697"
published: "2026-11"
added: "2026-11-30"
category: search-ranking
tags: [generative-engine-optimization, ai-search, citation-stability, measurement-model, estimands, identification, collider-bias, clustered-inference, occupancy-models, preregistration, reporting-checklist]
novelty: 4
sourced_via: "full-text fetch"
---

# Measuring AI Search Visibility for AEO and GEO: What Citation Metrics from ChatGPT, Google AI Overviews and Perplexity Measure

**Source:** [Elementera AI (arXiv cs.IR)](https://arxiv.org/abs/2611.36697) · Published 2026-11 · Added 2026-11-30
**Category:** Search & Ranking · **Tags:** `generative-engine-optimization`, `ai-search`, `citation-stability`, `measurement-model`, `estimands`, `identification`, `collider-bias`, `clustered-inference`, `occupancy-models`, `preregistration`, `reporting-checklist`

## TL;DR

Every AI-search "citation rate" or "visibility score" is an average of one cell quantity: the probability that a source is shown for a query, through a capture path, on an occasion and draw. Two such numbers are rarely comparable because they average over different things. The paper gives a measurement model and proves what designs can identify. Separating noise from real change needs at least two draws per query per occasion. Query-only bootstrap intervals lose coverage as more queries are added. The citation list shown with an answer is a collider, so conditioning on it can bias estimates in ways that more data and better parsing do not remove. It ends with a reporting checklist and claims nothing about the effect of AEO/GEO actions.

## 1. Business context

Publishers, marketers and researchers track which sources ChatGPT, Google AI Overviews/AI Mode, Gemini and Perplexity cite. This is often sold as answer engine optimization (AEO) or generative engine optimization (GEO). Reported metrics include the share of queries where a source is cited, day-to-day overlap of cited sets, the share of cited sites outside the organic top ten, and per-brand visibility scores. Published figures differ widely, and the differences are usually read as facts about the engines.

The authors argue that many differences are artefacts of what each number averages over. The four authors founded Elementera AI, which sells AI-visibility measurement (product: Lenz). The paper states this conflict of interest, and one exhibit is a preregistered test that failed against their own product's specification.

## 2. Technical details

**The cell and the observable.** Fix a user query q, a source e at a grain (URL, host or registrable domain), and a capture path ι (engine, interface/API, locale, device, data provider, parser). Observe k draws on each of d occasions. Y_tj = 1 if e is rendered on draw j of occasion t. The target is the cell rate θ(q,e,ι,t) = P(Y=1). Grain and the handling of failed or source-less answers change the estimand.

**Latent membership vs. per-draw inclusion.** M_t says whether e is among the sources the engine will render at all on occasion t. A member is rendered on each draw with probability π, independently given membership. That assumption fails under caching. This is the ecological **occupancy model**: occupancy vs. imperfect detection, with repeat visits needed inside a closed period.

**Estimands.** Same-occasion noise floor N_L. Across-occasion retention R_L(Δ; u), which is asymmetric and depends on the union convention u, since a union of k draws catches a member with probability 1−(1−π)^k. A stable core reported as a whole threshold family. A model-free recurrence response.

**Funnel nesting axiom.** P(C) = P(C|G)·P(G) holds only if every cited source was admitted. For a proxy G̃ that breaks nesting, the stage product understates P(C) by P(C=1, G̃=0) (Proposition 1).

**Identification results.**
- **Prop. 2:** with k=1, the data depend on π and a fast-churn rate c only through πc, for any number of occasions. Draw noise and fast latent churn are observationally equivalent. With k≥2, P(Y_t2=1|Y_t1=1)=π identifies π.
- **Prop. 3:** dividing retention by the noise floor before a free-intercept log-linear decay fit leaves the slope and every half-life unchanged. It is not "conservative".
- **Prop. 4:** with shared occasion effects, Var(f̂) has a term that does not shrink with the number of queries n. Query-only bootstrap coverage → 0 as n → ∞. Fix: resample occasions too (two-way bootstrap, multiway clustering), and use spans with several non-shared-anchor pairs per lag.
- **Extrapolation:** if retention plateaus, a no-asymptote log-linear projection is biased downward; the asymptote model is weakly identified on short spans.

**Marginalization ladder (R1–R5).** Draws → occasions → queries → capture paths → the engine's **query fan-out**. Since θ = E_{sub-queries}[h], a change in how the engine expands queries shows up as drift, and no outside design can separate it without observing the sub-queries.

**Collider argument.** The rendered list G̃ is a common effect of admission G and answer-level factors U, which also affect outcome Y. In a linear-Gaussian model, the coefficient on G is β − γ/(1+σ²) (Prop. 5). This bias does not shrink with n. It is *largest* with a perfect parser (σ²=0), and it can flip the sign.

**What surfaces expose (July 2026 captures).** Perplexity Sonar (77 responses, 1,150 candidates) and Gemini with grounding (179 responses, 741 candidates): every candidate is credited, so the two fields coincide. AI Overviews via DataForSEO (1,710 responses) expose one list. ChatGPT via a DataForSEO scraper (180 responses) has 1,481 search results, but only 5 of 604 credited URLs appear in them. The fields are not nested. A planned two-engine collider study relied on Perplexity `search_results` being a retrieval field; the authors withdrew it after finding the field identical to the citation list.

**Simulation (synthetic only).** Two settings with equal πc give single-draw retention of 0.561 vs. 0.562 at lag 1, but same-occasion agreement of 0.600 vs. 0.750. A log-linear projection to 28 days has median ratio to the truth of 0.48 (6-day span) to 0.77 (21-day span). Query-only 95% intervals cover in 76% of panels at 25 queries and 16% at 1,600 queries (lag 1).

## 3. Impact — potential & realized

**Empirical exhibits (own captures, July 2026; several flagged as internal review not complete):**
- **ChatGPT panel** (100 queries, 12 occasions, 3 draws): Jaccard of cited-domain sets is 0.304 within an occasion, 0.297 across occasions on the same day and 0.279 across days. 66% of variance is within-occasion redraws; under 4% is day plus occasion effects.
- **AI Overviews rotation:** a raw per-wave exit rate of 0.457 deconvolves (HMM) to a latent 0.0445 (95% CI 0.033–0.059), depending on an emission model whose review is incomplete.
- **Definitions move headlines:** the "admission share" of deviance is 0.773 vs. 0.613 under two universe definitions. The share of cells labelled admitted is 0.717 under an any-of-11–13-waves rule, 0.329 under at-least-two, against a 0.193 single-wave mean, a factor of more than three.
- **Preregistered AI Overviews panel** (100 queries, 6 days over 8, 3 draws/day, 1,800 requests): noise floor 0.664 (URL) / 0.688 (domain). Retention at the longest lag was 0.478 / 0.544. The rule returned "stale on arrival" and the product spec was changed. Re-analysis found that first-day anchoring drove the lag effect: the URL slope fell 66% and the domain slope 97% once it was controlled. The asymptote was unidentified, and the "conservative normalization" claim was false. The reported half-lives (30.2 / 51.2 days) are explicitly "not findings".
- **What was identified:** recurrence on the last day is 0.181 / 0.553 / 0.843 for domains seen on 1 / 2 / 3 of the first three days. "At both grains, the fringe churns and the recurring core persists," contrary to the folk claim that URLs churn but domains persist.
- **Render-dependence pilot:** 18 query cells; difference 0.28 [0.11, 0.50] vs. a hash negative control of −0.04. The authors say it "cannot produce a verdict".
- **Action effects:** Prop. 6 shows that records without the action taken cannot identify effects. In simulation, an estimator blind to which cells were acted on had power 0.000 against injected effects of 5–20 pp.

**Potential:** an 11-item reporting checklist (grain, metric, union convention and k, occasion layout, collapse rule, inference, missing outcomes, query population, capture path, conditioning, extrapolation). Three routes to admission remain: controlled apparatus, publisher server logs, and contract tests on APIs.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — A rare measurement-first paper for a hype-heavy area; the k≥2 and occasion-clustering results will travel

The maths is elementary, and the authors say so. The value is in naming estimands that GEO dashboards blur: draw vs. occasion vs. query vs. path vs. fan-out. They then show which common designs cannot identify them. Prop. 2 (single-draw panels confound noise with churn) and Prop. 4 (adding queries makes query-only intervals *more* wrong) apply directly to any monitoring of stochastic LLM outputs, including eval suites and brand trackers. Both are standard ideas imported cleanly: occupancy models from ecology and crossed random effects. The collider framing of "citation given retrieval" is the most original point and is a useful caution for funnel-style analyses.

The self-critique is unusually candid: a failed preregistration, a withdrawn design, a registry row added after the fact. Most empirical numbers are explicitly descriptive, and several rest on internal review that is not complete, or on a vendor's own captures that are not released. Read the exhibits as illustrations, not benchmarks. The paper deliberately refuses to say whether AEO works (Prop. 6). That is principled but leaves practitioners wanting a randomized design, which the authors place outside scope.

Who should copy it: anyone reporting AI-visibility or LLM-output stability. At minimum, run ≥2 same-occasion draws, cluster by occasion, and state the grain and union convention.

### Similar / related work

- [**Ask Again: Answer-List Instability in Generative Engines**](2026-11-24-arxiv-ask-again-answer-list-instability-generative-engines.md) (in this bank). A repeated-sampling study (200 prompts × 50 runs on ChatGPT, Gemini, Perplexity) showing answer lists change between reruns. This paper supplies the measurement model for why such designs need k≥2.
- [**Don't measure once: Measuring visibility in AI search (GEO)**](https://arxiv.org/abs/2604.07585). Schulte et al. measured day-to-day overlap of cited sources across four engines against same-day re-runs and concluded that one-off observations are unreliable. The paper cites it as an independent k≥2 design.
- [**GEO: Generative engine optimization**](https://arxiv.org/abs/2311.09735). Aggarwal et al. measured how rewriting a source changes its share of an answer when the source is placed in a fixed context of retrieved documents. This paper describes that as a controlled apparatus that fixes admission by construction.
- [**Optimizing visibility in generative engines: A critical survey of generative engine optimization (2023–2026)**](https://arxiv.org/abs/2607.14035). Martinez's survey writes citation probability as activation × retrieval × citation-given-retrieval. This paper adds the nesting axiom and the collider critique of that product.

### Jargon buster

- **AEO / GEO** — answer / generative engine optimization: trying to get a site cited in AI-generated answers.
- **Draw vs. occasion** — a draw is one request; an occasion is a time slot when several draws are taken. Same-occasion draws measure pure sampling noise.
- **Noise floor** — expected share of sources from one draw that reappear in a second draw of the same occasion.
- **Occupancy model** — ecology model separating whether a species is present at a site from whether a survey detects it; repeat visits identify both.
- **Collider** — a variable caused by two others. Conditioning on it creates a spurious association between its causes.
- **Query fan-out** — the engine silently expands one user query into several sub-queries, which outsiders cannot observe.
- **Estimand** — the exact quantity a study intends to estimate, defined before choosing an estimator.
- **Two-way / multiway clustering** — computing uncertainty that allows correlation along two axes at once (here queries and occasions).
