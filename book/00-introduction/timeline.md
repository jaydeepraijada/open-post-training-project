# Historical Timeline: LLM Post-Training (2017–2026)

This timeline tracks the methods and releases that defined post-training, not every model release. A model appears here when it introduced or popularized a post-training method, published an unusually detailed recipe, or marked a clear inflection point. Each entry should eventually link to a full case study or paper entry elsewhere in this repository; until then, treat unlinked entries as pointers, not as the full story.

Per the project's [evidence-based writing standard](../../CLAUDE_CONTEXT.md#evidence-based-writing), entries through mid-2025 are grounded in primary sources (papers, technical reports, official announcements). The final section is explicitly marked provisional.

## 2017 — The RLHF Foundation

- **Christiano et al., "Deep Reinforcement Learning from Human Preferences"** (OpenAI/DeepMind, arXiv:1706.03741). Not about language models — it trains RL agents on Atari and simulated robotics — but it establishes the core recipe every later RLHF method inherits: collect pairwise human preferences over trajectories, fit a reward model to predict them, optimize a policy against that reward model with RL.

## 2019–2021 — RLHF Meets Language Models

- **Ziegler et al., "Fine-Tuning Language Models from Human Preferences"** (OpenAI, 2019, arXiv:1909.08593). First application of the Christiano et al. recipe to language generation (GPT-2 scale): stylistic continuation and summarization tasks.
- **Stiennon et al., "Learning to Summarize from Human Feedback"** (OpenAI, 2020, arXiv:2009.01325). Scales RLHF to abstractive summarization using PPO against a learned reward model; the direct methodological precursor to InstructGPT.
- **WebGPT** (Nakano et al., OpenAI, Dec 2021). Combines RLHF with tool use (web browsing) for long-form question answering — an early bridge between preference optimization and agentic tool use.

## 2022 — RLHF Goes Mainstream

- **InstructGPT** (Ouyang et al., OpenAI, March 2022, arXiv:2203.02155). The paper that codifies the modern recipe — supervised fine-tuning on demonstrations, followed by reward-model training on human preference comparisons, followed by PPO against that reward model. Demonstrates that a 1.3B InstructGPT model was preferred by human raters over the 175B base GPT-3.
- **Bai et al., "Training a Helpful and Harmless Assistant with RLHF"** (Anthropic, April 2022). A parallel large-scale RLHF effort, with an early emphasis on the helpfulness/harmlessness tension that later motivates Constitutional AI.
- **Constitutional AI** (Bai et al., Anthropic, Dec 2022, arXiv:2212.08073). Introduces RLAIF: replaces human preference labels with AI-generated critiques and preference judgments against a written constitution, reducing (though not eliminating) the human-labeling bottleneck.
- **ChatGPT launch** (OpenAI, Nov 30, 2022). The InstructGPT recipe applied to a chat-tuned GPT-3.5 model. Not a new method, but the moment post-training's effect became impossible to ignore outside the research community.

## 2023 — The Reasoning-Free Preference Era

- **GPT-4** (OpenAI, March 2023). RLHF-tuned; the technical report withholds architecture and training details, a turning point toward closed reporting on post-training specifics among the largest labs.
- **DPO — Direct Preference Optimization** (Rafailov et al., Stanford, May 2023, arXiv:2305.18290). Reformulates the RLHF objective so that the optimal policy under a Bradley-Terry preference model has a closed form in terms of a reference policy and reward — meaning preferences can be optimized directly via a classification-style loss, with no separate reward model and no PPO rollout loop. The single biggest simplification in the post-training stack to date, and the start of the modern preference-optimization algorithm family.
- **Llama 2** (Touvron et al., Meta, July 2023). Publishes a comparatively detailed RLHF recipe (iterative reward-model training, rejection sampling, PPO) for an open-weight model family — a key reference point for open reproduction efforts.
- **Mistral 7B** (Mistral AI, Sept 2023) and **Zephyr** (HuggingFace, Oct 2023). Mistral 7B becomes a popular open base model; Zephyr is an early widely-used demonstration of DPO fine-tuning at the 7B scale, helping establish DPO as the default open-source recipe (via TRL).

## 2024 — The Preference-Optimization Cambrian Explosion, and the First Reasoning Model

- **DeepSeekMath** (Shao et al., DeepSeek, Feb 2024, arXiv:2402.03300). Introduces **GRPO — Group Relative Policy Optimization** — which removes PPO's learned critic/value network entirely, instead using the average reward across a sampled group of completions for the same prompt as the baseline. Originally proposed for math reasoning RL; becomes the algorithmic backbone of the 2025 reasoning-model wave.
- **Self-Rewarding Language Models** (Yuan et al., Meta, Jan 2024). The model acts as its own reward model via LLM-as-judge, with instruction-following and judging ability improving together over iterative training rounds.
- **KTO — Kahneman-Tversky Optimization** (Ethayarajh et al., CMU/Contextual AI, Feb 2024). Optimizes from unpaired binary (desirable/undesirable) feedback rather than paired preference comparisons, motivated by prospect theory rather than the Bradley-Terry model DPO relies on.
- **ORPO** (Hong et al., March 2024). Folds preference alignment directly into the supervised fine-tuning step via an odds-ratio penalty — a single-stage, reference-model-free alternative to the SFT-then-DPO pipeline.
- **Llama 3** (Meta, April 2024) and **SimPO** (Meng et al., Princeton, May 2024). Llama 3 continues the open RLHF/DPO lineage with heavier emphasis on rejection sampling and synthetic data; SimPO removes DPO's reference model entirely, using length-normalized sequence log-probability as an implicit reward.
- **HelpSteer / HelpSteer2** (NVIDIA, 2024). Public multi-attribute preference datasets and reward models, supporting SteerLM-style multi-objective post-training.
- **OLMo 2** (Ai2, 2024) and the **Tulu** post-training recipe. A fully open pretraining-and-post-training pipeline — data, code, and recipe all public — a key reference for end-to-end reproducibility rather than partial disclosure.
- **OpenAI o1** (Sept 2024). The first broadly deployed "reasoning model": trained to produce extended chain-of-thought before answering, with the underlying training algorithm largely undisclosed. Triggers a wave of open attempts to reverse-engineer the recipe.
- **DeepSeek-V3** (DeepSeek, Dec 2024). MoE base model whose post-training combines SFT, GRPO-based RL, and distillation from an internal reasoning model, documented in unusual technical detail for a frontier-scale release.
- **OpenAI o3** (announced Dec 2024, rolled out through early 2025). Extends the o1 reasoning-RL line with stronger competition math/coding results and explicit test-time compute scaling.

## 2025 — Reasoning-by-Default

- **DeepSeek-R1 and DeepSeek-R1-Zero** (DeepSeek, announced Jan 20, 2025, arXiv:2501.12948). R1-Zero shows that GRPO-based RL against purely rule-based, verifiable rewards — with no SFT stage at all — can induce strong chain-of-thought reasoning directly from a base model. R1 adds a small "cold-start" SFT stage plus further RL for readability and alignment. Released with open weights and a family of smaller dense models obtained by distilling R1's reasoning traces (DeepSeek-R1-Distill). Likely the single most consequential open release in the post-training literature so far: it demonstrated RLVR's effectiveness at scale, made GRPO the default reasoning-RL algorithm across the open-source ecosystem, and triggered numerous open reproductions (Open-R1, SimpleRL, TinyZero, among others).
- **Claude 3.7 Sonnet** (Anthropic, Feb 2025). Introduces a user-controllable extended-thinking mode, merging the reasoning-model line with Anthropic's existing Constitutional AI / RLHF post-training stack rather than shipping it as a separate model line.
- **Llama 4 — Scout and Maverick** (Meta, April 5, 2025). Natively multimodal mixture-of-experts models.
- **Qwen3** (Alibaba, April 28, 2025). Dense and MoE models with an explicit "thinking / non-thinking" mode switch in a single model, unifying standard chat and reasoning behavior within one post-training recipe rather than shipping them as separate models.
- **GPT-5** (OpenAI, Aug 7, 2025). Unifies OpenAI's "fast" and "reasoning" model lines into one system with internal routing between them, rather than exposing them as separate model choices.

## Late 2025 – mid 2026 — Provisional

Everything in this section needs primary-source verification before being treated as settled fact — flagged explicitly per this project's evidence-based writing standard, rather than presented as confirmed history. Contributors should replace each bullet with a properly cited entry (or remove it) as that work is done.

- GRPO-derived algorithms aimed at specific failure modes continued to appear in the literature — e.g. length/difficulty-bias corrections (Dr.GRPO-style), and trajectory-level variants (DAPO, GSPO) — alongside continued work scaling RLVR beyond math and code into broader, less easily verified domains.
- "Reasoning by default" became close to universal across frontier labs in this window: most major labs shipped at least one reasoning-RL model, and the earlier split between "fast" and "reasoning" model tiers (OpenAI o1 vs. GPT-4o, Claude's extended-thinking toggle) continued to blur into single routed systems — GPT-5 above is the clearest example, and this pattern reportedly continued through later releases.
- Industry trackers report further releases in this window — including Gemini 3.x (Google DeepMind), DeepSeek V4 (DeepSeek), Qwen3.5/3.6/3.7 (Alibaba), and GPT-5.5 (OpenAI) — but specific post-training details for these have not yet been verified against primary sources in this repository.

## See also

- [`glossary.md`](./glossary.md) for definitions of the terms used above.
- [`../14-frontier-labs/`](../14-frontier-labs/) and [`../../recipes/`](../../recipes/) for full per-lab pipeline reconstructions.
- [`../../papers/chronological/`](../../papers/chronological/) for the paper-by-paper encyclopedia entries this timeline should eventually link to directly.
