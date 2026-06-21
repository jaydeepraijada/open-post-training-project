# Glossary

Concise working definitions for terms used throughout this repository. Each term's full treatment (math, derivation, comparisons) lives in its own chapter or algorithm page — this page exists so you don't have to leave a chapter to look up an acronym. Terms are grouped by area; within each group they're roughly in the order a reader would meet them.

## Core Concepts

**Post-training** — Everything done to a model after pretraining: supervised fine-tuning, preference optimization, reinforcement learning, distillation, and related steps that shape a base model's behavior rather than its raw capability.

**Base model** — A model after pretraining only, before any post-training. Typically capable but not yet aligned to follow instructions, hold a conversation, or refuse appropriately.

**SFT (Supervised Fine-Tuning)** — Fine-tuning a base model on (prompt, response) pairs with a standard next-token-prediction loss. Usually the first post-training stage; teaches a model the *format* of instruction-following or conversation before any preference signal is introduced.

**Reference model / reference policy** — A frozen copy of a model (typically the SFT checkpoint) used as a baseline that the policy being trained is regularized against, usually via a KL-divergence penalty, to prevent it from drifting too far during RL or preference optimization.

**Policy** — In the RL framing of post-training, the language model itself: a distribution over next tokens (or full responses) given a prompt, which the training procedure is optimizing.

**Rollout** — A response (or sequence of responses, in multi-turn/agentic settings) sampled from the current policy during training, used to compute a reward and a gradient update.

## Reward & Preference Signals

**Reward model (RM)** — A model trained to score a (prompt, response) pair, typically fit on human or AI preference comparisons, and used as the optimization signal for RL-based post-training.

**Pairwise reward model** — A reward model trained on comparisons between two responses to the same prompt (which one is better), typically via a Bradley-Terry-style loss. The traditional RLHF setup.

**Pointwise reward model** — A reward model that scores a single response in isolation (e.g., on a 1–10 scale or multiple attributes) rather than via pairwise comparison.

**Listwise reward model** — A reward model trained on a ranking over more than two responses at once, rather than a single pairwise comparison.

**Process Reward Model (PRM)** — A reward model that scores intermediate steps of a reasoning chain, not just the final answer — used to give credit (or penalty) to individual reasoning steps.

**Outcome Reward Model (ORM)** — A reward model that scores only the final output of a reasoning chain (e.g., whether the final answer is correct), independent of the steps that produced it.

**Verifier / verifier model** — A model or program that checks whether a response is correct against an external, often automatic, criterion — e.g., executing generated code against test cases, or checking a math answer symbolically — rather than predicting a learned preference score.

**Judge model / LLM-as-judge** — An LLM used to evaluate or compare other models' outputs, either as part of training (generating preference labels, as in RLAIF) or evaluation (e.g., Arena-Hard-style benchmarks).

**Reward hacking** — When a policy finds a way to score highly under a reward model or verifier without actually satisfying the underlying intent the reward was meant to measure.

**Reward calibration** — Adjusting a reward model's outputs (e.g., normalizing scale, correcting systematic bias) so that reward values are comparable across prompts, response lengths, or training stages.

**Constitutional AI / RLAIF** — Reinforcement Learning from AI Feedback: replacing human preference labels with AI-generated critiques and comparisons, typically guided by a written set of principles ("constitution") rather than ad hoc prompting.

## RL & Preference-Optimization Algorithms

**RLHF (Reinforcement Learning from Human Feedback)** — The umbrella term for the SFT → reward model → RL-against-reward-model pipeline first applied to language models by Ziegler et al. (2019) and scaled by InstructGPT (2022).

**PPO (Proximal Policy Optimization)** — The on-policy RL algorithm traditionally used for the RL stage of RLHF; trains a policy and a separate value/critic network, with a clipped objective that limits how far each update can move the policy.

**PPO-PTX** — PPO with an added pretraining-data loss term (used in InstructGPT) to reduce performance regressions on standard NLP benchmarks during RLHF.

**DPO (Direct Preference Optimization)** — Reformulates the RLHF objective so the optimal policy under a Bradley-Terry preference model can be derived in closed form from a reference policy and reward, allowing preferences to be optimized directly with a classification-style loss — no separate reward model, no RL rollout loop.

**IPO (Identity Preference Optimization)** — A variant of DPO designed to avoid its tendency to overfit / push probabilities to extremes on near-deterministic preference data, by using a bounded objective instead of DPO's logistic loss.

**cDPO (Conservative DPO)** — A DPO variant that accounts for label noise in preference data by softening the loss, rather than assuming preference labels are always correct.

**ORPO (Odds-Ratio Preference Optimization)** — Combines SFT and preference alignment into a single training stage using an odds-ratio-based penalty term, removing the need for a separate reference model or preference-tuning stage.

**SimPO** — A reference-free preference-optimization method that uses length-normalized average log-probability of a sequence as an implicit reward, removing DPO's reference model entirely.

**KTO (Kahneman-Tversky Optimization)** — Optimizes from unpaired binary (desirable/undesirable) feedback rather than paired comparisons, motivated by prospect theory rather than the Bradley-Terry preference model.

**APO (Anchored Preference Optimization)** — A family of preference-optimization variants that explicitly control the direction/magnitude of probability shifts for chosen vs. rejected responses, addressing failure modes where both probabilities move in an unintended direction.

**Nash-MD** — A preference-optimization approach framed as finding a Nash equilibrium of a two-player preference game, rather than directly maximizing an estimated reward.

**Online DPO / Online Preference Optimization** — Variants of DPO where preference data (or labels) are generated from the current policy during training, rather than from a fixed, pre-collected offline preference dataset.

**RLVR (Reinforcement Learning from Verifiable Rewards)** — RL post-training where the reward comes from an automatic, verifiable check (e.g., code execution, math answer checking) rather than a learned reward model — central to the 2024–2025 reasoning-model wave.

**GRPO (Group Relative Policy Optimization)** — Introduced in DeepSeekMath (2024); removes PPO's learned critic/value network by sampling a group of completions per prompt and using their average reward as the baseline, reducing memory/compute cost relative to PPO while remaining effective for RLVR-style training.

**REINFORCE / REINFORCE variants** — The classical policy-gradient algorithm (and its variance-reduced variants), predating PPO, occasionally revisited as a simpler alternative once a learned critic is no longer required (as in GRPO-style setups).

**ReMax** — A REINFORCE-based RL algorithm for LLM fine-tuning that uses a greedy-decoding baseline instead of a learned value function, aiming for PPO-level performance with lower computational cost.

**RAFT (Reward rAnked FineTuning)** — A simpler alternative to full RL post-training: sample multiple completions, rank/filter them by reward, and fine-tune (via standard SFT loss) only on the best ones.

**SPIN (Self-Play Fine-Tuning)** — Iteratively fine-tunes a model by having it distinguish its own previous-round generations from real human-annotated data, framed as a self-play game.

**Self-Rewarding (language models)** — A training loop where the model being trained also acts as its own reward model (via LLM-as-judge), with both response quality and judging ability improving together across iterations.

## Reasoning-Training Concepts

**Process supervision** — Supervising or rewarding individual intermediate steps of a reasoning chain, not just the final answer.

**Outcome supervision** — Supervising or rewarding only the final answer/outcome of a reasoning chain.

**Chain-of-Thought (CoT)** — Generating intermediate reasoning steps before a final answer, whether elicited by prompting or trained explicitly via SFT/RL to do so by default.

**Test-time compute / inference scaling** — Improving output quality by spending more computation at inference time (longer reasoning chains, sampling more candidates, search) rather than only through additional training.

**Best-of-N** — Sampling N candidate responses and selecting the best one, typically via a reward model or verifier, as a test-time-compute strategy (and sometimes as a data-generation strategy for further training, as in RAFT).

**Monte Carlo Tree Search (MCTS)** — A search algorithm that builds a tree of possible reasoning/response continuations, used in some reasoning-training and inference-time setups to explore multiple solution paths before committing to one.

**Reasoning distillation** — Training a (typically smaller) model to reproduce the reasoning traces and/or final behavior of a larger reasoning model, as in the DeepSeek-R1-Distill model family.

## Data & Distillation

**Synthetic data** — Training data generated by a model (rather than collected from humans), used for SFT, preference pairs, or reasoning traces, often combined with filtering or critique steps to control quality.

**Self-Instruct / Evol-Instruct** — Methods for bootstrapping instruction-tuning data by having a model generate (and, in Evol-Instruct, progressively complicate) its own instruction/response pairs from a small seed set.

**Curriculum learning** — Structuring training data so a model is exposed to examples in an order of increasing difficulty or complexity, rather than a random shuffle.

**Response distillation** — Training a model to imitate another (typically larger or better) model's outputs directly.

**Policy distillation** — Training a model to match another model's output distribution/behavior as a policy, rather than only its final responses.

**Self-distillation** — Distilling a model using its own (typically filtered or improved) outputs rather than another model's.

## Distributed Systems

**Rollout worker** — A process/service responsible for sampling responses from the current policy during RL training, typically run in parallel across many machines and decoupled from the learner that computes gradient updates.

**Learner** — The process/service that consumes sampled rollouts (and their rewards) and performs the actual policy gradient update.

**Reward server / verifier server** — A separate service that scores rollouts (via a reward model or a verifier) so that scoring can be scaled and load-balanced independently of rollout generation.

**Replay buffer** — A store of past rollouts (and their rewards) that can be reused for multiple gradient updates rather than requiring fresh sampling for every update.

**Async RL** — An RL training setup where rollout generation and policy updates happen asynchronously (rollout workers may be sampling from a slightly stale policy) rather than in lockstep, trading some training stability for substantially higher throughput.

## See also

- [`timeline.md`](./timeline.md) for when each of these concepts/algorithms appeared and why.
- The relevant chapter under `book/` or page under `algorithms/` for the full mathematical treatment of any term above.
