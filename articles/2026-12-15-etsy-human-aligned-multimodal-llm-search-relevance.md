---
id: etsy-human-aligned-multimodal-llm-search-relevance
title: "Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs"
source: "Etsy (arXiv cs.IR) — Blincoe, Cavrois, Zhang, Adams, Liu & Su"
url: "https://arxiv.org/abs/2612.22527"
published: "2026-12"
added: "2026-12-15"
category: search-ranking
tags: [etsy, search-relevance, llm-as-judge, self-consistency, multimodal, knowledge-distillation, three-tower, retrieval-filtering, ab-testing, sigir-ap-2026]
novelty: 4
sourced_via: "full-text fetch"
---

# Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs

**Source:** [Etsy (arXiv cs.IR)](https://arxiv.org/abs/2612.22527) · Published 2026-12 · Added 2026-12-15
**Category:** Search & Ranking · **Tags:** `etsy`, `search-relevance`, `llm-as-judge`, `self-consistency`, `multimodal`, `knowledge-distillation`, `three-tower`, `retrieval-filtering`, `ab-testing`, `sigir-ap-2026`

## TL;DR

Etsy aligns an o3-based LLM annotator to expert relevance judgments (20 few-shot examples, a four-step aspect-matching chain of thought, majority-of-3 self-consistency, plus image and extended listing text). Its labels train a Qwen3-VL-4B multimodal "teacher", which is distilled into a three-tower DistilBERT "student" that serves at under 25 ms p90 model latency. Deployed as a filter between retrieval and ranking, the student cut teacher-flagged irrelevant listings by 7.2% (US organic), 11% (international organic) and 17% (Ads page 1, relative), with a +0.67% Ads conversion rate lift. Used as a ranking feature it gave +0.45% GMS and +0.47% Ads CVR in a separate A/B test. Accepted to SIGIR-AP 2026.

## 1. Business context

- Etsy's inventory is long-tail and subjective: style, fandom, material and aesthetics. Relevance inferred from clicks and purchases is "sparse, delayed, and systematically biased toward popular, inexpensive, or highly exposed items", so engagement-trained models risk "conflating popularity with semantic relevance", especially for niche queries.
- Expert human labels are direct but expensive and subjective. The bet is that an LLM calibrated to Etsy's internal relevance definitions can label at scale. A cheaper model can then carry that knowledge into the live search path under strict latency limits.
- Relevance is framed as three classes: Relevant, Partially relevant and Irrelevant. The authors chose this to keep expert agreement high while still supporting filtering decisions.

## 2. Technical details

**Gold set (evaluation).** 1,792 expert-labelled query–listing pairs in three batches:
- **Batch 1:** 1,095 random pairs from logs, stratified by a vendor pre-label; three experts each; Krippendorff's α 0.63.
- **Batch 2:** 403 "hard" pairs that an in-house model called partial but that were purchased; α 0.66.
- **Batch 3:** 294 pairs from queries where page 1 had ≤60% fully relevant results and partial or irrelevant listings ranked above relevant ones; α 0.72.

The gold set never trains the teacher or student. It *was* used to iterate the annotator prompt, which the authors flag as a limitation.

**LLM annotator.** OpenAI o3 via Etsy's LiteLLM gateway, orchestrated in LangGraph.
- **Few-shot examples:** 20 curated examples, disjoint from the gold set.
- **Chain of thought:** understand intent → enumerate requested aspects (brand, theme/fandom, colour, material, style, size, occasion, customisation, …) → characterise the listing on the same aspects → apply the match rule (all match = relevant, none = irrelevant, else partial). The rationale is emitted before the label.
- **Self-consistency:** majority vote over 3 samples.
- **Context:** primary image plus description, variations, tags and reviews.

**Offline teacher.** Qwen3-VL-4B fine-tuned with a causal-LM objective on hundreds of thousands of annotator-labelled pairs.
- **Training data:** relevant and partial examples sampled from impressions and engagement; irrelevant examples from the non-engaged tail of retrieved candidates. Engagement is used only for sampling, not as the label.
- **Image input:** about 100–150 visual tokens per image.
- **Rationales:** placed *after* the label in the training target, so inference decodes only the first (label) token. The rationale is auxiliary supervision, not inference-time reasoning.
- **Production uses:** daily category-level relevance metrics, labelling traffic in search experiments, and offline ranker evaluation before online tests.

**Online student.** Three DistilBERT towers (query; listing metadata; image info, meaning LLM-generated image descriptions plus internal image embeddings), each with hidden size 768.
- **Fusion:** internal listing and image embeddings are projected and added to the [CLS] token. The listing sequence cross-attends over the image sequence and is mean-pooled into one listing vector, which is combined with the query embedding by a Hadamard product and passed to a 2-layer MLP over the three classes.
- **Serving:** the listing and image side is precomputed for the whole catalog and cached in a feature store, so only the query tower, the product and the head run online.
- **Distillation, stage 1:** cross-entropy on annotator labels.
- **Distillation, stage 2:** KL divergence to the teacher's soft distributions on millions of pairs, with a lower learning rate and class weights for the 4% / 30% / 66% (irrelevant / partial / relevant) imbalance. KL "significantly outperforms" training on hard teacher labels.
- **Production performance:** about 20 ms median inference and under 250 ms p90 end to end; about 60K requests/s (about 1.5M pairs/s) on about 100 NVIDIA T4s using TensorRT and mixed precision.

## 3. Impact — potential & realized

**Offline (gold set, macro-F1).**

| Model | Macro-F1 |
|---|---|
| Annotator (o3) | 0.730 |
| Teacher (Qwen3-VL-4B) | 0.714 |
| Student (three-tower) | 0.691 |

Ablations:
- **Annotator:** self-consistency raised macro-F1 from 0.709 to 0.730. Without extended text it scored 0.722; without the image, 0.716. The gains concentrate in the Irrelevant and Partial classes.
- **Teacher:** adding the image raised macro-F1 from 0.690 to 0.714. Rationales gave 0.696 → 0.712 (placed before the label) and 0.714 (after the label); the difference between placements is "not statistically significant".
- **Student:** the image tower added +0.9%. Cross-attention + Hadamard beat pairwise fusion by 3.4% and plain Hadamard by 0.3%. On the teacher-labelled "silver" set the student scored 0.792 with or without images, which the authors read as distillation fidelity rather than human-judged relevance.

**Online (browser-level 50/50 A/B tests on 100% of eligible traffic).**
- **Retrieval filter:** 9 days each for US and international organic search; 8 days for Ads. Teacher-flagged irrelevant candidates in the top 3 pages fell 7.2% relative (US) and 11% (international), both p<0.001. On Ads page 1 they fell 17% (p=0.008). Ads CVR rose +0.67% (p=0.01).
- **Ads ranker feature:** in a separate 11-day test, GMS rose +0.45% (p=0.024) and Ads CVR +0.47% (p=0.018). Other guardrails were neutral or positive.

**Caveats the authors state themselves.**
- **Circular relevance metric:** the online relevance metric comes from the same teacher that supervises the student, so it "measures agreement with the teacher rather than human-perceived relevance". No blind human judging of the A/B arms was done.
- **Gold set reuse:** the gold set guided prompt development.
- **Shared biases:** self-consistency "does not eliminate systematic model biases shared across samples".
- **Seller side unmeasured:** seller-side effects such as impression equity were not measured.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — the most complete public LLM-judge → teacher → student relevance stack, with unusually honest measurement caveats

**What's new.** The pattern itself (LLM labels, distil to a fast model) is now familiar from Pinterest, eBay and Kuaishou. What makes this paper worth studying is the end-to-end detail:
- a gold set built with three different sampling designs and reported agreement for each;
- clean ablations on images and rationale placement;
- an asymmetric architecture that pushes all multimodal fusion offline into a feature store;
- full-funnel A/B tests that report both a relevance metric and business metrics.

**Why it matters to a data scientist.**
- **Measurement circularity.** The relevance metric that improved is defined by the teacher, the same model family that trained the filter. A filter trained to remove what the teacher calls irrelevant will, almost by construction, reduce teacher-flagged irrelevance. The teacher-independent evidence is the CVR/GMS lift, and that is modest (about 0.5–0.7%).
- **Gold-set reuse.** Using the gold set for prompt iteration means the 0.730 annotator F1 is optimistic.
- **Takeaway.** Treat LLM-judge relevance as a monitored proxy metric. Validate it periodically with blind human audits of A/B arms, which the authors list as future work.

**Likely copiers.** Marketplaces with subjective, visual inventory: fashion, home and art.

### Similar / related work

- [**LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest**](2026-10-08-pinterest-llm-relevance-assessment-search-evaluation.md) (in this bank) — Pinterest's LLM-labelled relevance for search *evaluation*, the closest industrial sibling.
- [**From a Large-Scale Teacher to Efficient Multimodal Students for Search Relevance Prediction**](2026-10-15-arxiv-multimodal-students-llm-judge-search-relevance.md) (in this bank) — the same judge → multimodal-student pattern in e-commerce search.
- [**REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance**](2026-12-03-arxiv-real-agentic-relevance-labeling-kuaishou.md) (in this bank) — a more agentic take on the labelling step.
- [**Large Language Model Relevance Assessors Agree With One Another More Than With Human Assessors**](https://doi.org/10.1145/3726302.3730218) — Fröbe et al. (SIGIR 2025), the circularity concern the authors cite.

### Jargon buster

- **Self-consistency** — Sample the LLM several times and take a majority vote over its answers, which stabilises borderline calls.
- **Teacher / student distillation** — Train a small, fast model to mimic a large model's predicted probabilities (here with a KL-divergence loss), not just its hard labels.
- **Three-tower model** — Separate encoders for query, listing text and listing image. The listing side can be precomputed, so only the query is encoded at request time.
- **Krippendorff's α** — An inter-annotator agreement score: 1 is perfect agreement and 0 is chance-level.
- **Retrieval-stage filtering** — Dropping candidates predicted irrelevant after retrieval and before the expensive ranker sees them.
