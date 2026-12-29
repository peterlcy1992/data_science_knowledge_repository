---
id: meta-clean-runs-wrong-scores-eval-validation-agent
title: "Clean Runs, Wrong Scores: How We Validate Eval Runs at Scale"
source: "Analytics at Meta (Medium)"
url: "https://medium.com/meta-analytics/clean-runs-wrong-scores-how-we-validate-eval-runs-at-scale-6c02d22be94e"
published: "2026-12-15"
added: "2026-12-29"
category: llm-genai
tags: [llm-evaluation, data-quality, eval-validity, benchmark-contamination, agents, human-in-the-loop, monitoring, meta]
novelty: 4
sourced_via: "full-text fetch"
---

# Clean Runs, Wrong Scores: How We Validate Eval Runs at Scale

**Source:** [Analytics at Meta (Medium)](https://medium.com/meta-analytics/clean-runs-wrong-scores-how-we-validate-eval-runs-at-scale-6c02d22be94e) · Published 2026-12-15 · Added 2026-12-29
**Category:** LLMs & Generative AI · **Tags:** `llm-evaluation`, `data-quality`, `eval-validity`, `benchmark-contamination`, `agents`, `human-in-the-loop`, `monitoring`, `meta`

## TL;DR

An AI evaluation can finish without an error and still report a score that means nothing. Meta runs an agent that inspects thousands of evaluation runs a day and files a verdict beside each score. In one week of October 2026, about two in five of the scores it inspected could not be used as reported. The post explains what the agent does, what is left to ordinary code, and what the team still cannot measure.

## 1. Business context

- **The stakes.** Evaluation scores feed model comparisons, training decisions and launch reviews at Meta.
- **The blind spot.** A job reports a score when it finishes. Nothing in the job says whether the score measured what it was meant to.
- **Two examples**
    - *The model found the answer key.* A run on a financial question set scored 74.4%, above the 60–66% expected of frontier models. In 47 of 399 attempts the model had seen the published answers. Counting all of those as wrong gives 62.9%, which the authors call a lower bound.
    - *The grader was wrong.* Four criteria in an instruction-following rubric contradicted their own prompts, so correct answers failed.
- **Volume.** Thousands of runs a day is too many for people. The agent takes 30 to 60 minutes per run, and the team estimates a person would need three to four times as long.

## 2. Technical details

**Six questions for every score**

1. Did it launch the way the evaluation specifies?
2. Did it finish without errors?
3. Were the answers graded correctly?
4. Was the score computed correctly?
5. Did the model cheat or otherwise misbehave?
6. Did a limit on turns, length or time get in the way?

**Who does what**

| Code | Agent | People |
|---|---|---|
| Picks the runs, counts errors, turns error rates into verdicts, publishes | Reads the model's steps, checks the grading, decides whether a finding matters | Act on reports, fix evaluations, change the agent's instructions |

**Verdict thresholds in code.** Under 3% errors is valid, 3–5% is valid with a note, and 5% or more is escalated. A wrong launch setup or a partial run means "run again".

**Setup choices**

- *One run per session.* Mixing several evaluations in one session confused the agent.
- *A short document per evaluation* records what it measures, the score range to expect and how it is known to fail. The expected range is what flagged the 74% score.
- *Fixed reasons.* Free-form tags multiplied until they could not be counted, so every verdict now takes a reason from a set list.

**Improving it without a known right answer.** The team re-inspects a small share of runs, starts its reviews with the most common causes of escalation, and replays about 200 recent checks before changing the checker.

## 3. Impact — potential & realized

**Realized**

- About two in five inspected scores could not be used as reported, out of tens of thousands in one October week.
- About a quarter of escalations were raised by the agent when the error count alone would have said "valid". Wrong grading was the most common reason.
- When the same run was inspected twice, about one pair in nine got different verdicts.
- More than 95% of checks start without anyone asking.

**Potential.** The split between code for counting and an agent for reading could apply to any pipeline that publishes numbers people act on.

**Limits stated by the authors**

- People have never checked a random sample of reports, so the team cannot say how many problems are missed on runs marked valid.
- When the team compared agent versions before an upgrade, 40 verdicts each was enough to choose a direction but not to measure accuracy.
- Some disagreements have no single right answer.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — data-quality monitoring for AI scores, with an uncomfortable base rate

**Why it scores a 4.** Checks on data pipelines are routine. Checks on whether an *evaluation* measured the right thing are not, and few companies publish how often theirs fail.

**Read "two in five" carefully.** It covers scores reported inside Meta in one week, and the verdicts include runs that only need repeating because they were partial or misconfigured. It is the agent's own verdict, and nobody has audited that verdict against a random sample. It is a warning sign, not an estimate of how many published benchmark scores are wrong.

**The cheapest idea is the best one.** Writing down the expected score range before the run caught the leaked answers. A result that is too good deserves the same suspicion as one that is too bad. Most dashboards only alert on drops.

**What I would add.** A small random sample of "valid" reports, checked by people every week. Without it, the team can see false alarms but not misses. Thirty a week would start to put a bound on the miss rate.

**What to do on Monday.** For each evaluation you run regularly, write one page: what it measures, the range you expect, and how it has failed before. Then set an alert on both ends of the range.

### Similar / related work

- [**Deterministic by Design: Building and Evaluating a Production Conversational Travel Agent**](2026-12-28-arxiv-deterministic-by-design-production-travel-agent.md) (in this bank) — another candid list of times the measurement, not the model, was wrong
- [**Lessons from 12 Evals: Where They Break and What to Measure Instead**](2026-11-27-eugeneyan-lessons-from-12-evals-public-evals.md) (in this bank) — common ways public evaluations mislead
- [**Building an internal data science agent at Pinterest**](2026-12-28-pinterest-dash-internal-data-science-agent.md) (in this bank) — an analytics agent whose own accuracy figure needs this kind of scrutiny

### Jargon buster

- **Eval (evaluation)** — A test set plus a scoring method used to measure an AI model.
- **Trajectory** — The full record of the steps a model took, such as searches, page reads and answers.
- **Contamination** — When a model has access to the test's answers, so its score overstates its ability.
- **Rubric** — The written criteria a grader uses.
- **Human on the loop** — People supervise and improve an automatic process without approving each output.
