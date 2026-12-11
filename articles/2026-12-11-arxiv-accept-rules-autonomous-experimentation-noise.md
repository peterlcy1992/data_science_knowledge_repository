---
id: arxiv-accept-rules-autonomous-experimentation-noise
title: "Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation"
source: "arXiv (cs.LG) — Jalaian (Univ. of West Florida) & Dasari (DEVCOM Army Research Laboratory)"
url: "https://arxiv.org/abs/2612.15967"
published: "2026-12"
added: "2026-12-11"
category: experimentation-causal
tags: [accept-rules, autonomous-experimentation, replicate-variance, noise-floor, sequential-testing, e-processes, anytime-valid-inference, peeking, winners-curse, welch-test, quantization, ai-scientists]
novelty: 4
sourced_via: "full-text fetch"
---

# Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation

**Source:** [arXiv (cs.LG) — Jalaian & Dasari](https://arxiv.org/abs/2612.15967) · Published 2026-12 · Added 2026-12-11
**Category:** Experimentation & Causal Inference · **Tags:** `accept-rules`, `autonomous-experimentation`, `replicate-variance`, `noise-floor`, `sequential-testing`, `e-processes`, `anytime-valid-inference`, `peeking`, `winners-curse`, `welch-test`, `quantization`, `ai-scientists`

## TL;DR

Autonomous research loops (an agent proposes a code change, trains, compares with the incumbent, keeps it if the number went up) usually decide on a single run. Brian Jalaian and Venkat Dasari re-ran one published LLM distill-and-quantize pipeline 30 times in each of 16 conditions (480 runs) to measure the noise of simply re-executing the same code. Replayed over those real runs, "best-of-one" accepts **45.8%** of changes that do nothing, and peeking at a Welch test after every run accepts **11.4%**, against a nominal 5%. A fixed five-run Welch test held 4.6%. The paper also shows that a common "plug-in" e-process is not actually anytime-valid, that the valid version has very little power at this horizon, and that the 4-bit quantizer, not training, sets most of the noise floor.

## 1. Business context

- **The setting.** Systems of this shape "now write and run their own experiments at scale". The concrete example is Karpathy's *autoresearch*: an agent edits the training code, trains for five minutes, and keeps or resets the branch depending on whether validation bits-per-byte improved, treating differences of about 0.001 bpb as decision-relevant. The authors note that the words seed, variance, noise and significance appear in neither of its documents.
- **The key ratio.** Whether a one-run rule is sound depends on **ρ = typical true effect of a proposed change ÷ SD of re-executing the same code**. When ρ ≫ 1 statistics are "a tax"; when ρ ≲ 1 a single run "cannot separate an improvement from luck", and the loop "ratchets on noise while its log shows a rising curve". The authors say they know of no published measurement of ρ, "because measuring it costs exactly the replicates everyone skips".
- **Why a loop is different from a human.** The ML-variance literature tells human authors to report distributions, not maxima. "A loop cannot act on advice. It needs a decision rule with a stated error guarantee", and that rule needs a measured σ.
- **Precedent outside ML.** The A-Lab autonomous materials lab required an author correction after re-analysis found 4 of 40 automatically accepted syntheses inconclusive.

## 2. Technical details

**The pipeline measured (the authors' own, from an earlier preprint).**
- About 600 Self-Instruct-style training instructions per task, synthesised once (manifests record Llama 4 Scout as generator) and frozen for all runs.
- KL distillation from Llama 3.3-70B-Instruct into a Llama 3.2-3B student with LoRA; a 16-trial Optuna TPE search picks distillation weight λ, LoRA rank/scale, learning rate, temperature and weight decay by validation loss.
- The merged student is quantized to 4-bit with GPTQ (llmcompressor 0.7.1), then evaluated with lm-eval-harness on one of 8 benchmarks (ARC-e, CommonsenseQA, HellaSwag, MMLU, OpenBookQA, PIQA, SIQA, WinoGrande).
- The comparison the pipeline exists to make: Adam vs Muon, i.e. whether Muon-trained models quantize more gracefully when fine-tuning.
- **Replication:** 8 tasks × 2 optimizers × 30 replicates = 480 runs, 960 benchmark evaluations, 7,680 logged hyperparameter trials, on NVIDIA B200s under one pinned harness. The search is unseeded, so replicates differ in the Optuna draw, nondeterministic GPU kernels and the quantizer's random calibration order — "precisely how a loop re-runs a proposal it has already written".

**The noise floor (Section 4).**
- Before quantization, replicate SD is 0.09–0.32 accuracy points (median 0.12). After 4-bit GPTQ, the metric the pipeline reports varies by 0.21–0.89 (median 0.55): 1.5–9.7× larger (median 3.8×) in all 16 conditions. A fixed 0.5-point improvement is therefore a 2.4σ effect on HellaSwag/Adam but 0.56σ on ARC-e/Adam. After quantization, 9 of 16 conditions have SD above 0.5 points.
- Pre- and post-quantization accuracy of the same run barely correlate (pooled r = +0.09).
- **Source of the noise.** Re-quantizing the same trained model three more times varies about as much as a fresh re-execution (pooled variance ratio 1.13, F interval 0.87–1.48). The randomness is GPTQ's calibration order, which the library reshuffles on every call. Turning the shuffle off makes each model's weights byte-identical across re-quantizations (16 of 16 models) but does not detectably reduce the variance *between* models (ratio 1.07, interval 0.75–1.55): "Each model's weights become reproducible, but the error still differs between models."
- Before quantization, neither the search's draw nor GPU nondeterminism detectably dominates, except on HellaSwag/Adam (singled out post hoc), where the search's draw dominates.
- **The target effect is not detected.** The Muon-vs-Adam difference in quantization loss, pooled by inverse variance, is 0.00 ± 0.07 points (95%); no task is significant (smallest Welch p = 0.06, uncorrected). So ρ ≤ 0.13 for the pooled effect and ρ ≤ 1.2 for every task.
- **Null pairs.** Across 13,920 ordered pairs of replicates from identical code, an apparent gain of ≥ 0.5 points occurs 1.8% of the time before quantization and 21.6% after; a full point appears 9.2% of the time, and the 95th percentile of the spurious gain is 1.31 points.

**The proxy does not track the metric (Section 4.1).** Validation loss, which the search minimises, should correlate negatively with accuracy. Pooled within condition it is r = +0.08 (permutation p = 0.11), ranging from −0.64 on MMLU to +0.62 on HellaSwag. After Holm correction it is significantly the wrong way on 2 tasks and the right way on 1. Partialling out λ leaves the split intact. Picking the replicate with the lowest validation loss gives a median accuracy rank of 19.5 of 30 — "no better than chance, and if anything worse".

**Accept rules raced on real runs (Section 5).** The incumbent is 5 runs from a condition's pool; a candidate (up to 8 runs) is drawn from the same pool (true null) or the pool shifted by Δσ. 60,000 replays per cell, α = 0.05, oracle σ unless stated.

| Accept rule | False accept (null) | Power @0.5σ | Power @1σ |
|---|---|---|---|
| Best-of-1 (one run vs incumbent mean) | 0.458 | 0.672 | 0.833 |
| Fixed-sample Welch, k = 5 | 0.046 | 0.180 | 0.422 |
| Naive sequential peeking (Welch after every run) | 0.114 | 0.319 | 0.594 |
| E-process, plug-in incumbent mean | 0.038 | 0.181 | 0.487 |
| E-process, information clock | 0.002 | 0.019 | 0.108 |

- Best-of-1's apparent power "is not power at all, since a rule that accepts nearly half of everything will of course accept most true effects."
- **The plug-in e-process is not anytime-valid.** Applying Robbins' normal mixture to the candidate's runs minus the incumbent's 5-run mean treats that mean as known. Its error is shared by every term, so variance grows like t + t²/m rather than t. False-accept is 3.8% at 8 runs but 14.9% at 32 and 28.0% at 128, tending to ½.
- **The fix** runs the mixture on the information clock I_t = tm/(m + t), under which the score is Brownian motion and Ville's inequality applies: false-accept 0.2%, 0.3%, 0.4% at 8, 32 and 128 runs. Its evidence is capped because I_t < m.
- **The price.** At 0.5σ the valid gate's power (0.019) is below α itself. The best one-sided half-normal mixture tried (τ = 2) reaches only 0.058. The authors' conclusion: a loop that knows its horizon should use a fixed-sample test; the e-process "earns its place only when the stopping time genuinely cannot be fixed in advance".

**σ must be measured (Section 5.1).** Estimating σ from 3 calibration runs inflates the false-accept rate in 11 of 16 conditions; 4 runs in 7; reusing the incumbent's own five runs in 5 (worst 9.2%). The smallest budget with no detectable inflation is 9 runs (8 on the post-quantization metric). Five-run SDs landed between 0.48 and 1.52 times the n = 30 value, which is what Gaussian sampling predicts.

**A failure in their own paper (Section 6).** The earlier preprint's headline compares the maximum of five search replicates with a single baseline run, claiming gains of 0.3–2.4 points on all 8 benchmarks. Recomputed from the same table's means, the claim holds on 3 of 8 (mean −0.70; +0.24 points outside MMLU, whose mean is dragged down by collapsed replicates). The max-minus-mean gap outside MMLU (0.73 points) is about what best-of-five selection alone would produce (1.16σ ≈ 0.64 points). The max column was added at revision "in answer to a reviewer asking for better statistics".

## 3. Impact — potential & realized

**Realized (measured in the paper).**
- A published noise floor for one modern compression pipeline: quantization makes the reported metric ~3.8× noisier (median), so a replicate budget sized from the trained model is about 15× too small.
- A measured null for the pipeline's own research question (ρ ≤ 0.13 pooled).
- Replayed error rates for five accept rules on real runs, and a demonstration that the plug-in e-process loses validity as the loop runs longer.

**Recommendations (the paper's Section 7).**
1. Re-execute before you search, and measure the noise of the artifact you score, after every post-processing step. If the gate needs σ, 9 calibration runs (8 post-quantization) showed no detectable inflation.
2. Choose where to search using that floor; raise the target, raise the budget, or pick a different benchmark.
3. Gate with a test whose guarantee matches how the loop stops: fixed-sample Welch if the horizon is fixed, never peek; information-clock e-process otherwise, and expect it to confirm only large effects.
4. Never gate on a proxy you have not correlated with the reported metric.
5. Report the statistic you gated on; if you accept on maxima, report maxima for the incumbent too.

**Limits (stated by the authors).** One pipeline, one model family, one 3B student, one quantizer, one GPU type, one frozen dataset, 8 benchmarks; the numbers "should not be transplanted". They did not measure autoresearch's own σ. The race treats proposals as independent, whereas a real agent conditions on accepted history; composing the per-decision gate with online FDR over the stream is named as the next step.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — The experimentation-platform playbook, ported to AI agents with real replicate data

Nothing here is new statistics: peeking inflation, the winner's curse of best-of-k, and plug-in variance breaking a mixture boundary are all known. What is new and useful is the measurement — 480 real re-executions, a decomposition that pins most of the noise on an unseeded quantizer, and a race of accept rules on that data — plus the framing: an autonomous loop is an A/B-testing platform with no analyst watching, so it needs the same guardrails. The finding that the "obvious" anytime-valid gate is invalid (because the incumbent's mean is estimated) is the kind of subtle bug experimentation teams hit when they bolt sequential tests onto a fixed control, and it is good to see it quantified. The self-critique in Section 6 is unusually honest and makes the paper memorable.

For data scientists the transferable lessons are: measure A/A variance on the metric you actually ship, don't size from an upstream proxy, and match the test to the stopping rule. Expect agentic-research tooling (and internal "autoscience" platforms) to add replicate budgets and fixed-sample gates. The weak spot is generality: one pipeline whose training barely moves accuracy is close to a worst case for ρ, and other loops may chase larger effects.

### Similar / related work

- [**How Much of a Retrieval Gain Is Noise?**](2026-12-09-arxiv-how-much-retrieval-gain-is-noise.md) (in this bank) — the same "re-run it and see the variance" argument for retrieval benchmarks.
- [**Autoscience: How We Built Agent-Driven ML Exploration at Faire**](2026-09-17-faire-autoscience-agent-driven-ml-exploration.md) (in this bank) — a production agent-driven experimentation loop of exactly the kind whose accept rule this paper scrutinises.
- [**When the Winner's Curse Protects: Exact Update Audits After LLM Model Selection**](2026-12-01-arxiv-winners-curse-protects-llm-update-audits.md) (in this bank) — selection effects when picking the best of several LLM candidates.
- [**Deep reinforcement learning at the edge of the statistical precipice**](https://arxiv.org/abs/2108.13264) — Agarwal et al. (NeurIPS 2021), cited by the paper; the RL-benchmark version of "report distributions, not single runs".

### Jargon buster

- **Accept rule** — The decision an automated loop uses to keep or discard a proposed change, e.g. "keep it if the score went up".
- **ρ (effect-to-noise ratio)** — The typical true effect of a change divided by the standard deviation you get by simply re-running the same code. Below about 1, one run can't tell a real gain from luck.
- **Peeking** — Checking a fixed-sample significance test after every new run and stopping as soon as it crosses the threshold. It gives noise many chances to cross, inflating false positives.
- **E-process / information clock** — An evidence score valid at any stopping time. The "information clock" rescales time to account for the incumbent's mean being estimated from only m runs, which restores validity.
- **GPTQ calibration order** — GPTQ quantizes weights using a small calibration set; the library shuffles that set's order on each call, so quantizing the same model twice gives slightly different weights and scores.
