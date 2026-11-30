---
id: arxiv-active-preference-collection-llm-prompt-routing
title: "Policy Learning via Active Preference Collection with Applications to AI Prompt Routing"
source: "Roy et al. (arXiv cs.LG)"
url: "https://arxiv.org/abs/2611.37600"
published: "2026-11"
added: "2026-11-30"
category: llm-genai
tags: [prompt-routing, pairwise-preferences, bradley-terry, best-arm-identification, adaptive-design, active-learning, policy-learning, debiasing, minimax-regret, llm-evaluation, chatbot-arena]
novelty: 3
sourced_via: "full-text fetch"
---

# Policy Learning via Active Preference Collection with Applications to AI Prompt Routing

**Source:** [Roy et al. (arXiv cs.LG)](https://arxiv.org/abs/2611.37600) · Published 2026-11 · Added 2026-11-30
**Category:** LLMs & Generative AI · **Tags:** `prompt-routing`, `pairwise-preferences`, `bradley-terry`, `best-arm-identification`, `adaptive-design`, `active-learning`, `policy-learning`, `debiasing`, `minimax-regret`, `llm-evaluation`, `chatbot-arena`

## TL;DR

Given a fixed budget of pairwise human or LLM-judge comparisons, which model pairs should you compare on which prompts so you can learn a per-prompt routing policy? The authors sample each pair in proportion to its estimated Bernoulli variance m(1−m), so close matchups get more comparisons. They then learn the policy from a bias-corrected value estimate built on a Bradley–Terry projection that holds up under misspecification. They prove matching minimax lower and upper bounds of order T^(−1/2) on simple regret. In simulations and on MT-Bench and Chatbot Arena, adaptive sampling beats uniform sampling. On a five-model LMArena subset neither strategy beats chance by much.

## 1. Business context

No single LLM is best on every task, and Hugging Face hosts over 1.5 million models. **Prompt routing** sends each prompt to the model expected to do best on it. Learning a router needs evaluations, and for open-ended tasks the standard is pairwise preference: two models answer the same prompt and a human or LLM judge picks one, as in Chatbot Arena.

Preference labels are costly. With many models, comparing every pair on many prompts is infeasible. The question is how to spend a limited comparison budget so the decision-maker can identify the best model for each task. The setting is **fixed-budget**: the goal is a good policy at the end, not reward accumulated during the experiment. Feedback is binary pairwise outcomes, not numerical rewards. The design does not assume fully interactive online decisions, so it can also run in batches.

## 2. Technical details

**Setup.** Contexts X_t (prompts, or prompt categories) arrive i.i.d. At each of T rounds the experimenter picks a pair (a_t, b_t) and observes Y_t = 1 if a_t is preferred. Latent scores θ^a(x) are framed as potential outcomes (Neyman–Rubin), with a reference arm fixed at 0. The policy's value is the expected latent score of the arm it picks; regret is the gap to the best policy in a class Π.

**Robust target under misspecification.** Intransitive preferences (Condorcet cycles) break the Bradley–Terry–Luce (BTL) model. So θ*(x) is defined as the pointwise KL projection of the true pairwise probabilities m^{ab}(x) onto the BTL family. It is computed by solving a weighted estimating equation U(θ, m, x) = 0. A unique solution needs a strongly connected comparison graph, which a short uniform warm-up ensures.

**Sampling rule.** After warm-up, sample pair (a,b) with probability w ∝ v̂^{ab}(x) = m̂^{ab}(x)(1 − m̂^{ab}(x)), with m̂ clipped to [δ, 1−δ]. A pair with m = 0.9 is easy to tell apart and gets few comparisons; a pair near 0.5 gets more.

**Bias-corrected policy value.** The plug-in value from projected BTL scores can be biased under misspecification. The authors add a first-order influence-function correction (using the form derived by Li & Li, 2025). It is an inverse-probability-weighted residual 1{pair sampled}/ŵ · (Y − m̂), mapped through the Jacobians of U, giving debiased pseudo-outcomes Γ̂_t. The policy maximizes the average Γ̂. That is a closed-form argmax per context for discrete contexts, or a softmax policy class (linear, trees, neural nets) fitted by gradient methods for continuous ones.

**Theory.** Assumptions: (A1) unconfoundedness of pair selection given history and context; (A2) positivity, with m bounded in [δ, 1−δ]; (A3) the estimator of m converges in mean-squared error at rate o(t^(−1/2)), a "semiparametric" rate that allows kernel, SVM or neural estimators slower than parametric.
- **Theorem 1:** for any algorithm, minimax expected simple regret ≥ c·√(d_N(Π)/T) times a variance term, where d_N is the Natarajan dimension of the policy class. The variance term includes Σ v^{ab}(X).
- **Theorem 2:** the proposed procedure's regret is bounded by an expression of the same order in T, written with the entropy integral κ(Π), plus o(1). The authors state that it matches the lower bound "up to the dominating term" and up to log factors.

**Simulation design.** Four scenarios: S1 (K=5, discrete context), S2 (K=5, 2-D context, adapted from Li & Li), S3 (S2 with a sinusoidal arm), S4 (K=3, misspecified BTL), plus continuous-context variants CS2–CS4. 100 trajectories of T=1,000 rounds, with a uniform warm-up of 100 rounds. Two estimators: per-pair logistic regression plus projection, and a joint L2-regularised BTL MLE. Baseline samplers: uniform, MaxEnt, MaxIntP and Double Thompson Sampling (DTS). Code is public on GitHub.

**Real-data design.** These datasets are static, so the authors simulate adaptive collection by replay. Split 75/25. At each round, draw a training context, select a pair, and record a matching logged comparison if one exists; otherwise redraw the context. Metric: **alignment accuracy**, the share of held-out comparisons whose winner the learned soft policy ranks higher. θ is estimated with the joint BTL model because some pairs have no comparisons.

## 3. Impact — potential & realized

**Simulations (from regret plots; no numeric tables in the text):**
- With the same estimator, adaptive sampling "often performs substantially better" than uniform. The gain is largest with the pairwise-logistic estimator, with "a substantial reduction in regret in all scenarios". With the joint BTL MLE it is more modest in discrete settings and larger in continuous ones.
- DTS, MaxEnt and MaxIntP "consistently underperform" in the discrete BTL settings, sometimes worse than uniform. The authors read this as heuristics built for cumulative regret not transferring to fixed-budget contextual best-arm identification.
- Under severe misspecification (S4), the gap between estimators largely disappears, but "misspecification diminishes the advantage of one estimator over another, but does not eliminate the advantage of adaptive sampling over uniform sampling within a fixed estimator."

**LLM benchmarks:**
- **MT-Bench** (80 questions in 8 categories as one-hot covariates; 6 models; 3,355 human and 2,400 GPT-4-judge comparisons; reported split 3,281 train / 1,094 test; T=100): adaptive sampling reaches alignment accuracy "approaching 80%". Uniform is "only marginally better than random guessing". Train and test accuracies are close. gpt-4 and gpt-3.5-turbo tend to lead across categories; llama-13b trails alpaca-13b except in Roleplay.
- **Chatbot Arena** (~33,000 crowdsourced comparisons; categories inferred by a TF-IDF SVM trained on MT-Bench prompts; 24,750 / 8,250 split): again a "substantial improvement" over uniform. GPT models do not consistently dominate here; claude-v1 scores highest for Roleplay. The authors raise "the possibility of a self-enhancement bias" in the GPT-4-judged MT-Bench results, while noting dataset differences may also contribute.
- **LMArena-140K subset** (top 5 models by data volume: claude-opus-4, gemini-2.5, mistral-medium, qwen3-235b, o3; 3,325 comparisons; T=300): adaptive and uniform perform similarly, neither substantially above chance. The authors suggest frontier models are near saturation and broad categories are too coarse. Under extreme uncertainty, the variance-proportional allocation approaches uniform by design.

**Potential (authors' future work):** account for comparisons already collected per pair in finite samples, and eliminate clearly suboptimal arms rather than only down-weighting them.

---

## Claude's Take

> Opinion, not the source's claims.

### Novelty: 3/5 — A clean statistical treatment of a real evaluation-budget problem; the method is a natural extension of known adaptive policy-learning designs

The ingredients are familiar: variance-proportional (Neyman-style) allocation, an AIPW-style debiased value for policy learning, and Natarajan-dimension minimax bounds. All follow the Kato et al. adaptive-design-for-policy-learning template. The authors' stated differences are binary pairwise feedback, a KL-projected BTL target that stays defined when preferences are intransitive, and semiparametric rates. That is a solid, publishable extension rather than a new paradigm. For data scientists, the useful lesson is the framing: router training is a **fixed-budget experimental design** problem, and bandit heuristics tuned for cumulative regret can do worse than uniform sampling.

Read the empirical evidence carefully. The LLM results are replays of logged data with context rejection, not live adaptive collection. Replay favours whichever pairs happen to be densely logged. The metric is pairwise alignment accuracy on held-out logs, not routed-answer quality or cost. Results are shown as curves without variance across replay seeds. The MT-Bench gap (≈80% vs. near-chance after 100 rounds) is large for such a small budget, and uniform sampling being near chance at T=100 likely reflects how few comparisons each of 15 pairs × 8 categories receives. The honest LMArena null is the most useful data point: once frontier models are close, coarse categories carry little routing signal, whatever the sampling rule.

### Similar / related work

- [**Prediction-Powered LLM Ranking with Adaptively Collected Human Feedback**](2026-11-11-arxiv-pp-rank-prediction-powered-llm-ranking-adaptive-feedback.md) (in this bank). Also handles adaptively collected Arena-style preferences with inverse-propensity weighting, but targets valid Bradley–Terry confidence sets (adding LLM-judge predictions) rather than a per-context routing policy.
- [**Adaptive Experimentation Can Hide Model Error: Detection Limits and Falsification Budgets**](2026-11-13-arxiv-adaptive-experimentation-hides-model-error.md) (in this bank). A caution that adaptive designs concentrating samples where a working model fits can hide misspecification, which is relevant to a BTL-based sampler, though this paper's KL-projection target and S4 experiment address robustness of the policy.
- [**Adaptive experimental design for policy learning**](https://arxiv.org/abs/2401.03756). Kato et al., the closest design: adaptive allocation plus policy learning with minimax regret, using numerical rather than pairwise outcomes.
- [**RouteLLM: Learning to route LLMs with preference data**](https://arxiv.org/abs/2406.18665). Ong et al., the prompt-routing framework this paper cites as motivation; trains routers from existing preference data rather than designing its collection.
- [**Efficient inference for covariate-adjusted Bradley-Terry model with covariate shift**](https://arxiv.org/abs/2503.18256). Li & Li (2025), the source of the KL-projection target, the influence-function form used for the bias correction, and two simulation settings.

### Jargon buster

- **Prompt routing** — choosing, per prompt, which LLM should answer it.
- **Bradley–Terry–Luce (BTL)** — model where P(a beats b) = sigmoid(score_a − score_b); scores are only defined up to a constant.
- **Best-arm identification (fixed budget)** — spend a fixed number of trials to pick the best option at the end, rather than to earn reward along the way.
- **Simple regret** — how much worse the final chosen policy is than the best policy in its class.
- **KL projection** — the closest BTL model to the true preference probabilities in Kullback–Leibler divergence; a well-defined target even if BTL is wrong.
- **Influence-function bias correction** — adding a weighted residual term to a plug-in estimate so its first-order bias cancels (as in doubly robust / AIPW estimators).
- **Natarajan dimension** — a multi-class generalisation of VC dimension measuring how complex a policy class is.
- **Alignment accuracy** — share of held-out pairwise comparisons where the learned policy ranks the human- or judge-preferred model higher.
