---
id: netflix-nine-hours-to-one-ml-on-catalog
title: "From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog"
source: "Netflix Tech Blog"
url: "https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4"
published: "2026-12-28"
added: "2026-12-29"
category: ml-infra-serving
tags: [ml-platform, latency, caching, orchestration, metaflow, maestro, ray-data, media-ml, observability, netflix]
novelty: 3
sourced_via: "full-text fetch"
---

# From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog

**Source:** [Netflix Tech Blog](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4) · Published 2026-12-28 · Added 2026-12-29
**Category:** ML Infrastructure & Serving · **Tags:** `ml-platform`, `latency`, `caching`, `orchestration`, `metaflow`, `maestro`, `ray-data`, `media-ml`, `observability`, `netflix`

## TL;DR

Netflix runs machine learning over every title to suggest artwork, clips and tags. For a typical episode this took a median of nine hours. Before touching a model, the team measured where the time went: only 39% was computing, and the rest was waiting. A platform rebuilt around avoiding waits cut the median to about one hour with the same models. The slowest runs went from nearly 25 hours to 1 hour 18 minutes.

## 1. Business context

- **The deadline.** Marketing, publicity and localization teams wait for these suggestions. If a designer has already picked a frame by hand, the model's candidates are worthless, however good they are.
- **The tail.** One run in twenty took more than a day, so teams had to plan around the uncertainty.
- **The trap.** Every test needed a production deployment, so changes were rare and risky. The pipeline could not be made faster because it could not be changed safely.

## 2. Technical details

**The measurement that set the plan.** The median run spent 3 hours 35 minutes computing out of 9 hours 10 minutes. Making the models twice as fast would have saved less than 2 hours.

**What they changed**

| Idea | How it works |
|---|---|
| Keep the graphics processors busy | Models run together in a few steps instead of a long chain of jobs, with frames streamed through (Ray Data) |
| Skip repeated work | Results are looked up by algorithm, video version and code version, in a cheap step before any graphics processor is requested |
| Share building blocks | Shot detection and image embeddings are computed once and reused by several pipelines |
| Combine bursts of requests | At most one run in progress and one waiting per season. A new request replaces the waiting one only if it covers everything in it and more |
| Always answer | Every request ends as succeeded, failed or cancelled |
| Safe testing | Every proposed code change gets its own full copy of the platform |

**A failure along the way.** The first version ran out of memory at around 50,000 frames, because prepared images piled up in front of the model. Moving that preparation inside the model step kept memory flat.

**Stack.** A FastAPI gateway, Netflix's Conductor and Maestro for orchestration, and Metaflow for the steps.

## 3. Impact — potential & realized

**Realized (45–60 minute episodes, same models, both platforms compared over the same period)**

- Typical turnaround about 9 times faster, and the slowest runs about 19 times faster.
- Computing itself became about 4 times faster.
- Of the roughly 8 hours saved on a typical run, about two thirds was waiting.
- A later rewrite of the artwork pipeline brought the median to about 20 minutes and shipped in two days. The team says a similar change used to take weeks and touch eight repositories.

**Potential.** The team argues the same checks apply to any long-running pipeline over large media. More than a dozen other pipelines already run on the platform.

**What the post does not report.** It gives no cost or processor-hour savings, no cache hit rates, and no evidence on whether faster candidates were used more by designers.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — well-known engineering, justified by one very good measurement

**Why it scores a 3.** Caching, shared steps and test copies are standard. What stands out is the order of work: measure elapsed time against computing time first, then choose what to fix.

**The lesson for data scientists.** This is a metric-definition story. The old dashboards reported how long each *job* took, so the waiting between jobs was invisible. The number that mattered was the one the customer felt, from delivery to usable result.

**Where I would be careful**

- *This is a comparison of two systems, not an experiment.* The platforms ran over the same period on episodes of similar length, which is reasonable. The post does not say how runs were assigned to one or the other.
- *The outcome that matters is missing.* The case for speed was that late candidates go unused. The share of candidates used, before and after, would close the argument.

**What to do on Monday.** Pick your slowest recurring pipeline. Record two times for each run: from request to usable result, and total time spent computing. If computing is under half, leave the model alone.

### Similar / related work

- [**Halving the Time: How Uber Eats Rebuilt Its Search Pipeline**](2026-09-11-uber-eats-search-pipeline-latency-rebuild.md) (in this bank) — another speed gain from restructuring the pipeline
- [**In-House LLM Serving at Netflix**](2026-08-30-netflix-in-house-llm-serving.md) (in this bank) — the shared model-serving side at Netflix
- [**Evaluating Netflix Show Synopses with LLM-as-a-Judge**](2026-09-14-netflix-llm-judge-show-synopses.md) (in this bank) — quality checks for synopses, another kind of content this platform helps produce

### Jargon buster

- **Wall-clock time** — Elapsed time from start to finish, including waiting.
- **95th percentile (p95)** — The value that 95% of runs stay under, used to describe slow cases.
- **Cache** — A store of earlier results, reused instead of recomputed.
- **Embedding** — A list of numbers that represents an image or text so similar items can be compared.
- **Orchestration** — Software that decides which job runs when, and what happens if one fails.
