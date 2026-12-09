---
id: arxiv-how-much-retrieval-gain-is-noise
title: "How Much of a Retrieval Gain Is Noise?"
source: "arXiv (cs.CV)"
url: "https://arxiv.org/abs/2612.10224"
published: "2026-12"
added: "2026-12-09"
category: search-ranking
tags: [retrieval-evaluation, clustered-standard-errors, design-effect, intraclass-correlation, statistical-power, minimum-detectable-effect, seed-variance, benchmark-noise, image-text-retrieval, clip, model-comparison]
novelty: 3
sourced_via: "full-text fetch"
---

# How Much of a Retrieval Gain Is Noise?

**Source:** [arXiv (cs.CV)](https://arxiv.org/abs/2612.10224) · Published 2026-12 · Added 2026-12-09
**Category:** Search & Ranking · **Tags:** `retrieval-evaluation`, `clustered-standard-errors`, `design-effect`, `intraclass-correlation`, `statistical-power`, `minimum-detectable-effect`, `seed-variance`, `benchmark-noise`, `image-text-retrieval`, `clip`, `model-comparison`

## TL;DR

Image and video retrieval benchmarks give each item several text queries (5 captions per COCO/Flickr30k image, ~40 per MSVD video) but report results as if every query were independent. Raghav Kachroo (UCSD) measures what this hides using clustered standard errors. With many queries per item, error bars are about 3× too small: on MSVD, 4 of 10 fine-tuned model pairs look significant only under the naive calculation, and two runs of the *same* recipe look significantly different about half the time. With five captions the inflation is smaller (1.2–1.3×), but test sets are small: on Flickr30k a gap of about 1.8 R@1 between fine-tuned models is needed for 80% power. Training seeds add about as much noise again. The paper releases a tool, `retriewell`, that applies three fixes.

## 1. Business context

- **The practical problem.** Retrieval papers and internal model reviews often ship on a one-to-two point R@1 gain from a single run. If the standard error is computed per query when queries cluster by item, the interval is too narrow and "wins" are partly noise.
- **Where it was noticed.** In the NVIDIA CASCADE driving-scenario challenge, the author's dev set had 711 queries but few distinct scenarios. Three ideas rejected on it became their largest gains on 298 unseen scenarios. (Section 1 says 64 distinct scenarios; Section 3 says 711 queries, 71 scenarios. The paper doesn't reconcile the two.)
- **Why it is structural.** If a model fails on a hard image it usually fails on most of its captions, so captions carry less information than their count. Test sets are also small: Flickr30k's standard test split is 1,000 images.
- **Scope of the claim.** The statistics are standard (Kish 1965 design effects; Cameron & Miller 2015 cluster-robust inference) and were recently applied to LLM evaluation (Miller 2024). The paper's claim is that, to the author's knowledge, they have not been *measured* for image and video retrieval benchmarks.

## 2. Technical details

- **Benchmarks.** CASCADE (3,108 validation queries paraphrasing 298 scenarios); COCO 5k (5,000 images, 25,010 captions); Flickr30k 1k (1,000 images, 5,000 captions); MSVD (670 test videos, 27,763 captions, 21–81 per video, 12 frames averaged). Karpathy splits for COCO/Flickr30k, standard split for MSVD. Metric: text-to-image (text-to-video) R@1. Image-to-text, with one query per image, serves as a control.
- **Models.** 16 public zero-shot OpenCLIP models. Five ViT-B/16 models from different pretraining families, each fine-tuned once on Flickr30k and once on MSVD (COCO = zero-shot transfer from Flickr30k training). 71 fine-tuning runs in total across recipes and seeds.
- **Statistics.** For each model pair, take the per-query difference and compute its SE two ways: naive (queries independent) and clustered by image, video or scenario. **Minimum detectable difference = 2.8 × SE of the difference** (80% power, 5% level). It depends on how often the two models disagree, so medians over pairs are reported.
- **Validation.** In simulations with a known answer, clustered intervals had coverage 0.945–0.962, and naive ones fell short as predicted. The zero-shot study was rerun on different hardware with identical conclusions. Experiment rules were fixed in code before results were seen.
- **Seed study.** Three ViT-B/32 recipes on Flickr30k, 10 seeds each, paired by seed and data order: R0 (lr 1e-5, 5 epochs), R1 (doubled lr), R2 (twice the epochs). Intervals resample seed pairs and images together.
- **Pool check.** Test images are also the retrieval pool. Resampling images as both queries and distractors widened intervals by a median 0.7% (Flickr30k) and 5.5% (COCO) and changed 1 of 240 verdicts.

## 3. Impact — potential & realized

**Realized (reported by the source).**

- **CASCADE:** paraphrases score almost identically (ICC 0.95), so 3,108 queries behave like about 300. Clustered SEs for system differences are 2.9× naive; a scenario's 11 paraphrases carry about as much information as 1.2 independent queries. Two changes the author had adopted lose significance once grouped: motion model +0.0071 R-Precision, per-query CI [+0.0032, +0.0111] vs per-scenario [−0.0041, +0.0183]; parser v2 +0.0026, [+0.0009, +0.0043] vs [−0.0010, +0.0063].
- **Inflation / min. detectable R@1 gap / naive-only "flips":** Flickr30k zero-shot (120 pairs) 1.31×, 2.3, 3; Flickr30k fine-tuned (10) 1.19×, 1.8, 2; COCO zero-shot (120) 1.31×, 1.1, 0; COCO transfer (10) 1.27×, 1.0, 1; MSVD zero-shot (120) 3.36×, 2.4, 12; MSVD fine-tuned (10) 3.35×, 2.3, 4.
- **MSVD:** clustered SEs are 3.4× naive. The design effect predicted beforehand from COCO's correlation (2.9×) matches only after word-for-word repeated captions are removed (2.9×).
- **Seeds:** a new seed moves R@1 by an SD of 0.1–0.4 points. R0−R1 +0.86 [+0.38, +1.34] on Flickr30k; R0−R2 −0.28 [−0.79, +0.23], where one run of each picks the wrong winner 27% of the time (8% on COCO, where the difference is +0.33 [+0.10, +0.56]); R1−R2 −1.14 [−1.68, −0.60]. Across 135 same-recipe run pairs, a naive test said "significant" 8% of the time vs 5% expected. On MSVD the rate is 47–56% naive vs 0–2% grouped.
- **Tool:** `retriewell` (pip install retriewell) works on TREC-format runs or similarity matrices. It infers grouping from relevance labels, counts seeds as noise for recipe-level claims, handles crossed groupings (item × wording template; Cameron et al. 2011), and plans seed counts.

**Potential.** The three fixes: (1) group by item when resampling; (2) report the interval and the detectable gap for the specific pair compared; (3) run seeds for small changes. The author does not argue for fewer queries per item. Instead, paraphrase benchmarks should report consistency across a scenario's wordings as a separate metric. Stated limitations: fine-tuned models reach 76–80 R@1 on Flickr30k, and the strongest published models may have slightly lower noise floors. The seed results cover standard CLIP-style fine-tuning only. The CASCADE analysis ranks 1,549 of 2,066 clips. No multiple-comparison correction is applied.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — Textbook cluster-robust inference, carefully measured on benchmarks nobody had checked

The method is not new (the author says so). The value is in measuring it cleanly: pre-registered rules, a simulation coverage check, a COCO-based design-effect prediction tested on MSVD, and the 135 same-recipe pairs that turn "error bars too small" into a 47–56% false-positive rate. For a DS reader this is the A/B-testing unit-of-analysis rule applied to offline evals: randomise or resample at the item, not at the query, and size the test before you trust it. The seed result is the more under-appreciated point. A 0.3-point recipe change picked the wrong winner 27% of the time on Flickr30k, and no test-set interval would show that. It is a short single-author note with small fine-tuned pair counts (10), and the 64-vs-71 scenario inconsistency should be fixed. The checklist carries over directly to search and recsys offline evals, where queries cluster by user, session or template.

### Similar / related work

- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — same design-effect/ICC logic for LLM benchmarks whose problems cluster by source, tested out-of-sample for planning.
- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — a complementary failure: ranking noisy scores inflates the top, handled with a task-level bootstrap.
- [**Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations**](https://arxiv.org/abs/2411.00640) — Miller (2024), the paper's main precedent, applies clustered SEs to LLM evals and finds similar (~3×) inflation.

### Jargon buster

- **Clustered standard error** — An SE that lets observations within a group (all captions of one image) be correlated. It is wider than the naive SE when they are.
- **Design effect** — How much clustering inflates variance relative to independent sampling. Roughly 1 + (m − 1)·ICC for groups of size m. Its square root is the SE inflation.
- **Intraclass correlation (ICC)** — The share of variance that is between groups. An ICC of 0.95 means a scenario's paraphrases behave almost like one query.
- **Minimum detectable difference** — The smallest true gap a test detects with the target power (here 80% at α = 0.05). The paper uses 2.8 × SE of the difference.
- **Recall@1 (R@1)** — The share of queries whose correct item is ranked first.
