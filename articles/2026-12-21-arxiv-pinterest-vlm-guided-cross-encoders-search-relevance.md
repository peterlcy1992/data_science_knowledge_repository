---
id: arxiv-pinterest-vlm-guided-cross-encoders-search-relevance
title: "VLM-Guided Cross-Encoders for Scalable Search Relevance"
source: "arXiv (cs.IR) — Jenkins et al. (Pinterest)"
url: "https://arxiv.org/abs/2612.27420"
published: "2026-12"
added: "2026-12-21"
category: search-ranking
tags: [search-relevance, vision-language-models, knowledge-distillation, cross-encoder, llm-as-judge, relevance-evaluation, sdcg, online-experiments, fp8-quantization, pinterest]
novelty: 3
sourced_via: "full-text fetch"
---

# VLM-Guided Cross-Encoders for Scalable Search Relevance

**Source:** [arXiv (cs.IR) — Jenkins et al. (Pinterest)](https://arxiv.org/abs/2612.27420) · Published 2026-12 · Added 2026-12-21
**Category:** Search & Ranking · **Tags:** `search-relevance`, `vision-language-models`, `knowledge-distillation`, `cross-encoder`, `llm-as-judge`, `relevance-evaluation`, `sdcg`, `online-experiments`, `fp8-quantization`, `pinterest`

## TL;DR

Pinterest replaced its text-only relevance teacher, which saw Pin images only through BLIP captions, with a LoRA-fine-tuned Qwen3-VL-4B that reads the image directly. It distills the VLM's 5-grade soft labels into a production student that adds a 6-layer, 50-token multilingual MiniLM cross-encoder to the existing DCNv2 feature stack. Against human labels, the teacher beats the old XLM-RoBERTa-large teacher by +6.3% accuracy, −16.6% RMSE and +5.6% QWK. In online A/B tests, the full framework lifted judged b5-sDCG@8 by +3.08% on US general queries and +6.43% on US complex queries. A two-month test with about 12.5M users per arm showed +5.4% search repins and +2.3% search impressions. Serving cost: about +5 ms p90 and about 15% more fleet capacity. The paper is accepted at KDD '27.

## 1. Business context

- **Where relevance sits.** Pinterest search runs retrieval (2,000–3,000 candidate Pins), then ranking, then blending. Semantic relevance scores are computed in ranking alongside personalized engagement scores, then combined in blending "to keep final results faithful to the user's query intent without over-personalizing to historical engagement." The paper changes only the relevance model; downstream reranking is unchanged.
- **Prior production approach.** An LLM teacher scored query-Pin relevance from text metadata and was distilled into a lightweight bi-encoder student (Wang et al., 2024). The authors name two limits. The teacher is "often text-only and lacks direct image understanding", so it approximates visual content through metadata or synthetic captions. The bi-encoder encodes query and Pin separately, "limiting fine-grained query-image interaction modeling."
- **Why it matters now.** These limits are "particularly harmful for complex queries involving multiple visual attributes, compositional intent, or negation." The authors argue that "as search queries become longer, more specific, and more conversational in the AI era", a more visual, interaction-aware model is needed.
- **Scale constraint.** The student must serve "on the order of ten thousand queries per second at peak" inside an existing TorchScript / GPU-batching / CUDA-graph stack, "rather than require a bespoke serving system."

## 2. Technical details

**How relevance is judged (the label scale).** Pinterest uses a five-level scale: Highly Relevant (L5), Relevant (L4), Marginally Relevant (L3), Irrelevant (L2), Highly Irrelevant (L1). Both teacher and student predict a probability distribution over these five grades.

**Teacher training data and label quality.**
- About 0.8M query-Pin pairs across multiple locales, combining human annotations with GPT-5-generated labels. GPT-5 labels are 3.75% of pairs and fill in locales with too few human annotations.
- **Human-vs-LLM label agreement.** On a validation subset that has both label sources, GPT-5 labels exactly matched human annotations on about 65% of pairs. Against "gold-standard labels", GPT-5 had an RMSE of 0.28 and the corresponding human annotations 0.34. The authors call this "evidence that they are suitable as supplemental supervision." The paper does not say how the gold-standard labels were produced.
- Human annotations are scarce and costly, so they are "reserved for teacher model training, calibration, and evaluation." The student is trained only on teacher labels.

**VLM teacher.**
- Qwen3-VL-4B-Instruct. Each query-Pin pair becomes a chat prompt with the Pin image plus the query, Pin title, description, titles of boards the Pin was saved to, and historically high-engagement search queries for the Pin.
- Scoring: take the next-token logits, restrict them to the tokens "1"–"5", and softmax. That gives the categorical grade distribution used as the soft label.
- LoRA (rank 16, α = 64, dropout 0.05) on the language model only; the vision tower and aligner are frozen. Pointwise cross-entropy, 25,000 steps, AdamW at 5×10⁻⁵, eight A100s. Prompts are capped at 1,024 text tokens and 512 image patches.
- Offline batch labelling uses Ray plus vLLM and produces "millions of samples per day." Throughput comes mainly from (1) single-token constrained decoding over the five label tokens and (2) prefetching images on CPU workers so GPUs do not wait on image I/O.

**Cross-encoder student.**
- Multilingual MiniLM (v2, 6 or 12 layers) cross-encoder over `[CLS] q [SEP][SEP] t_p [SEP]`. Pin text = synthetic caption ⊕ title ⊕ description ⊕ board titles ⊕ engaged queries. The student still sees a caption, not pixels. PinCLIP visual embeddings enter as a feature in the structured stack.
- The cross-encoder output is fused with the existing structured stack (sparse, dense, categorical and embedding features → projection → full-rank DCNv2 cross layer → MLP). A shared head outputs 5-level logits.
- Loss: cross-entropy against the teacher's 5-level soft distribution. The authors argue soft labels "preserve the teacher's uncertainty structure and inter-grade similarity."
- Training data: 14 days of search-log pairs, about 6M pairs sampled per day, labelled by the teacher in each training cycle.

**Serving optimizations.**
- *Split tokenization.* Pin text is tokenized in a daily CPU batch and stored in a KV store. The query is tokenized once per request after query understanding, reused across all candidates and cached for repeated queries. Sequence assembly uses pure tensor ops, so CUDA-graph capture stays stable.
- *Fixed 16-token query budget.* Only 0.13% of sampled production queries exceed it.
- *FP8 quantization* of most linear layers; the final prediction layer stays in BF16. Model-only batch latency drops by up to 11.94%, with about 10% observed in production.
- *Depth and sequence length.* The 6-layer, 50-token configuration was chosen. Field order inside the 50 tokens was tuned with leave-one-out and integrated-gradients analysis. Historically engaged queries mattered most: removing them cost −2.26% accuracy at 256 tokens, and they had the highest attribution (1.54).

**Evaluation design.**
- *Offline, human-labelled.* Held-out pairs, disjoint from teacher training data. 2,000 queries per locale, with Pins stratified by relevance grade so that every grade is well represented. There is an extra English set of complex multi-attribute queries. About 0.12M pairs in total, split into Overall, Non-English and Complex sets.
- *Offline, teacher-labelled.* A similarly sized sample from search logs, "representative of production traffic", used to measure distillation fidelity and pick the student configuration.
- *Offline metrics.* Accuracy; RMSE, computed on the expected grade (a probability-weighted sum over grades); and quadratic weighted kappa (QWK).
- *Online metrics.* User-level randomized A/B tests scored on predefined, held-out query sets, built with the stratified sampling approach of Wang et al. (2026). Metrics are sDCG@8 and b5-sDCG@8. sDCG differs from nDCG in its normalizer: it assumes an unlimited supply of L5 results, so the denominator is fixed. The authors chose it because nDCG "normalizes each arm against its own ideal ordering and may not reward an arm for surfacing more relevant Pins in the top K." b5-sDCG binarizes the labels at L5 versus the rest. K = 8 is "a business choice" focused on the top of the feed. The paper calls these "judged relevance" metrics but does not say in this text whether humans or a model judged the online results.
- *Control.* In all A/B arms, training window, data volume, structured features, engagement model, retrieval and blending are held fixed, and only the relevance model varies. The control is the prior production bi-encoder DCNv2 student trained from the baseline teacher.

## 3. Impact — potential & realized

All results below are realized measurements on Pinterest data. The offline results use human-labelled or teacher-labelled held-out sets; the online results come from production A/B tests. The framework "has been successfully deployed on Pinterest search."

**Teacher vs. human labels (Table 1).** Lifts are relative to the XLM-RoBERTa-large caption-based teacher.

| Teacher variant | Eval set | Acc | RMSE | QWK |
|---|---|---|---|---|
| Qwen3-VL-4B text-only (captions) | Overall | +3.5% | −7.7% | +2.9% |
| Qwen3-VL-4B image-only | Overall | +3.1% | −4.2% | +1.4% |
| Qwen3-VL-4B image + text | Overall | **+6.3%** | **−16.6%** | **+5.6%** |
| Qwen3-VL-4B image + text | Non-English | +7.3% | −17.5% | +7.9% |
| Qwen3-VL-4B image + text | Complex | +4.8% | −14.9% | +3.0% |

- The authors attribute the text-only gains to "increased model capacity" and the extra multimodal gains to "direct visual understanding."
- Image-only underperforms text-only on all three sets. On Complex queries it is slightly worse than the old baseline (−0.7% accuracy, +3.7% RMSE). The authors read this as "visual and textual signals are complementary."
- *Teacher size (Table 7).* Going from 2B to 4B raised QWK from 0.823 to 0.831 and cut throughput from 174 to 135 samples/s. Going from 4B to 8B added only +0.2% QWK for −25.9% throughput, so 4B was chosen. nDCG was 0.993–0.994 for all three sizes.
- *Error patterns (qualitative).* The teacher treats content-type words ("tattoo", "quotes") as literal visual constraints and under-scores, for example, a tattoo design shown on paper. It also matches the head noun while ignoring modifiers ("quick hairstyles for little girls natural hair"), which leads to over-scoring.

**Student vs. human labels (Table 3, 6-layer/50-token CE).**
- The baseline (no CE, no VLM) scores Overall accuracy 0.643 / RMSE 0.551 / QWK 0.797.
- The full VLM (image+text) + CE student scores 0.666 / 0.498 / 0.829 (+3.6% / −9.6% / +4.0%).
- On Complex queries it scores 0.714 / 0.364 / 0.868 (+3.0% / −10.1% / +1.5%).
- The VLM teacher drives most of the Overall and Non-English gains; VLM-only and the full model have the same 0.666 Overall accuracy. The cross-encoder's extra gain is concentrated on Complex queries: accuracy lift goes from +2.2% to +3.0% and RMSE reduction from −6.2% to −10.1%.
- *Does visual grounding survive distillation?* The comparison is the same student trained from a text-only Qwen3-VL teacher versus from the image+text teacher, with everything else identical. Pixel-grounded supervision raises the Overall accuracy gain from 3.1% to 3.6% and the RMSE reduction from 5.6% to 9.6%. On Complex queries the accuracy gain rises from 1.2% to 3.0% and the RMSE reduction from 4.0% to 10.1%. The authors conclude that "visual grounding is retained after distillation."

**Student vs. teacher (distillation fidelity).**
- On 8.5M teacher-labelled pairs, exact grade agreement is 84.9% and 95.3% of predictions are within one grade.
- Large reversals are rare: 1.5% of teacher-L1 pairs get L5 from the student.
- Disagreement concentrates at L4, the rarest grade (5.0% of data). Only 46.8% of teacher-L4 pairs get L4 from the student; 36.7% go to L5 and 15.1% to L3.
- *Quality-throughput frontier (Table 2, teacher labels).* Accuracy rises from 0.790 (no CE) to 0.793 for L6/50 tokens and 0.817 for L12/256 tokens. CUDA-graph throughput at batch 128 falls from 1,465 to 182.1 and 12.8 batches/s respectively.

**Online A/B, short-term relevance (Tables 4–5).** Lifts over control with 95% CIs.

| Arm | US General sDCG | US General b5-sDCG | US Complex sDCG | US Complex b5-sDCG |
|---|---|---|---|---|
| CE, 50-tok ("CE only" in Table 5) | +0.25 [0.22, 0.28] | +1.28 [1.12, 1.44] | +0.40 [0.33, 0.46] | +2.94 [2.28, 3.59] |
| CE, 100-tok (Table 4 only) | +0.29 [0.26, 0.32] | +1.59 [1.42, 1.76] | +0.64 [0.55, 0.73] | +4.94 [4.14, 5.74] |
| VLM teacher only | +0.58 [0.42, 0.73] | +2.21 [1.62, 2.80] | +0.65 [0.49, 0.81] | +4.11 [2.53, 5.69] |
| VLM teacher + CE (50-tok) | **+0.61 [0.51, 0.70]** | **+3.08 [2.58, 3.58]** | **+0.86 [0.71, 1.01]** | **+6.43 [4.96, 7.91]** |

- The query sets are about 5,000 US general queries, 2,000 US complex queries and 10,000 queries across five international locales. International b5-sDCG lifts for the two CE arms of Table 4 ranged from +0.61 to +1.23 (50-tok) and from +1.03 to +1.46 (100-tok). All are positive.
- Reported significance: p < 10⁻⁴ for Table 4 and p < 10⁻⁶ for Table 5. Adding the CE to the VLM-supervised student is significant at p < 0.01 on US General and p < 0.001 on US Complex. On complex queries, that increment "accounts for 36% of the full model's b5-sDCG gain."
- **50 vs. 100 tokens.** The 100-token model was better online, but 50 tokens "more than doubles CUDA-graph throughput" (83.0 → 182.1 batches/s) while "preserving most of the online relevance gain", so 50 tokens shipped.

**Online A/B, two-month engagement (Table 6).** About 12.5M users per arm; full framework vs. prior production student. The paper says "all metrics are statistically significant" but gives no CIs.
- Search: impressions +2.3%, repins +5.4%, closeups +3.8%, long-clicks +3.3%.
- Commercial: product repins +5.7%, product repin + long-click +5.7%, product closeups +3.4%.
- Other: sessions with ≥1 strong success action +0.3%; surface rate for fresh and emerging engagement +2.8%.

**Serving cost (realized).**
- In saturated single-host load tests (one L40S GPU, 200–650 QPS), the CE raised p50/p90/p99 latency from 20.5/30/38 ms to 25/35/44 ms. Peak throughput fell 16%, from 37.0K to 31.1K items/s.
- In production, autoscaling keeps p90 within the 30 ms target using about 15% additional fleet capacity.
- The end-to-end cost is much smaller than the model-only microbenchmark suggests, because the relevance model "accounts for only a small fraction of end-to-end latency" next to the engagement model.

**Potential (authors' view, not measured).** The framework "can extend to other multimodal retrieval settings such as e-commerce product search." The serving optimizations are "model-agnostic." Future work: image-derived representations on the Pin side of the student, other distillation objectives, and adaptive token budgets.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — a well-instrumented production upgrade (pixel-grounded teacher plus in-ranker cross-encoder), with unusually clean ablations from offline labels through to online judged relevance

**What is new.** Each piece has precedent: LLM-to-student relevance distillation (Pinterest's own 2024 work, Walmart, eBay), VLM judges, and MiniLM cross-encoders. Etsy's recent paper even uses the same Qwen3-VL-4B teacher size. What this paper adds is a full set of matched ablations through every layer of measurement: teacher vs. humans, student vs. humans, student vs. teacher, short-term online judged relevance, then two-month engagement, with the teacher's input modality isolated as the only difference. The "does visual grounding survive distillation into a text-only student?" experiment is the most useful result. The answer is yes, and most clearly on complex queries, even though the student never sees pixels.

**For people who measure relevance.**
- *Offline and online gains differ greatly in size.* Overall student accuracy rises only 0.643 → 0.666, yet top-8 L5 density rises 3–6% online. Small pointwise gains on a grade-stratified set can mean large changes in what reaches the top of the feed. Pointwise metrics alone would undersell this model.
- *The sDCG argument is worth copying.* Per-arm nDCG normalization can hide an arm that simply surfaces more highly relevant items. A fixed normalizer avoids that.
- *Watch the judge.* The online "judged relevance" comes from a pipeline the paper references but does not describe here. If it is model-based, it may share biases with the VLM teacher it is scoring, for example if both are vision-language models tuned on the same Pinterest labels. The two-month engagement results are the independent check, and they line up.
- *GPT-5 beat the human annotations against gold labels* (RMSE 0.28 vs. 0.34) on the subset where both exist. That is a notable data point on LLM labels as supervision, but it rests on an unexplained gold standard and on only 3.75% of the training pairs.
- *The L4 grade is the weak point.* The student moves more than half of teacher-L4 pairs to a neighbouring grade, mostly up to L5. Any metric that binarizes at L5 (b5-sDCG) is sensitive to this L4/L5 boundary.

**Adoption barriers.** You need a sizeable multilingual human-labelled set (about 0.8M pairs) to fine-tune the teacher, daily VLM batch labelling of about 6M pairs, and about 15% more serving fleet. The split-tokenization and CUDA-graph tricks are reusable by anyone who runs cross-encoders over thousands of candidates.

### Similar / related work

- [**LLM-based Relevance Assessment for Web-Scale Search Evaluation at Pinterest**](2026-10-08-pinterest-llm-relevance-assessment-search-evaluation.md) (in this bank) — Pinterest's earlier fine-tuned text-only judge and stratified, Neyman-allocated query sampling for measuring relevance in A/B tests. This paper's online sDCG evaluation follows the stratified sampling approach of Wang et al. (2026), a later paper with overlapping Pinterest authors.
- [**Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs**](2026-12-15-etsy-human-aligned-multimodal-llm-search-relevance.md) (in this bank) — Etsy's near-parallel design: a Qwen3-VL-4B multimodal teacher distilled into a small student, with LLM labels aligned to experts. Etsy uses a three-tower student; Pinterest puts a cross-encoder inside the ranker.
- [**REAL: A Rubric- and Evidence-driven Agentic Labeling Framework for Search Relevance**](2026-12-03-arxiv-real-agentic-relevance-labeling-kuaishou.md) (in this bank) — another way to produce relevance labels at scale for training a production relevance model, validated with an online A/B test.
- [**Improving Pinterest search relevance using large language models**](https://arxiv.org/abs/2410.17152) — Wang et al. (2024), the direct predecessor. It distilled a caption-mediated text-only teacher (the XLM-RoBERTa-large baseline in Table 1) into the bi-encoder student used as the control here.

### Jargon buster

- **Cross-encoder vs. bi-encoder** — A bi-encoder embeds the query and the document separately and compares the vectors, which is fast and precomputable. A cross-encoder feeds both into one transformer so every query token can attend to every document token, which is more accurate but must run per pair.
- **Soft-label distillation** — Training a small "student" to match a big "teacher's" full probability distribution over grades rather than just its top grade, so the student also learns the teacher's uncertainty.
- **QWK (quadratic weighted kappa)** — An agreement score for ordinal labels that penalizes disagreements by the square of their distance. Calling L5 an L1 costs far more than calling it an L4.
- **sDCG@K / b5-sDCG@K** — A DCG variant whose normalizer assumes an endless supply of top-grade results, so arms are compared on an absolute scale. The b5 version counts only "Highly Relevant" (L5) results as hits.
- **CUDA graphs** — A GPU feature that records a fixed sequence of kernel launches once and replays it, cutting launch overhead. It requires static shapes and no host synchronization.
- **FP8 quantization** — Running matrix multiplies in 8-bit floating point instead of 16-bit to save latency and memory, at some risk to precision.
- **Integrated gradients** — An attribution method that sums gradients along a path from a baseline input to the real input, to estimate how much each input token contributed to a prediction.
