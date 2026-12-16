---
id: arxiv-query-trees-brand-audits-generative-answers
title: "Query Trees: A Measurement Theory for Auditing Brands in Generative Answers"
source: "arXiv (cs.IR) — Junwei Yu (The University of Tokyo), Ruochen Xu, Zhichen Han & Mufeng Yang (UniConvo Inc.)"
url: "https://arxiv.org/abs/2612.22548"
published: "2026-12"
added: "2026-12-16"
category: llm-genai
tags: [generative-engine-optimization, brand-visibility, llm-evaluation, prompt-sensitivity, measurement-theory, maximum-mean-discrepancy, complete-linkage-clustering, stratified-sampling, two-stage-sampling, intent-taxonomy, preregistration]
novelty: 4
sourced_via: "full-text fetch"
---

# Query Trees: A Measurement Theory for Auditing Brands in Generative Answers

**Source:** [arXiv (cs.IR) — Yu, Xu, Han & Yang](https://arxiv.org/abs/2612.22548) · Published 2026-12 · Added 2026-12-16
**Category:** LLMs & Generative AI · **Tags:** `generative-engine-optimization`, `brand-visibility`, `llm-evaluation`, `prompt-sensitivity`, `measurement-theory`, `maximum-mean-discrepancy`, `complete-linkage-clustering`, `stratified-sampling`, `two-stage-sampling`, `intent-taxonomy`, `preregistration`

## TL;DR

Brand audits of generative engines ask prompts and count the brand names in the answers. The authors argue that such audits have no rules for which questions to ask, which phrasings count as "the same question", or at what level of aggregation a number can be trusted. They propose the **query tree**:
- **Top two levels are semantic and fixed:** the user's task, then the type of entity the answer names.
- **Facet levels below them are data-driven:** a facet becomes a level only where it changes the answers.
- **Leaves are query groups:** phrasings whose answers differ by no more than a rerun-calibrated tolerance on every monitored engine.

They pair the tree with a measurement theory. In a pre-registered study, they collected 11,376 answers from three engines to 378 Japanese phrasings (used cars and hotels):
- Wording similarity does not predict answer distance (rank correlation −0.02 and −0.12).
- Answer-defined groups stay homogeneous on unseen draws, measured per engine, at about the rate of a phrasing compared with itself.
- Region is a tree level under stores and hotels but a tag under booking platforms.
- Only the root and most first-level nodes reach 10-point precision. No query group does.

## 1. Business context

- **The practice being audited.** Firms now monitor which brands generative engines name, much as they once monitored search rankings, and "a growing industry sells 'AI visibility' dashboards." The authors call the engine a *brand archive*: a store of need→name associations that can only be read by asking questions. So every reading depends on which questions were asked.
- **Three reasons current practice is fragile:**
  1. **Prompts are noisy probes.** Answers vary between reruns of the same prompt and, more strongly, between paraphrases. A prompt is "a noisy and possibly biased probe".
  2. **No definition of "the same question".** To act on results, prompts must be grouped into units that one piece of content can address. Nothing defines when two prompts belong together.
  3. **Fine-grained cells are mostly noise.** Reports are wanted from "our visibility in used cars" down to "budget family cars in Osaka", but a fine cell holds a few prompts.
- **The bet: a division of labour.**
  - The *unit of optimisation* (where content work is assigned) is defined by the engine's answers.
  - The *unit of reporting* (where a KPI is shown) is defined by sample size.
  - The query tree is the laminar structure that reconciles the two.
- **For a working analyst** this is survey-sampling discipline applied to LLM monitoring:
  - stratify by an explicit intent hierarchy;
  - calibrate "same" against rerun noise;
  - spend budget on more phrasings rather than more reruns;
  - publish a KPI only at nodes whose confidence interval is narrow enough.
- **Scope.** The authors state that the theory "says nothing about how to change what engines answer, and the tree is not evidence that any optimisation works." The work is sponsored by UniConvo Inc. (vereach.ai), where three of the authors work.

## 2. Technical details

### Measurement model

- **Observations.** Asking engine *e* phrasing *q* returns a random answer. An observation map φ turns it into a 0/1 vector over *d* named entities (brands, sites, stores, models, hotels).
- **Answer profile.** μ_{e,q} = E[X]. Each coordinate is the probability that the answer names that entity, i.e. its visibility. Every brand KPI is a function of the profile: visibility, the expected number of competitors named, or any Lipschitz combination.
- **Rerun dispersion.** τ²_{e,q} = Σ_u μ_u(1−μ_u): the expected squared spread of one phrasing's answers around its own profile.
- **Answer distance.** D_e(q,q′) = ‖μ_{e,q} − μ_{e,q′}‖₂. This is the maximum mean discrepancy under a linear kernel, so it deliberately ignores co-mention structure; a characteristic kernel can be swapped in if joint-mention KPIs matter. The engine-uniform distance D is the maximum over monitored engines.
- **Lemma 1 (rerun calibration), an exact identity:** E|X△Y| = τ²_q + τ²_{q′} + D². It follows that
  κ = (expected entities differing between two phrasings) / (expected entities differing between reruns) = 1 + D²/τ̄².
  So D² ≤ η·τ̄² means two phrasings' answers disagree by at most a factor 1+η more than reruns of one phrasing do. Rerun noise becomes the unit for "almost the same answers".
- **Estimation.** An unbiased U-statistic estimator D̂² is given (Proposition 1). It can be negative and "should not be truncated before averaging, or the bias returns."

### Query trees (Section 4)

- **Definition.** A rooted tree with a phrasing population at each node:
  - the root holds every phrasing;
  - each child's population is a subset of its parent's;
  - siblings are disjoint;
  - each node's *residual* holds the phrasings that stop there. Leaves are not mandatory: "recommend a used car" can stop at an internal node.
- **Laminar family (Prop. 2).** Query trees are exactly laminar families, so any two node populations are disjoint or nested.
- **Unique placement (Lemma 2, Prop. 3).** If every edge is a subsumption (is-a, part-of or instance, as in thesaurus standards ISO 25964 / ANSI Z39.19) and sibling predicates are exclusive, then the deepest node decided by any consistent information about a phrasing is unique. "A first-time buyer's question is a car-choice question" fails the subsumption test, because persona is orthogonal to task.
- **Facets are tags by default (Prop. 4).** Forcing an orthogonal facet (persona, branded vs. non-branded, funnel stage, region) into a level:
  - multiplies leaves by *m*;
  - divides every leaf's sample by *m*;
  - still yields no node for "all first-time buyers".
  A tag is reported as a union of residual cells instead.
- **Multi-intent phrasings.** A phrasing is placed by the **type of entity it asks for**. "Which site sells cheap used cars with a warranty" goes under *where to buy / platforms*, and "cheap" and "warranty" become tags. A phrasing that asks for two entity types ("recommend a model and where to buy it") stays in the residual of the deepest node it satisfies. **Placing a phrasing under two siblings is not allowed.**
  - **Prop. 11:** if compound phrasings with weight share α are double-placed, the roll-up is biased by α/(1+α)·(θ_C − θ_v) at the nearest common ancestor and above. Those are exactly the business-level nodes where KPIs are reported.
  - **Fractional placement** (½, ½) repairs the roll-up but not the groups, because the phrasing must still be homogeneous with each group (Prop. 9).

### Query groups (Section 5)

- **ε-homogeneity.** A set of phrasings is ε-homogeneous if its diameter under D is at most ε. Being within ε is not transitive, so groups are defined as partitions rather than equivalence classes.
- **What homogeneity buys:**
  - **Prop. 5 (interchangeability):** every L-Lipschitz KPI differs by at most Lε across the group and from the group centroid. Every entity's visibility differs by at most ε.
  - **Prop. 6 (action consistency):** if the best optimisation action at the centroid wins by a margin above 2·L_U·ε, it is the unique optimal action for every phrasing in the group. This is "one leaf, one action".
  - **Prop. 7:** the KPI's variance across the group is at most (Lε)²/4.
- **Query-group partition (Def. 7).** Every cell is ε-homogeneous, and no two cells can be merged without exceeding ε. **Complete-linkage** agglomerative clustering, merging while the linkage is ≤ ε, returns such a partition (Prop. 8). Finding the *fewest* groups is clique partition on the threshold graph and is NP-hard, so complete linkage gives a maximal, not a minimum, solution.
- **Query group (Def. 8).** A cell of a query-group partition of one host node's *residual*. It is ε-homogeneous on every monitored engine and not mergeable with sibling groups.
  - Groups never cross business nodes. "Best site to buy" and "best site to sell" stay apart even if the engine answers them alike.
  - The tolerance is set in rerun units: **ε² = η·τ²_ref**, where τ²_ref is the domain's median rerun dispersion.
- **Three-phrasing panels (Prop. 10).** Each group is observed through a panel of k_G ≥ 3 phrasings, each asked r times per engine. With two phrasings, a failed homogeneity check cannot say which phrasing is off-intent. With three or more, the outlier is identifiable.

### Estimation on the tree (Section 6)

- **Roll-up coherence (Thm 6.1).** A node's KPI is exactly the demand-weighted sum of its children's and its residual's. With weights held fixed, a change at the top is attributed to branches "without residual". Ratio KPIs such as share of voice roll up the same way with adjusted weights.
- **Repetition ceiling (Thm 6.2).** Var(ȳ_G) = (1 − k/N)·S²_B/k + σ²_W/(k·r).
  - The between-phrasing term is a floor that no number of reruns removes.
  - The cost-optimal number of reruns is r\* = √((c₁/c₂)·σ²_W/S²_B).
  - The effective sample size of k·r answers is at most k/ρ, where ρ is the intraclass correlation.
- **Precision gradient (Thm 6.3).** Demand-weighted variance is non-increasing on any sequence of cuts from groups to root, but a parent can be less precise than its most precise child. Under proportional allocation, variance ∝ 1/W along every leaf-to-root path.
- **Value of a split (Thm 6.4, Cor. 1).** The variance gain from stratifying a node by a facet equals the facet dispersion Δ_v = Σ a_c‖μ_c − μ_v‖², divided by *n*. A split with Δ_v = 0 buys nothing yet costs a new three-phrasing panel per group, so splits should be decided node by node.
  - **Facet promotion rule:** promote a facet only if (a) a phrasing-clustered permutation test of Δ_v rejects **and** (b) the effect is material: some child centroid lies more than ε from the node's.
  - Significance alone is not enough, because "with enough answers any Δ_v > 0 is detected".

### Algorithm 1 (one domain, one cycle)

**Semantic steps (no engine data):**
1. Collect phrasings with demand weights from site search, support logs, Q&A sites and generated paraphrases.
2. Place each phrasing under L1 task → L2 answer-entity type.
   - **L1:** choose a product, choose where to buy, judge a price, sell.
   - **L2:** product models, platforms, stores, knowledge sources, services.
   - Check every edge for subsumption and every sibling set for exclusivity; conditions and failing attributes become tags.
3. Attach each phrasing to its deepest decided node.

**Statistical steps (re-run every measurement cycle):**

4. **Pilot:** ask every phrasing r ≥ 4 times per engine and estimate τ̂² and D̂².
5. **Set the tolerance:** ε² = η·median(τ̂²).
6. **Promote facets:** for each node, apply the permutation-test-plus-materiality rule above.
7. **Form query groups:** complete linkage at ε within each residual; panels of k ≥ 3; r set by r\*; Neyman allocation over groups.
8. **Report:** publish a node's KPI only if its CI half-width is below the reporting threshold. Groups' composition and dominant entities are reported as diagnostics.

### Experimental setup

- **Pre-registration.** The design, hypotheses and statistics were written down before the main collection. Three analysis choices were changed or added afterwards and are flagged: the materiality condition in H4, the noise-floor reference and per-engine rates in H2, and the variance estimator in H5. All pre-registered quantities are still reported.
- **Phrasings.** Two designed trees:
  - **Japanese used cars:** 36 intents.
  - **Japanese hotels:** 27 intents.
  - Candidate facets (budget, use, region, persona) are built into some intents.
  - Each intent was rendered in six styles: keyword string, short question, polite question, question with personal context, casual, request. That gives 378 phrasings, generated by an LLM under a "no added condition" constraint and hand-reviewed (21 rewritten).
  - Designed rather than logged phrasings were used so that each phrasing's facets are known and the set can be released.
- **Engines.** Three, from different families, queried through one API gateway **without web search** at default sampling: `openai/gpt-6-luna`, `deepseek/deepseek-v4.1-flash` and `google/gemini-3.1-flash-lite`.
  - The prompt is the phrasing alone, with no system prompt and a 1,200-token limit.
  - Reasoning was set to minimum for gpt and disabled for ds.
- **Draws.** r = 8 per phrasing per engine, raised to 40 for a "ceiling panel" of 6 intents × 4 phrasings. Total: **11,376 answers**.
- **Entity extraction.**
  - An LLM at temperature 0 lists proper names; strings are normalised.
  - Alias merges were proposed by a stronger LLM and kept only if verified by hand: 48 alias groups for cars, 84 for hotels.
  - Entities named in fewer than five answers of a domain were dropped, leaving 517 car entities and 546 hotel entities (7.4 and 8.1 named per answer).
  - Audit: at least 99.9% of extracted names occur literally in their answer. A recall proxy gives 78% (cars) and 91% (hotels).
- **Tolerance.** τ²_ref = 3.08 (cars) and 2.77 (hotels), so two reruns differ in about 2·τ²_ref entities. η = 0.25 throughout, with η ∈ {0.1, 0.5, 1} as sensitivity analyses in the released tables.

## 3. Impact — potential & realized

### H1: wording does not predict answers

- **No correlation.** The rank correlation between wording similarity (character n-gram TF-IDF cosine) and unbiased answer distance is **−0.02 (cars) and −0.12 (hotels)**, engine-averaged. Per engine it ranges from −0.05 to 0.02 (cars) and from −0.18 to −0.03 (hotels).
- **Distances are measured reliably.** Split-half correlation (draws 1–4 vs. 5–8) is 0.95 and 0.97.
- **Designer intents carry most of the signal but are not groups.**
  - Median distance within an intent is 0.09·τ²_ref, against 1.97 between intents for cars (hotels 0.09 vs. 2.72).
  - 26% (cars) and 15% (hotels) of same-intent pairs exceed the tolerance.
  - 3% and 1% of different-intent pairs fall within it.
- **No style is systematically off-intent.**

### H2: answer-defined groups are homogeneous out of sample

Groups were formed on draws 1–4 and evaluated on draws 5–8.

| Grouping (η = 0.25) | Mean within-group D̂² (cars / hotels) | Violations per engine (cars / hotels) | Violations on any engine (cars / hotels) |
|---|---|---|---|
| Answer groups within tree nodes (Def. 8) | 0.26 / 0.22 | 16% / 13% | 39% / 45% |
| Answer groups, whole domain | 0.29 / 0.23 | 16% / 14% | 41% / 46% |
| Designer intents | 0.46 / 0.35 | 27% / 20% | 53% / 53% |
| Wording clusters (same number of groups) | 2.77 / 2.73 | 58% / 59% | 76% / 76% |
| Random (same sizes) | 6.22 / 7.38 | 96% / 96% | 98% / 98% |
| **Noise floor (phrasing vs. itself)** | – | **16% / 12%** | **41% / 32%** |

- **Per engine, the groups sit at the noise floor.** The floor was added after the results were seen, because the pre-registered any-engine rate cannot be read without it.
- **On the stricter any-engine criterion,** the groups are at the floor for cars but above it for hotels (45% vs. 32%), though still below the designer intents (53%).
- **Hosting groups in the tree costs no homogeneity:** the whole-domain clustering is almost identical.
- **Qualifier 1: the tolerance must set the group count.** Forcing complete linkage to produce as many groups as there are intents does **not** beat the intents (any-engine 58% vs. 53% for cars; 62% vs. 53% for hotels).
- **Qualifier 2: groups formed on one engine transfer poorly.** They violate the tolerance 16% of the time on their own engine and 40% on the other two (cars; hotels 20% vs. 41%). This is why Definition 8 requires homogeneity on every engine.
- **Implementation note.** Clustering uses the engine-averaged D̂², because the maximum of three noisy unbiased estimates is biased upward. Per-engine homogeneity is then checked out of sample.

### H3: the repetition ceiling

- **Between-phrasing variance is usually present but small.**
  - Ceiling panel (90 entity series): significant in 52% of series, median ICC ρ = 0.02 (IQR 0.00–0.07).
  - Main panel (945 intent series): significant in 45%, median ρ = 0.02.
- **Where phrasing matters** (median ρ = 0.10 among significant series), one phrasing cannot be estimated better than **±15.6 points** however often it is asked. Three phrasings bring the floor to ±9.0; five, to ±7.0.
- **Cost-optimal reruns per phrasing, r\*:**

| Cost of a new phrasing (in answers) | r\* (significant series) | r\* (median, all series with positive S²_B) |
|---|---|---|
| 1 | 3.3 | 4.8 |
| 5 | 7.5 | 10.8 |
| 20 | 14.9 | 21.6 |

- **Takeaway:** "Past roughly ten repetitions, a monitoring budget is better spent on new phrasings than on reruns."

### H4: splits are local

There were twelve pre-registered facet tests (phrasing-level permutation tests, Holm-corrected).

- **Why the rule changed.** The pre-registered "split if significant" rule would have split all 12. In a debugging run, before the final data, it split Tokyo vs. Osaka under car models even though the children differed by a small fraction of the tolerance. The authors therefore added the materiality condition.
- **Outcome under the revised rule:** 9 of 12 tests split; 3 became tags.
- **Region is a tag under platforms and booking sites,** which are national services: significant on some engines, but child centroids at most 0.57·ε² from the node.
- **Region is a level under stores and individual hotels,** where supply is local.
- **Two expectations were wrong:**
  - **Region splits hotel chains** (1.89·ε²): regional chains enter the answers.
  - **Region splits car models when Hokkaido is included** (6.55·ε²):
    - 4WD SUVs (Forester, RAV4) appear in over 90% of Hokkaido answers and at most 10% of Tokyo or Osaka answers.
    - Compact minivans (Freed, Sienta) drop from 90–98% to about 40%.
  - Tokyo vs. Osaka alone is barely material (1.31·ε²), and partly an answer-type leak. Several Osaka phrasings omit "model", and their answers draw dealer names.
- **Falsification check.** The pre-registered falsification condition, that region splits "everywhere or nowhere", was not met.

### Exploratory: constraint-bearing phrasings

This check was not pre-registered and used no new answers.

- **Design.** Four intents mention a price or warranty condition but ask for sites or hotel chains.
- **Results.** All four are closer to their own answer-type node than to the price-and-conditions branch. Of 24 phrasings:
  - 22 are nearest their own node;
  - 23 stay within its L1 task;
  - 1 is nearest the price branch.
- **The conditions still matter.** They move answers by 1.59–5.55·ε², more than the group tolerance. That makes them facet-level candidates under the answer-type node, not reasons to place a phrasing in two branches.

### H5: the precision gradient

- **Final trees:**
  - **Cars:** 69 query groups in 21 host nodes, 3.1 phrasings per group on average; 51% of groups have the three phrasings a panel needs.
  - **Hotels:** 46 groups in 16 host nodes, 3.5 phrasings per group; 65% have three phrasings.
- **Variance estimation.** Groups were formed on draws 1–4 and variances estimated on draws 5–8 with the two-stage formula. The pre-registered cluster bootstrap was replaced because a bootstrap over one or two phrasings is degenerate.
- **Median 95% half-width,** for entities with visibility 0.2–0.8:

| Level | Cars | Hotels | Share reportable at ±10 pts (cars / hotels) |
|---|---|---|---|
| Query groups | ±35.5 | ±32.7 | 0% / 0% |
| L2 (answer-entity type) | ±8.4 | ±8.7 | 30% / 38% |
| L1 (task) | ±5.0 | ±5.2 | 92% / 89% |
| Root | ±2.5 | ±2.3 | 100% / 100% |

- **Interpretation.** Group half-widths use four draws per phrasing; with all eight they would shrink by at most √2, still far above 10 points. "Groups are therefore units of diagnosis and task assignment, not of reporting." Reporting belongs at L1 and, for larger branches, L2.
- **An implementation check, not evidence.** The demand-weighted variance was non-increasing toward the root for every engine and domain, but the authors note this follows from the formula used. The evidence is the per-node half-widths.

### Four practitioner rules (the authors')

1. Define the upper tree semantically and keep it fixed. Place multi-topic phrasings by the entity type they ask for.
2. Let answers define the leaves; wording similarity does not predict them.
3. Add a level below L2 only where a facet moves answers by more than the group tolerance.
4. Report KPIs where precision allows. Use groups for diagnosis and task assignment. Reruns do not buy precision past the between-phrasing floor.

### Limitations (as stated)

- **Theory:**
  - Results are about expected profiles under one fixed observation map. Ranks, sentiment or citations would need a different kernel and a recalibrated tolerance.
  - The precision results assume phrasings are a random sample of a cell's population, which a designed panel only approximates.
  - Demand weights are treated as known.
- **Experiments:**
  - One language, two domains, three engines **without web search**, a single collection period.
  - Engines with retrieval, other languages and drift over time may behave differently.
  - The trees are examples, not recommended trees for these markets.
  - Designed phrasings avoid compound requests by construction, so how often logged queries ask for two entity types is unmeasured.
  - LLM extraction misses some names (recall proxy 78% for cars), which adds noise and may shrink distances.
  - Four draws per half put the violation-rate noise floor at 12–41%.
  - Three analysis choices were changed post hoc.
  - Many groups are smaller than the three-phrasing panel.
- **Scope:** the tree is "not evidence that any optimisation works."

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — the first proper sampling frame for GEO audits, with a neat rerun-calibrated definition of "same question"

**What's genuinely new.** The bank already has papers on how unstable AI answers are and how noisy visibility scores are. This one supplies the missing *structure*:
- **A definition of "the same question" that is operational and interpretable.** D² ≤ η·τ̄² literally means "these two prompts disagree at most (1+η)× as much as rerunning one prompt".
- **Clear trust rules for aggregation:**
  - roll-ups have no residual;
  - double placement biases parents by α/(1+α);
  - a split is worth exactly the facet's dispersion;
  - groups are for action, nodes are for reporting.

Most of the pieces are classical: MMD, complete linkage, Cochran/Kish two-stage and stratified sampling, Neyman allocation, Ranganathan facets. The contribution is assembling them into a coherent, falsifiable recipe and testing it with an honest pre-registration that flags its own deviations.

**What a DS team should take from it.**
1. **Never report a KPI for a single prompt or a tiny prompt cluster.** In these data group-level half-widths were about ±33–36 points.
2. **Stop buying reruns past about ten.** Buy paraphrases instead.
3. **Check homogeneity per engine.** A grouping learned on one engine transferred poorly to the others.
4. **Require a materiality threshold, not just a p-value,** before promoting a segment to its own report line. This is a good habit well beyond GEO.

**Caveats worth weighing.**
- **No web search.** All engines ran without retrieval, which is not how most consumer AI search works. Retrieval could change the noise structure substantially.
- **Designed, not logged, phrasings.** The demand weights that drive the roll-up theorems were not exercised on real query logs.
- **Sponsor interest.** The work is sponsored by a company in this market, though the paper is explicit that it says nothing about whether optimisation works.
- **Loose phrasing in the abstract.** "Groups violate the tolerance about as often as a phrasing compared with itself" holds per engine. On the any-engine criterion the hotel groups exceed the floor (45% vs. 32%).

**Likely copiers.** AI-visibility vendors and in-house brand-analytics teams that need defensible segment-level reporting. The tree is also a reusable template for any multi-prompt LLM evaluation with a reporting hierarchy.

### Similar / related work

- [**What Does an AI Visibility Score Measure? Separating the Brand from the Noise in GEO**](2026-12-16-arxiv-ai-visibility-score-geo-brand-noise.md) (in this bank) — sibling paper from the same day. It uses generalizability theory on 2,016 Claude answers. It finds the same "more questions beat more repeats" rule and adds minimum-detectable-change bars by brand level, where this paper focuses on how to structure and group the questions.
- [**Ask Again: Answer-List Instability in Generative Engines**](2026-11-24-arxiv-ask-again-answer-list-instability-generative-engines.md) (in this bank) — repeated-sampling study (200 prompts × 50 runs on ChatGPT, Gemini and Perplexity) quantifying the rerun noise that this paper uses as its unit of tolerance.
- [**Measuring AI Search Visibility for AEO and GEO**](2026-11-30-arxiv-measuring-ai-search-visibility-citation-metrics.md) (in this bank) — a measurement-model and identification paper for citation metrics; complementary estimand-level rules.
- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — the same design-effect / intraclass-correlation logic behind the repetition ceiling, applied to clustered benchmarks.
- [**Adding error bars to evals: A statistical approach to language model evaluations**](https://arxiv.org/abs/2411.00640) — Miller (2024); clustered standard errors that the paper's inference builds on.
- [**Manipulating large language models to increase product visibility**](https://arxiv.org/abs/2404.07981) — Kumar & Lakkaraju (2024); content-side manipulation, the side of GEO this paper explicitly does not study.

### Jargon buster

- **Query group** — A set of prompt phrasings, all under one node of the tree, whose expected answers differ by no more than a set tolerance on every monitored engine. It is the unit to which one optimisation action is assigned.
- **Rerun-calibrated tolerance** — The threshold for "same answers" (ε² = η × the median rerun dispersion), expressed relative to how much one prompt's answers vary when simply asked again. With η = 0.25, grouped phrasings disagree at most about 1.25× as much as reruns.
- **Laminar family** — A collection of sets in which any two are either disjoint or nested. That property makes a tree, single placement and exact roll-ups possible.
- **Repetition ceiling** — The floor on a group estimate's variance set by which phrasings were chosen. Asking the same phrasings more times cannot push error below it; only more phrasings can.
- **Facet vs. level** — A facet (region, persona, budget) is an attribute that cuts across branches. It stays a reporting tag unless splitting on it changes answers both significantly and materially at that node.
