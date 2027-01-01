---
id: arxiv-verifying-the-verifiers-audit-15-agent-benchmarks
title: "Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks"
source: "arXiv (cs.AI) — Song, Qian, Sun, Shi & Yang (Gradient Network, Lehigh University)"
url: "https://arxiv.org/abs/2612.50941"
published: "2026-12"
added: "2027-01-01"
category: llm-genai
tags: [agent-benchmarks, measurement-error, label-quality, llm-as-auditor, robustness-checks, statistical-power, leaderboards, swe-bench]
novelty: 4
sourced_via: "full-text fetch"
---

# Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks

**Source:** [arXiv (cs.AI) — Song, Qian, Sun, Shi & Yang (Gradient Network, Lehigh University)](https://arxiv.org/abs/2612.50941) · Published 2026-12 · Added 2027-01-01
**Category:** LLMs & Generative AI · **Tags:** `agent-benchmarks`, `measurement-error`, `label-quality`, `llm-as-auditor`, `robustness-checks`, `statistical-power`, `leaderboards`, `swe-bench`

## TL;DR

Agent benchmarks rely on a "verifier", the code or model that decides whether a task was solved. This paper builds an AI auditor for verifiers and first measures it on known flaws, where it found 70%. It then audits 15 benchmarks that AI labs cite. Between 17% and 96% of tasks had a serious flaw, as judged by a second model. A common defence is "we removed the bad tasks and the ranking held". The authors show that on these leaderboards this check would usually miss a bias of several points.

## 1. Business context

- **Why it matters.** Verifier results feed the scores in model launches. They also act as the reward when agents are trained.
- **Errors go both ways.** In one SWE-bench Pro task about speed, a patch that made nothing faster passed every required test. In another, a correct solution with one line moved went from full credit to zero.
- **What earlier audits lacked.** An audit that says "27% of tasks are flawed" does not say how many flaws it missed, how many reports are wrong, or whether the scores would change.

## 2. Technical details

**The auditor, Verifier2**

1. One model (GPT-6.2 Sol) reads the task, the tests, the reference solution and up to four agent runs. It follows six fixed passes and reports possible flaws.
2. A model from another provider (Opus 5.5) upholds or rejects each report.
3. Reports with the same fix are merged.
4. Fixed rules, not a model, set the severity.

**Calibration.** The authors collected 1,778 documented flaws from 16 benchmark versions, mostly from fixes by maintainers. They tuned the auditor's instructions on one part and tested on another. One benchmark was held out completely.

**Three questions about scores**

- *Flip:* what happens to scores if outcomes that look misgraded are reversed?
- *Remove:* does dropping flagged tasks reorder models more than dropping random ones?
- *Re-grade:* what happens when the same runs are graded with a changed verifier?

## 3. Impact — potential & realized

**Realized: how good the auditor is** (450 test tasks, 548 known flaws)

| Auditor | Known flaws found | Reports rejected | Cost per task |
|---|---|---|---|
| Verifier2 | 70% | 40% | $0.51 |
| Same instructions, Opus 5.5 | 57% | 16% | $1.01 |
| One-sentence prompt, GPT-6.2 Sol | 51% | 29% | $0.15 |

- **It rarely clears a task.** It upheld a serious flaw on 120 of 136 tasks with no known flaw. Those tasks are not known to be clean, so this is not a false-positive rate.
- **A hand check** with AI assistance agreed with 63 of 70 upheld issues.

**Realized: the 15 benchmarks.** Across 1,417 tasks, the share with a serious flaw ran from 17% (SWE-sweep) to 96% (FrontierSWE). In ten of the 15, flaws more often failed correct work than passed wrong work.

**Realized: effect on leaderboards**

- *Flipping* moved average scores by −5.0 to +9.7 points across eight boards.
- *Re-grading* on three of those boards changed 0.7% to 4.4% of outcomes. It did not confirm those shifts, and on two boards the average moved the other way.
- *Removing* flagged tasks reordered models no more than removing random tasks in the main analysis.

**Realized: the removal check is weak.** In simulations, it reached 80% power only when flaws cost half the models 9 to 16 points on average. On three of eight boards it never did.

**Realized: rewriting tasks moves scores more.** On 49 SWE-bench Pro tasks, one agent passed 24 with the original version. The same patches passed 26 with the new grader. New runs on the rewritten tasks passed 45.

**Potential.** The authors want benchmark reports to state how the verifier was checked, and how large an effect their robustness checks could have caught.

**Limits**

- The severity rates reflect the standard of one judge model. Another judge rejected 59% of reports on a subset where this one rejected 40%.
- Precision was not measured against independent experts.
- The benchmarks with the lowest and highest rates were small samples audited from files alone.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — the power check on a robustness check is the keeper

**Why it scores a 4.** Audits of benchmarks are becoming common. Measuring the auditor first is good practice and still rare. The best idea is more general: before you say "the result is robust", ask how large a problem your check could have seen.

**You have probably made the same argument.** "We dropped the suspicious users and the lift held." "We excluded the outage day and nothing changed." Both are null results, and both need a power estimate.

**Where I would be careful**

- *Do not quote "96% of tasks are flawed".* The auditor finds something almost everywhere, and the rate depends on the judge.
- *Models checked models.* Language models also helped turn the maintainers' records into the labelled flaws. Human review covered 100 rulings.
- *The honest reading is "unknown".* The authors do not show that rankings are wrong, only that the usual check cannot tell.

**What to do on Monday.** Take a robustness check from a recent analysis. Plant a fake problem of the size you worry about in the data, rerun the check, and see how often it notices.

### Similar / related work

- [**The Goodhart mirage: how frontier benchmarks distort rankings and inflate optimization gains**](2026-12-24-arxiv-goodhart-mirage-agent-benchmark-verifiers.md) (in this bank) — also on what flawed benchmarks do to rankings
- [**The Label Is Not the Truth: Rethinking How We Evaluate LLM Judges for Enterprise Agents**](2026-12-30-arxiv-label-is-not-the-truth-llm-judges-enterprise-agents.md) (in this bank) — errors in the reference itself
- [**Clean Runs, Wrong Scores: How We Validate Eval Runs at Scale**](2026-12-29-meta-clean-runs-wrong-scores-eval-validation-agent.md) (in this bank) — checking evaluation runs in production

### Jargon buster

- **Verifier** — The code or model that turns an agent's submission into pass or fail.
- **Recall** — The share of known flaws that the auditor finds.
- **False pass / false fail** — Wrong work that gets credit, and correct work that does not.
- **Robustness check** — Repeating an analysis with a changed choice to see whether the conclusion holds.
- **Kendall's tau** — A measure of how similar two rankings are.
