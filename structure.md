# Repository Structure

Planned file tree for the OPTP repository.

```
llm-post-training-guide/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── ROADMAP.md
├── CHANGELOG.md
├── CITATION.cff
├── .gitignore
│
├── assets/
│   ├── figures/
│   ├── diagrams/
│   ├── animations/
│   ├── timelines/
│   └── logos/
│
├── book/
│   ├── 00-introduction/
│   │   ├── ambition.md
│   │   ├── roadmap.md
│   │   ├── timeline.md
│   │   └── glossary.md
│   │
│   ├── 01-foundations/
│   ├── 02-supervised-finetuning/
│   ├── 03-preference-learning/
│   ├── 04-reinforcement-learning/
│   ├── 05-reasoning-training/
│   ├── 06-reward-modeling/
│   ├── 07-verifiers/
│   ├── 08-synthetic-data/
│   ├── 09-distillation/
│   ├── 10-multimodal/
│   ├── 11-agents/
│   ├── 12-distributed-training/
│   ├── 13-evaluation/
│   ├── 14-frontier-labs/
│   ├── 15-open-source-ecosystem/
│   ├── 16-research-frontiers/
│   └── appendices/
│
├── papers/
│   ├── chronological/
│   ├── by-topic/
│   ├── summaries/
│   └── reading-order.md
│
├── recipes/
│   ├── openai/
│   ├── anthropic/
│   ├── google/
│   ├── meta/
│   ├── deepseek/
│   ├── nemotron/
│   ├── olmo/
│   ├── qwen/
│   ├── mistral/
│   ├── phi/
│   └── xai/
│
├── algorithms/
│   ├── ppo/
│   ├── dpo/
│   ├── ipo/
│   ├── orpo/
│   ├── simpo/
│   ├── kto/
│   ├── grpo/
│   ├── rlvr/
│   ├── online-dpo/
│   └── ...
│
├── datasets/
│   ├── instruction/
│   ├── preference/
│   ├── reasoning/
│   ├── coding/
│   ├── math/
│   ├── safety/
│   └── multimodal/
│
├── implementations/
│   ├── pytorch/
│   ├── trl/
│   ├── verl/
│   ├── openrlhf/
│   ├── llamafactory/
│   └── torchtune/
│
├── diagrams/
├── notebooks/
├── references/
└── bibliography/
```

## Chapter Structure

Every chapter (in `book/`) follows the same structure for consistency. The canonical list of sections lives in [`CLAUDE_CONTEXT.md`](./CLAUDE_CONTEXT.md#chapter-structure-canonical) — don't redefine it here.

## Every Algorithm Folder

For example, `algorithms/dpo/`:

```
algorithms/dpo/
├── README.md
├── math.md
├── derivation.md
├── implementation.md
├── distributed.md
├── comparison.md
├── faq.md
├── references.md
└── figures/
```

## Every Frontier Lab Folder

For example, `recipes/deepseek/`:

```
recipes/deepseek/
├── timeline.md
├── r1.md
├── r1-zero.md
├── v3.md
├── grpo.md
├── reasoning.md
├── distillation.md
├── training-pipeline.md
└── open-source-reproduction.md
```

## Paper Database

A paper encyclopedia — something rarely done well elsewhere.

```
papers/
├── 2022/
├── 2023/
├── 2024/
├── 2025/
└── 2026/
```

Each paper gets its own folder:

```
paper-name/
├── summary.md
├── notes.md
├── math.md
├── implementation.md
├── criticisms.md
├── connections.md
└── bibtex.bib
```

## Diagrams

Every diagram in SVG. No screenshots — everything drawn from scratch.

Examples: DPO optimization, PPO pipeline, RLHF loop, DeepSeek R1 pipeline, Nemotron recipe, Tulu pipeline, OpenAI reasoning pipeline, GRPO, Verifier architecture, Actor-Learner, Distributed rollout, Reward model, Inference scaling.

Professional-looking vector diagrams will make the repository stand out.

## Awesome Lists

- `awesome-papers.md`
- `awesome-talks.md`
- `awesome-datasets.md`
- `awesome-codebases.md`
- `awesome-open-models.md`
- `awesome-blog-posts.md`

These become invaluable standalone resources.

## GitHub Projects / Issues

Treat it like a real software project. Example issues:

- Finish DPO chapter
- Review Nemotron papers
- Add HelpSteer dataset analysis
- Draw RLVR diagram
- Implement GRPO in PyTorch
- Compare Online DPO vs PPO
- Summarize OLMo2 report

This makes progress transparent and manageable.
