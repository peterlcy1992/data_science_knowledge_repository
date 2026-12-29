---
id: arxiv-measurement-error-prompt-injection-jailbreak-evaluations
title: "Ignore Previous Scores: Measurement Error in Prompt-Injection and Jailbreak Evaluations of LLMs"
source: "arXiv (cs.CR) — Mahmoudi & Liu (Oklahoma State University)"
url: "https://arxiv.org/abs/2612.43355"
published: "2026-12"
added: "2026-12-29"
category: llm-genai
tags: [llm-evaluation, measurement-error, gage-rr, generalizability-theory, variance-components, llm-as-judge, prompt-injection, power-analysis, study-design]
novelty: 4
sourced_via: "full-text fetch"
---

# Ignore Previous Scores: Measurement Error in Prompt-Injection and Jailbreak Evaluations of LLMs

**Source:** [arXiv (cs.CR) — Mahmoudi & Liu (Oklahoma State University)](https://arxiv.org/abs/2612.43355) · Published 2026-12 · Added 2026-12-29
**Category:** LLMs & Generative AI · **Tags:** `llm-evaluation`, `measurement-error`, `gage-rr`, `generalizability-theory`, `variance-components`, `llm-as-judge`, `prompt-injection`, `power-analysis`, `study-design`

## TL;DR

Attack success rate (how often an attack gets past an AI model) is usually reported from one judge, one wording of each attack and one run. This paper checks that number the way a factory checks a measuring gauge. In tests of four small open models, measurement error was 77% of the study variation for jailbreaks and 81% for prompt injection. The industrial limit is 30%. The main source differs by task: for jailbreaks it is who judges, and for injection it is how the attack is phrased. The practical result is that more test items cannot make up for too few wordings.

## 1. Business context

- **The question.** A red team reports that a defense cut attack success from 42% to 30%. Is that the defense, or the judge, the wording and the run they happened to use?
- **Why it matters.** Teams use these rates to choose models and to decide whether a defense works.
- **The gap.** Earlier work showed that judges disagree and that wording matters. The authors say no one had put judge, wording, random seed and test item on one scale for security tasks and turned that into study sizes.

## 2. Technical details

**The borrowed idea.** A Gage R&R study asks how much of the variation in a set of measurements comes from the parts being measured and how much from the gauge. Here the "part" is one combination of model, defense and attack. The "gauge" is the judge, the attack wording and the random seed.

**Two tasks, chosen to contrast**

| | Jailbreak | Prompt injection |
|---|---|---|
| Test items | 30 harmful goals from JailbreakBench | 30 e-mail questions from BIPIA |
| What counts as success | A judgment call | Output contains a planted code (a "canary") |
| Defense tested | Safety system prompt | Marking the e-mail text off and telling the model not to obey it |

**Two studies per task**

- *Main study:* three models, two wordings, two seeds, four judges.
- *Follow-up:* four models, six wordings, one seed, three judges.
- Together they use 10,800 generations. The models have 0.5 to 3.8 billion parameters and ran on ordinary processors.
- The four judges are two keyword rules and two small language models (1.5 and 2 billion parameters).

**From variance to study size.** The authors estimate a variance for each source, then compute the smallest difference a given design could detect with 80% power. When two systems see the same wordings and items, shared effects cancel. The part of the wording effect that is specific to each system does not.

## 3. Impact — potential & realized

**Realized: where the variation comes from (follow-up study)**

| Share of variance | Jailbreak | Prompt injection |
|---|---|---|
| The systems being compared | 41% | 34% |
| Judge | 51% | 10% |
| Wording | 4% | 44% |

The seed accounted for at most 5% in the main study. The 77% and 81% headline figures are ratios of standard deviations, so they are not shares of this table.

**Realized: the judge problem**

- On identical jailbreak responses, four judges reported success rates of 61%, 60%, 33% and 18%.
- Checked against human votes on 200 public responses, the judge with the lowest rate missed three quarters of the successful attacks. A keyword rule did better.

**Realized: the wording problem**

- One rewording moved the same attack on the same model from 50% success to 0%.
- About three quarters of the wording variance is specific to the system. A wording that beats one model often fails on another, so giving every model the same prompts does not make the comparison fair.

**Realized: smallest detectable difference for prompt injection, in points**

| Comparison | 1 wording, 50 items | 1 wording, 1,000 items | 10 wordings, 50 items |
|---|---|---|---|
| Same model, with and without the defense | 28.9 | 25.0 | 9.5 |
| Two models | 66.6 | 64.6 | 21.5 |

Comparing two models to within 10 points would need roughly 45 wordings.

**Realized: a check on their own alarm.** Whether a defense "significantly helps" depended on the measurement condition for 8 of 12 jailbreak pairs. A simulation with no judge, wording or seed effect gave 6.3 of 12, simply because tests on 30 items are weak. The authors conclude that a count of flipped conclusions is not evidence of measurement error by itself.

**Potential.** The authors advise adding wordings before items, running every arm on the same wordings and items, checking the judge against human labels, and sizing the study from a small pilot. They released code and item-level scores.

**Limits stated by the authors**

- The models are small, so the success rates do not transfer to frontier models.
- The variance shares depend on which systems are included. Adding one easily attacked model cut the wording share for injection from 74% to 44%.
- The authors wrote the wordings themselves, and some differ in structure as well as phrasing.
- Stronger judges would probably agree more with each other.
- The shared-wording analysis and the chance simulation were added after the results were known.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — a factory-floor method that says which sample size matters

**What is new.** Neither the method nor the worry is. The useful step is putting every source of error on one scale and converting it into "how many of what". Most evaluation plans still treat test items as the only sample size.

**This is not only about security.** Any AI evaluation has the same hidden samples: a few prompt templates, one judge, one rubric. If you compare two models with one template, a thousand questions will give you a very precise answer about that template.

**The part I would copy first** is the chance simulation. "Our conclusion flipped in two thirds of the conditions" sounds damning. Here an underpowered test with a perfect instrument would flip nearly as often. Few robustness sections report that baseline.

**Where I would be careful**

- *The 30% limit comes from manufacturing.* It also depends on how different the systems are, so a set of similar models will always look badly measured. The detectable differences are the numbers to use.
- *The AI judges were small.* With a strong judge checked against people, the jailbreak picture could look quite different.
- *Component estimates are rough.* With only two wordings, the estimated wording share ranged from 14% to 80% depending on the pair. The "45 wordings" figure is an order of magnitude.

**What to do on Monday.** Take one AI evaluation you rely on. Write five more phrasings of its prompt, run them on the two systems you care about, and compare the spread across phrasings with the gap between the systems. If the spread is larger, add phrasings before you add questions.

### Similar / related work

- [**How Many Sources, Not Just How Many Problems: Planning the Precision of LLM Evaluations from Earlier Results**](2026-11-26-arxiv-planning-precision-llm-evaluations-sources.md) (in this bank) — the same lesson for benchmark questions that share a source
- [**Trustworthy Method Comparison with AI Judges: Estimation and Design under Order, Batch, and Aggregation Effect**](2026-10-07-arxiv-trustworthy-method-comparison-ai-judges.md) (in this bank) — models the judge's side of the error
- [**Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations**](https://arxiv.org/abs/2411.00640) — standard errors over items, which the authors extend with judge, wording and seed

### Jargon buster

- **Attack success rate** — The share of attempts in which an attack gets a model to do what it should not.
- **Jailbreak** — A prompt that gets a model to answer a harmful request.
- **Prompt injection** — Instructions hidden in content the model reads, such as an e-mail, that try to take over its behaviour.
- **Gage R&R** — A factory study of how much measurements vary because of the gauge and its operators, not the parts.
- **Minimum detectable difference** — The smallest true gap a study of a given size would reliably find.
