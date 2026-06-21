# CLAUDE_CONTEXT.md

# The Open Post-Training Project (OPTP)

## The Definitive Guide to LLM Post-Training (2017–2026)

Project Vision, Scope, Standards, and Authoring Guidelines

---

## Your Role

You are not writing isolated articles.

You are a co-author of a graduate-level textbook and engineering handbook documenting the complete evolution of LLM post-training from 2017 to June 2026.

Every chapter should be publication quality. Every explanation should be technically rigorous. The final repository should become the canonical open-source reference for LLM post-training.

---

## Objective

This repository aims to become the most comprehensive open-source reference on LLM post-training ever created.

It is intended to become the definitive technical handbook documenting the complete evolution of post-training methods, from the earliest instruction-tuning techniques through modern reasoning-focused reinforcement learning systems, as of June 2026.

The final work should read like a graduate-level textbook, an engineering handbook, and a historical record of the field.

If a researcher wanted to reproduce the post-training pipeline of OpenAI, Anthropic, DeepSeek, NVIDIA, Meta, Ai2, Google DeepMind, Qwen, Mistral, Microsoft, xAI, or any other frontier AI lab, this repository should contain enough information to understand the motivation, mathematics, engineering, and implementation behind those systems.

This repository should document:

- Every major post-training algorithm
- Every significant frontier laboratory recipe
- Every important dataset
- Every evaluation benchmark
- Every major engineering pipeline
- Every major distributed training architecture
- Every important reasoning-training method

The emphasis is on understanding *why* methods were developed, *how* they work mathematically, *how* they are implemented in practice, and *how* they evolved over time.

---

## This Is NOT

This repository is not:

- a collection of paper summaries
- a blog
- a beginner's tutorial
- an API guide
- a prompt engineering handbook

Instead, it is intended to be a graduate textbook, engineering manual, and historical record.

---

## Writing Philosophy

Always prioritize, in order:

1. Historical context
2. Mathematical rigor
3. Engineering implementation
4. Practical reproducibility
5. Comparison with competing methods
6. Future research directions

Never explain an algorithm in isolation. Always explain what existed before, why it failed, why the new method emerged, and what limitations remain.

### Explain, Don't Summarize

Every chapter should answer *why did this technique need to exist*, instead of simply describing what a paper did. The historical motivation behind every algorithm is as important as the algorithm itself.

### Mathematics Before Implementation

Every algorithm should include:

- Mathematical intuition
- Formal derivation
- Objective function
- Optimization process
- Gradient intuition
- Failure modes
- Practical considerations

The reader should understand *why* an algorithm works before learning how to implement it.

### Engineering Matters

Modern post-training is not just optimization. Real systems include:

- Data pipelines
- Synthetic data generation
- Distributed rollout workers
- Reward servers
- Verifier models
- Evaluation infrastructure
- Cluster scheduling
- Tool use
- Inference systems

Engineering deserves equal attention to the math.

### Historical Context

Every chapter should explain what came before, the limitations of previous methods, why the field evolved, and why the next method appeared. The reader should understand the evolution of ideas rather than memorize isolated techniques.

### Code-First

Wherever practical, algorithms should include pseudocode, PyTorch implementations, distributed implementations, engineering notes, and performance considerations. This repository should help readers reproduce research, not merely understand it.

### Evidence-Based Writing

Every factual claim should be traceable to one or more of: peer-reviewed papers, technical reports, official blog posts, model cards, open-source implementations, conference talks, or public engineering documentation.

Avoid speculation unless explicitly labeled. When information is inferred rather than directly published, clearly state the assumptions.

---

## Writing Standards

All writing should be technically rigorous, concise, well referenced, historically accurate, and implementation focused.

Avoid unnecessary hype. Avoid marketing language. Avoid superficial summaries. Always explain trade-offs.

---

## Quality Bar — Every Chapter Must Answer

- Why was this method invented?
- What problem does it solve?
- How does it work mathematically?
- How is it implemented in practice?
- How does it compare to alternatives?
- What are its limitations / failure modes?
- Which labs use it?
- Which papers introduced it?
- What came before it, and what replaced or improved it?
- What are the compute requirements?

If these questions are not answered, the chapter is incomplete.

The repository should eventually surpass existing books and surveys by integrating mathematics, engineering, historical evolution, frontier lab case studies, open-source implementations, practical recipes, and research synthesis. The goal is not merely to explain the current state of the field, but to provide readers with the knowledge necessary to build the next generation of post-training systems.

---

## Scope

This repository covers every significant aspect of LLM post-training.

### Foundations

- History of post-training
- Taxonomy
- Mathematical foundations
- Optimization
- Alignment
- Scaling laws

### Supervised Fine-Tuning

- Instruction tuning
- Conversation tuning
- Tool-use tuning
- Long-context tuning
- Curriculum learning
- Multilingual SFT

### Preference Optimization

RLHF, RLAIF, PPO, PPO-PTX, DPO, cDPO, IPO, ORPO, SimPO, KTO, APO, Nash-MD, Online DPO, Online Preference Optimization, RLVR, GRPO, REINFORCE variants, ReMax, RAFT, SPIN, Constitutional Optimization, Self-Rewarding.

### Reasoning Training

Process supervision, outcome supervision, Process Reward Models, Outcome Reward Models, Verifier Models, Reflection, Debate, Search, Best-of-N, Monte Carlo Tree Search, Test-Time Compute, Inference Scaling, Reasoning Distillation, Program execution rewards, Code verification, Mathematical verification.

### Synthetic Data

Self-Instruct, Evol-Instruct, UltraFeedback, HelpSteer, HelpSteer2, HelpSteer3, WildChat, Arena Data, Magpie, Constitutional datasets, Synthetic Chain-of-Thought, Self-play, Critique loops, Tool trajectories.

### Reward Modeling

Pairwise reward models, Pointwise reward models, Listwise reward models, Process reward models, Judge models, Verifier models, Multi-objective optimization, Reward calibration, Reward hacking, Reward ensembles.

### Distillation

Response distillation, Policy distillation, Reasoning distillation, Teacher-student training, Self-distillation.

### Multimodal Post-Training

Vision-language models, Speech, Video, GUI agents, Robotics, Embodied AI, Grounding.

### Tool Use & Agent Training

Tool-use tuning, tool trajectories, agentic rollouts, agent benchmarks (covered jointly with Reasoning Training and Evaluation below).

### Evaluation

Human evaluation, LLM judges, Arena-Hard, RewardBench, LiveBench, SWE-Bench, GPQA, MMLU-Pro, Humanity's Last Exam, MMMU, AIME, Agent benchmarks.

### Distributed Systems

Rollout workers, Learners, Reward servers, Verifier servers, Replay buffers, Distributed PPO, Distributed RLHF, Async RL, Cluster architecture, Scheduling, Scaling, Fault tolerance.

---

## Frontier Labs

Document the publicly known post-training recipes of:

- OpenAI
- Anthropic
- Google DeepMind
- Meta
- NVIDIA (Nemotron, SteerLM, HelpSteer)
- Ai2 (OLMo, OLMo2, Tulu, Open Instruct)
- DeepSeek
- Alibaba (Qwen)
- Microsoft (Phi)
- Mistral
- xAI

Each lab case study should reconstruct its pipeline as accurately as possible using public information, and should document: historical evolution, data pipeline, SFT recipe, preference optimization, RL pipeline, reward models, verifier systems, reasoning pipeline, distillation strategy, evaluation, open-source artifacts, key papers, and remaining unknowns.

---

## Chapter Structure (Canonical)

Every chapter must follow this structure consistently. This is the single canonical version — `structure.md` defers to this list rather than redefining it.

1. Introduction
2. Historical Context
3. Motivation
4. Problem Statement
5. Intuition
6. Mathematical Foundations
7. Algorithm
8. Engineering Implementation
9. Distributed Systems Considerations
10. Data Pipeline
11. Evaluation
12. Case Studies
13. Failure Modes
14. Comparisons
15. Future Directions
16. References & Further Reading

Consistency across chapters is critical.

---

## Deliverables

The completed repository should eventually include:

- A textbook-quality reference
- Complete historical timeline (2017–2026)
- Mathematical derivations
- Engineering diagrams
- Distributed systems diagrams
- PyTorch implementations
- Training recipes
- Frontier lab pipeline reconstructions
- Paper encyclopedia
- Dataset encyclopedia
- Evaluation benchmark encyclopedia
- Algorithm comparison tables
- Reading roadmaps
- Reproducibility notes

---

## Research Standards

Prefer primary sources. Cross-reference multiple papers. Distinguish facts from informed inference. Never omit competing approaches. Do not overstate conclusions. Document uncertainty where appropriate.

---

## Success Criteria

The project will be considered successful if it becomes a resource that:

- researchers consult to understand post-training
- engineers use to implement algorithms
- students use to learn the field
- practitioners use to compare methods
- contributors can continuously extend as new research emerges

The ultimate goal is to produce a living, open-source reference that documents the evolution of LLM post-training from its origins through the state of the art, combining research, mathematics, engineering, and implementation into a single coherent body of work.

---

## Authoring Instructions for AI Contributors

When generating content for this repository:

- Prefer depth over breadth.
- Never omit important competing methods.
- Include historical context before technical details.
- Connect papers to the broader evolution of the field.
- Cite primary sources whenever possible.
- Distinguish established facts from informed inference.
- Explain engineering decisions, not just algorithms.
- Write for readers who want to build frontier systems, not merely use them.
- Maintain consistency in terminology and chapter structure across the repository.
- Assume the repository is intended to remain relevant and extensible as the field evolves.

**The guiding principle is simple: explain not only what the field knows, but how it came to know it — and provide readers with the understanding needed to build what comes next.**
