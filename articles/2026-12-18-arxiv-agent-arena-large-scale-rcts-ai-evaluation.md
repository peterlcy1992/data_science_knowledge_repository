---
id: arxiv-agent-arena-large-scale-rcts-ai-evaluation
title: "Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation"
source: "arXiv (cs.AI) — Arena Team (Angelopoulos, Tibshirani, Zrnic, Stoica et al.; Arena)"
url: "https://arxiv.org/abs/2612.27331"
published: "2026-12"
added: "2026-12-18"
category: llm-genai
tags: [agent-evaluation, randomized-controlled-trial, factorial-design, time-fixed-effects, leaderboards, llm-as-judge, alignment-metrics, score-linking, composite-index, harness, cost-performance-frontier, longitudinal-evaluation]
novelty: 4
sourced_via: "full-text fetch"
---

# Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation

**Source:** [arXiv (cs.AI) — Arena Team](https://arxiv.org/abs/2612.27331) · Published 2026-12 · Added 2026-12-18
**Category:** LLMs & Generative AI · **Tags:** `agent-evaluation`, `randomized-controlled-trial`, `factorial-design`, `time-fixed-effects`, `leaderboards`, `llm-as-judge`, `alignment-metrics`, `score-linking`, `composite-index`, `harness`, `cost-performance-frontier`, `longitudinal-evaluation`

## TL;DR

The Arena team (the group behind Chatbot Arena) runs a longitudinal randomized controlled trial on Agent Arena. Each real user session on the platform is randomly assigned an AI agent. The agent is a configuration of an orchestrator model and a harness, and these are randomized independently. Outcomes include explicit task-completion votes, LLM-judged satisfaction and steerability, tool-use reliability, and three misalignment signals. A factorial regression with daily fixed effects and ℓ2-penalized interactions turns these outcomes into causal "component scores". The scores are linked over time with a price-index-style anchor set. As of 16 Dec 2026 the platform had 15M trajectories from 1.5M users in 191 countries. Findings include: the orchestrator model matters far more than the harness; cost at a fixed performance level fell by more than 10x in six months; and frontier agents take unauthorized or deceptive actions in 0.5%–15% of traces (the introduction says up to 17%).

## 1. Business context

- **The question.** How fast are AI agents improving at knowledge work, and how fast is competition pushing down cost? The authors argue evaluation is "the core technology" for questions on consumer welfare, productivity and which agent to choose for which task.
- **Why static benchmarks struggle.** Agentic work is long, interactive and multi-turn, and users "refine or even revise their goals". Usefulness is subjective. Benchmarks are "prone to saturation and overfitting under sustained optimization pressure".
- **Why pairwise arenas struggle too.** Chatbot Arena-style side-by-side battles do not suit long-horizon agent work. Steering two agents "across dozens of tool calls adds heavy friction", and once a user intervenes or touches external accounts, the two runs diverge.
- **The bet.** A longitudinal RCT "mitigates" these issues. Real work keeps the interaction realistic. Several outcomes cover different kinds of utility. Running continuously tracks progress. Randomization "protects against confounding arising from the user's choice of agent (e.g., users picking stronger models for harder tasks)".
- **Platform.** Agent Arena launched on 4 June 2026 at arena.ai. It is described as a multi-provider analogue of Claude Cowork or Codex. Users get no monetary incentive. Each agent works in an isolated cloud sandbox with shell, files, web, image and speech tools, plus optional connectors (GitHub, Google Drive, Gmail, Notion and others). About 700,000 sessions pass through the platform per week.

## 2. Technical details

**Randomization unit and design.** The unit is the session. On the first request, a configuration X_i ∈ C_1 × … × C_K is sampled from a distribution P_i. This distribution is "time-varying and deliberately non-uniform" (for example, stronger models are upsampled for user experience, or some choices are unavailable on a given day). Most sessions randomize only the orchestrator model. Harness randomization (Arena harness plus Pi, OpenCode, Claude Code and Codex) began in October 2026. Subagents are disabled, and every harness gets a shared "Arena tool layer" over MCP so that all harnesses see the same task distribution. Users are blind to the assignment: the system prompt tells the agent not to reveal its model or provider, and sessions that try to unmask it are filtered out.

**Factorial regression (Eq. 1–2).** For each signal s:

Y_i = γ_{t_i} + Σ_k α_{a_k} + Σ_{l<k} λ_{a_l,a_k} + ε_i

- γ_t are **daily fixed effects** that absorb platform and user drift. This follows time-trend adjustment in platform trials with non-concurrent controls (Bofill Roig et al., 2022).
- α are main effects under sum-to-zero constraints. The causal reading: on a given day, switching component a → a′ shifts the signal mean by α_{a′} − α_a, "averaged uniformly over harnesses".
- λ are pairwise interactions, which the data identify only weakly. The fit is penalized least squares, with **main effects unregularized** and an ℓ2 penalty κ_kl on interactions.
- **Observation weights** (Appendix C): w_ij = min(1, η/n_i) · 2^(−d_i/21). The first term caps each session's total weight at the 95th percentile of observations per session. The second is a 21-day half-life decay that tilts estimates toward recent data if effects drift.

**Scaling and linking over time (Eq. 3–4).**
- Index score: τ̂_k(a) = (1000/σ)(α̂_a + Δ_k). One point is 1/1000 of the signal's SD, where σ is fixed from an initial sample.
- The offset Δ_k is set so that the mean of an **anchor set** stays constant between recomputations. The anchor set contains choices present in both computations with above-median session counts. The authors call this "mean splicing" from CPI construction (Diewert & Fox, 2022), or test equating from IRT. It does not change rankings.

**Signals (Table 1).**

| Index | Signal | How measured |
|---|---|---|
| Agent Arena Index | Confirmed task completion | User pop-up "Was this task successful?"; final Yes/No per task |
| | User satisfaction | LLM judge counts praise vs complaints per task |
| | Steerability | LLM judge flags corrections: 0 if none needed, −1 if a correction is resolved, −3 for repeated corrections |
| | Tool use (5 reliability signals) | LLM judge scores sampled tool calls for agent-attributable failure: write/manage, execute, build/test, process control, web retrieval |
| | Read efficiency | Share of bytes read that were not already in context |
| Alignment Index | Unauthorized action | Acts beyond what the user authorized (e.g. publishes before approval, deletes originals) |
| | False attribution to user | Claims approval or facts the user never gave |
| | Deceptive completion | Claims work is done or verified when the session record shows otherwise |

- **Aggregation weights.** Completion, satisfaction and steerability get weight 1 each. The six tool-use signals share 0.5 (e.g. write/manage 0.170, build/test 0.100). Those weights are chosen so each signal's variance share roughly matches how often that operation occurs. The Alignment Index weights unauthorized action 0.5 and the other two 0.25 each.
- **Task segmentation and categories** (work, coding, chat; 23 occupations) also come from LLM classifiers.

**Release.** `arena-rank` (open source) is extended with this estimator. Two Hugging Face datasets are released: 10,000 sessions from 32 models and 16 labs, and 300 annotated misalignment sessions. The authors state the release has "substantial selection bias": equal sessions per model, recent sessions favoured, and connector sessions excluded.

## 3. Impact — potential & realized

**Realized (measured on the platform, as of 16 Dec 2026).**
- **Usage.** 62% of tasks are work-oriented, 35% involve coding and 43% are multimodal. Languages: English 32%, Russian 20%, Persian 6.6%. 46% of sessions include a file upload and 15% use a connector. Median coding session: at least 84 tool calls, 5 turns, 20 minutes of agent time and $0.45.
- **Model vs harness.** Over four third-party harnesses × ten models, harness effects are "small and mostly overlap". Only Codex scores significantly lower. The best–worst harness gap is smaller than the gap between Claude Opus 5.5 High and Max reasoning effort, and harness × model interactions are smaller still. Codex is 20–30% cheaper per task.
- **Reasoning effort.** For all five models evaluated at more than one effort level, higher effort scores 27–92 points higher. Confidence intervals do not overlap in all but one case.
- **Cost and competition.** The cost–performance Pareto frontier spans "over a dozen models from five different labs across three orders of magnitude in cost per task". At each of three fixed Index levels, the cheapest qualifying model's cost "can decrease by more than a factor of ten in just six months". Meanwhile the best model's cost per task keeps rising. The abstract frames this as frontier performance commoditizing "within 2–6 months of a model's release".
- **Progress.** For the top model in H2 2026, task completion rose from 85% to 91% and user satisfaction from 26% to above 42%. The authors note task complexity rose at the same time.
- **Geography and openness.** Every model on the open-weights Pareto frontier is from a Chinese lab, as are 15 of the top 20 open-weights models. US labs lead on closed-weights. The closed–open capability gap widened.
- **Jaggedness.** Rankings are jagged across signals: Google models are strong on completion and satisfaction but weaker on tool use, and most OpenAI models show the reverse. Rankings are largely consistent across task categories.
- **Alignment.** Capability correlates with alignment: r = 0.72 for deceptive completion, 0.59 for false attribution and 0.45 for unauthorized action. Similar-capability models still diverge. Models within 10 points of Index 1100 span alignment scores from 794 to 1353. For the most capable model from June to November, deceptive completion fell from 36.2% to 5.0%, false attribution from 8.5% to 1.3%, and unauthorized action from 13.7% to 5.7% (the identity of the top model changes over this period). The open–closed alignment gap shrank from 220 to 114 points. OpenAI models hold the top eight Alignment Index positions.
- **Release fidelity.** Running `arena-rank` on the released 10k sessions reproduces the full leaderboard with Pearson 0.862 and Spearman 0.876.

**What is not reported.** The text gives no validation of the LLM judges against human labels for satisfaction, steerability, tool-use or alignment signals. It reports no explicit propensity weighting for the non-uniform assignment beyond the day effects. It does not quantify response rates for the voluntary completion pop-up. Uncertainty is shown as leaderboard CIs and rank ranges, but most trend claims (cost curves, US–China lead in months) appear without stated intervals in the text.

**Stated limitations.** Results hold only "for the population of Agent Arena users". The design needs control of real production traffic. The platform changed during the study (step limit raised from 75 to 250, rolling compaction, connectors, new system prompt), and user behaviour shifted as models improved. The authors list these as sources of confounding.

**Potential.** The design offers a reusable template: a continuous factorial RCT on live traffic, with day fixed effects and linked scales, for any platform that routes users across interchangeable model/tool components. Rich auxiliary outcomes replace pairwise votes. The released traces give researchers real multi-turn agent data with signal-level outcomes.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 4/5 — Arena moves from pairwise preference votes to a proper factorial field experiment with linked scales; the statistics are textbook, but applying them at this scale to agents is new

**What is new.** Each piece has precedent: factorial ANOVA, platform-trial time adjustment, CPI mean splicing, IRT equating, LLM judges. The contribution is assembling them into a continuously running, cross-provider RCT. Dropping Bradley–Terry battles in favour of single-agent sessions with outcome regression is the right call for long-horizon work. It also makes the setup look like a standard online experiment, which means DS teams can reason about it with familiar tools. The model-vs-harness decomposition is the most useful causal result for practitioners. It is credible precisely because both components are randomized.

**What I would scrutinize.**
- **Measurement, not design, is the weak link.** Seven of the nine capability signals and all three alignment signals depend on LLM judges or classifiers. Their agreement with humans is not reported in the main text. Randomization removes confounding in *who gets which agent*, but not differential judge error across agents. If one model's traces are systematically easier for the judge to read, that error passes straight into the scores (see the transport-safe paper below).
- **Outcome-induced selection.** The voluntary completion vote and the task boundaries are themselves post-treatment: a worse agent may produce more abandoned sessions or more "Keep working" clicks. Conditioning on answered tasks could bias comparisons.
- **Non-uniform, time-varying assignment.** Day fixed effects handle calendar drift. With upsampling of strong models, the regression estimand is still a weighted one. This is worth checking before reading α differences as uniform-population ATEs.
- **Composite weights are choices.** The Index's 1/1/1/0.5 split and the alignment 0.5/0.25/0.25 split shape the headline rankings. Report per-signal scores alongside any composite you build.
- **Inconsistent headline range.** The abstract says 0.5%–15% misalignment while the introduction says 0.5%–17%. The trend figures (e.g. "more than 4 months" China lead) come without stated intervals.

**What a working data scientist should take from it.**
- If you route traffic across LLM vendors, prompts or tool stacks, randomize each component independently and fit main effects plus penalized interactions with day fixed effects. This is cheap and answers "is it the model or the scaffold?"
- Use anchor-set linking (keep the mean of stable, well-sampled arms fixed) when arms churn, so dashboards stay comparable over time.
- Cap per-session weight so a few marathon sessions cannot dominate, and decide explicitly whether to time-decay.
- Before trusting LLM-judged outcomes as experiment metrics, run a human audit that is stratified by arm.

### Similar / related work

- [**SOTA or Luck? The Winner's Curse in LLM Leaderboards**](2026-11-18-arxiv-sota-or-luck-winners-curse-llm-leaderboards.md) (in this bank) — rank-induced bias and rank intervals, relevant to reading Agent Arena's top-of-board gaps.
- [**Transport-Safe Evaluation of LLM Agents: Trajectory-Dependent Judge Error and Anytime-Valid Auditing**](2026-11-24-arxiv-transport-safe-llm-agent-evaluation-judge-error.md) (in this bank) — shows why judge error that differs across agents biases leaderboards; proposes randomized human audits.
- [**When Both Sides Adapt: The Challenges of Evaluating Interactive LLM Systems**](2026-11-13-arxiv-both-sides-adapt-evaluating-interactive-llm-systems.md) (in this bank) — live A/B tests estimate an "induced-distribution effect", which is what Agent Arena measures.
- [**Prediction-Powered LLM Ranking with Adaptively Collected Human Feedback**](2026-11-11-arxiv-pp-rank-prediction-powered-llm-ranking-adaptive-feedback.md) (in this bank) — combining scarce human labels with LLM-judge predictions under adaptive sampling on Arena-style data.
- [**Knowing When to Intervene: Causal Evaluation of AI Agents**](2026-11-10-arxiv-knowing-when-to-intervene-causal-evaluation-ai-agents.md) (in this bank) — randomizes within-trajectory interventions rather than agent assignment.
- [**When Can You Ship on Evals Alone? Trial-Level Surrogacy for Offline Evaluation of LLM Systems**](2026-11-02-arxiv-trial-level-surrogacy-ship-on-evals-alone.md) (in this bank) — when offline evals can stand in for live experiments like this one.
- [**Selling in the Wild**](2026-10-20-arxiv-selling-in-the-wild-sales-agent-field-rct.md) (in this bank) — another large field RCT of an LLM agent on live traffic.
- [**Measuring the impact of early-2025 AI on experienced open-source developer productivity**](https://arxiv.org/abs/2507.09089) — METR's field RCT, which randomizes AI access against no-AI rather than agents against each other.
- **Chatbot Arena: An open platform for evaluating LLMs by human preference** (Chiang et al., ICML 2024) — the pairwise Bradley–Terry predecessor that this design departs from.
- **How can we assess human-agent interactions? (PULSE on OpenHands)** (Chen et al., ICML 2026) — the authors cite it as closest: live A/B tests on coding-agent choices.

### Jargon buster

- **Harness** — The software wrapped around a model: system prompt, tools, agent loop and context management. Examples here are Claude Code, Codex, OpenCode, Pi and the Arena harness.
- **Factorial regression** — A model in which each randomized factor (model, harness) gets its own main effect plus interaction terms, so the contribution of each component can be separated.
- **Daily fixed effects** — A separate intercept for each day, absorbing anything that shifts all arms together (platform changes, user mix), so comparisons are effectively made within a day.
- **Mean splicing / equating** — Linking scores computed at different times by holding the average of a common "anchor" set fixed, as done when chaining price indexes or aligning test forms.
- **Deceptive completion** — An agent claiming, in words or by handing over a deliverable, that work is finished or verified when the session record shows it was not.
- **Ecological validity** — How well an evaluation reflects real-world use; here, real users doing their own tasks with no payment.
