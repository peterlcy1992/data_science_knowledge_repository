---
id: arxiv-averaging-not-adding-second-passage-llm-reader
title: "Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds"
source: "arXiv (cs.CL) — Zongye Lyu (Monash University)"
url: "https://arxiv.org/abs/2612.36181"
published: "2026-12"
added: "2026-12-23"
category: llm-genai
tags: [rag, retrieval-evaluation, evidence-integration, difference-in-differences, recall, ndcg, hit-rate, choosing-k, log-odds, meta-analysis, llm-readers]
novelty: 4
sourced_via: "full-text fetch"
---

# Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds

**Source:** [arXiv (cs.CL) — Zongye Lyu (Monash University)](https://arxiv.org/abs/2612.36181) · Published 2026-12 · Added 2026-12-23
**Category:** LLMs & Generative AI · **Tags:** `rag`, `retrieval-evaluation`, `evidence-integration`, `difference-in-differences`, `recall`, `ndcg`, `hit-rate`, `choosing-k`, `log-odds`, `meta-analysis`, `llm-readers`

## TL;DR

Recall and nDCG assume that adding a relevant passage can never make a retrieved list worse. This paper tests that on the language model that reads the list. Take a question the model cannot answer alone and a passage that leads it to the right answer. Swap neutral filler for a second passage that also leads to the answer, but less strongly. In all ten open-weight models tested (1.5B to 72B parameters), the log-odds of the correct answer fell, by 0.7 to 1.8 logits. The pattern fits a weighted average of the two passages rather than a sum. In a list of ten that also holds eight irrelevant passages, the same weaker passage raises the odds instead. The drop seldom changed the answer itself, and simple relevance labels were still enough to rank retrieval systems at a fixed list length.

## 1. Business context

- **The decision.** Teams building retrieval-augmented generation (RAG) choose a retriever, a reranker and the number of passages *k* mostly by scoring lists with recall, nDCG or hit rate.
- **The hidden assumption.** Those metrics were built for people scanning a ranking. Under recall and nDCG, adding a relevant passage never lowers the score. If a metric misjudges what a list is worth to the model, "the system is tuned toward the wrong lists".
- **Prior state.** Earlier work mostly studied passages that do not help: irrelevant text that distracts, or relevant text buried in the middle. The author knows of no earlier test that sets a weaker supporting passage beside a stronger one against a control.
- **The question.** Does the model (the "reader") add up the evidence in its passages, or average it? The two rules predict opposite signs for the same change, an idea borrowed from 1960s studies of human judgement.

## 2. Technical details

**What is measured.** The log-odds that the reader generates the gold answer (any accepted alias) and then stops, computed from its token probabilities.

**The pair test**

1. Keep only questions the reader gets wrong with no passage. Questions come from NQ and TriviaQA, with 200 candidate Wikipedia passages each.
2. Find two *supporting* passages from different articles. Each leads the reader to the right answer when read alone. The weaker one is at least 1.5 logits below the stronger, and at least 1.5 above the no-passage value.
3. Compare two contexts of equal length: stronger passage plus filler (the string "no document no document …") against stronger plus weaker. Both orders are averaged, so position cancels.
4. Run the same swap on a control pair: two passages that contain the answer but do not lead the reader to it. Subtracting that change gives a **difference-in-differences** (DiD), which removes any cost that *any* second passage would bring.

Passages are selected in one run and every context is measured again in a separate run, so lucky noise at selection does not leak into the test.

**Readers.** Ten open-weight, instruction-tuned models from the Qwen, Llama, Mistral and Phi families, with 150 to 664 qualifying questions each. Intervals are 95% bootstrap intervals over questions, estimates are combined with a random-effects meta-analysis, and the ten p-values are Holm-corrected.

**Five candidate rules.** Adding, averaging (a weighted mean that includes the reader's prior belief), max (follow the best passage), Luce's rule, and a discounting law from earlier work. Each is fitted per reader and scored by cross-validated error on the two-passage contexts.

**Toy version from the paper.** Give the stronger passage a value of 10, the weaker 4 and an irrelevant one 0, with equal weights. Two supporting passages average 7, below 10. With eight irrelevant passages in the list, the mean is already down near 1, and the weaker passage lifts it to 1.4.

## 3. Impact — potential & realized

**Realized: the pair test**

| Change in log-odds of the right answer | Result across the ten readers |
|---|---|
| Weaker passage alone, against filler | +2.5 to +9.3 |
| Weaker passage beside the stronger one | −0.7 to −1.8 (every interval excludes zero) |
| Net of the control pair (DiD), combined | −2.01 [−2.37, −1.65] |
| Weaker passage in a list of ten with eight irrelevant ones | +0.2 to +1.7 (every interval above zero) |

- **The weaker the passage, the bigger the drop.** On questions with two candidates, the weaker candidate cost a further 1.10 logits. A "follow the best passage" rule does not predict that.
- **No trend with size.** The effect shows no detectable change from 1.5B to 72B parameters.
- **Averaging fits best of the five rules in every reader, with a caveat.** It also has the most fitted constants. Given one share per kind of passage, adding predicts about as well, but its two fitted shares sum to 0.91–1.00, as the weights of an average do.
- **Answers rarely changed.** Beside filler, the stronger passage already gave the right answer on 93–99% of these questions, so a drop of a logit or two left most answers as they were. For phi-4, greedy accuracy rose 3.8 points while the log-odds fell.
- **Such pairs are common.** In a check added after the results, about half of top-10 lists for questions a reader could not answer alone held two supporting passages at least 1.5 logits apart (seven readers).

**Realized: what it means for retrieval metrics**
- **Ranking systems at a fixed k.** Across eight retrieval systems, a purpose-built averaging metric did not beat hit rate or precision in any reader. Hit rate had the highest mean rank agreement with accuracy from k = 3 on.
- **Choosing k.** Up to 20 passages, accuracy rose with k for almost every reader and system, so hit rate, which always picks the longest list, chose best. Of five Qwen readers taken to 100 passages, only the smallest (3B) lost accuracy, by 2.47 points from 20 to 100. There the averaging metric beat hit rate by 2.41 points, but a fixed k of 20 also stopped before the fall. For three readers whose accuracy kept rising, it stopped too early.
- **Lists that lack the answer gain most.** Going from 20 to 100 passages added 8–14 points where the top 20 held no relevant passage.

**Limits stated by the author.** English factoid questions with short answers only; the rule describes pairs at a fixed length; it is read from outputs, not from the model's internals; closed models do not expose the needed probabilities; and one of the ten readers also served as the judge.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a clean controlled test showing that readers average two passages, plus an honest account of how little that changes at a fixed k

**What is new.** That extra context can hurt a RAG system is well known. What is new is the design: both passages are *helpful*, length is fixed, position is averaged out, and a control pair absorbs the generic cost of a second passage. That isolates the combination rule. Borrowing the adding-versus-averaging test from Anderson's 1965 work on human impressions is a neat piece of transfer.

**The null results are the useful part.** The author builds an averaging-based metric and then reports that it does not rank systems better than hit rate. If you came for a reason to replace your retrieval metric, this paper mostly tells you not to bother at a fixed k.

**Where I would push back**
- *Log-odds are not accuracy.* The headline "lowers the odds" is true, but at 93–99% baseline accuracy the drop is mostly invisible to users. In the third of questions where the stronger passage was weakest, the pooled accuracy cost was −0.8 points with an interval of −2.7 to 1.1.
- *Selected questions.* The pairs were chosen so the rules disagree. The result describes how readers combine such pairs, not the average effect of adding a passage.
- *Filler is unusual.* A repeated "no document" string is not something a retriever returns. The checks with placeholder and off-topic text help; replacing the *top-ranked irrelevant* passage raised the odds.

**What to do on Monday.** Keep hit rate or precision for comparing retrievers. When you tune k, measure end-to-end accuracy on your own reader, because no label-based metric that can only rise will warn you when accuracy falls. If you drop passages, drop irrelevant ones first.

### Similar / related work

- [**How Much of a Retrieval Gain Is Noise?**](2026-12-09-arxiv-how-much-retrieval-gain-is-noise.md) (in this bank) — the sampling-error side of retrieval evaluation, where this paper questions what the metric rewards
- [**Agentic RAG Evaluation: Budget Allocation Across Questions, Trajectories, and Reads**](2026-10-06-arxiv-agentic-rag-evaluation-budget-allocation.md) (in this bank) — how to spend an evaluation budget once you accept that end-to-end accuracy must be measured
- [**Reduce RAG Costs on Amazon Bedrock with Query-Aware Compression**](2026-09-02-aws-bedrock-query-aware-rag-compression.md) (in this bank) — trims retrieved context for cost; this paper asks what trimming does to the answer
- [**Lost in the Middle**](https://arxiv.org/abs/2307.03172) — showed that where a relevant passage sits in a long context changes accuracy; cited by the paper
- [**The Power of Noise**](https://arxiv.org/abs/2401.14887) — found that random passages can raise RAG accuracy; cited by the paper
- [**Evidence integration in large language models**](https://arxiv.org/abs/2609.04290) — source of the discounting law, which predicted these pairs worst of the five rules

### Jargon buster

- **Reader** — The language model that receives the retrieved passages and writes the answer.
- **Logit / log-odds** — The logarithm of the odds of an event. Near certainty, a change of one logit barely moves the probability.
- **Recall@k, nDCG@k** — List scores that add up the relevance of the top k passages; nDCG gives more credit to higher positions.
- **Hit rate@k** — Whether at least one of the top k passages is relevant.
- **Difference-in-differences** — Comparing a change in one group with the same change in a control group, so shared effects cancel.
- **Random-effects meta-analysis** — Pooling estimates while allowing the true effect to differ between studies, here between models.
- **Holm correction** — A step-by-step adjustment that limits false positives when many tests are run.
