# Reading Roadmap

This page is a map of the book, written for readers. (If you're looking for the contributor-facing progress tracker — what's written versus still TODO — see [`ROADMAP.md`](../../ROADMAP.md) at the repository root instead.)

## How the book is organized

The book (`book/`) is organized as sixteen sections plus an introduction and appendices. Each chapter inside a section follows the same canonical structure (Introduction, Historical Context, Motivation, Problem Statement, Intuition, Mathematical Foundations, Algorithm, Engineering Implementation, Distributed Systems Considerations, Data Pipeline, Evaluation, Case Studies, Failure Modes, Comparisons, Future Directions, References & Further Reading — defined in [`CLAUDE_CONTEXT.md`](../../CLAUDE_CONTEXT.md#chapter-structure-canonical)), so once you know how to read one chapter, you know how to read all of them.

| # | Section | Covers |
|---|---|---|
| 00 | Introduction | This page, the ambition, the historical timeline, the glossary |
| 01 | Foundations | History of post-training, taxonomy, optimization, alignment, scaling laws |
| 02 | Supervised Fine-Tuning | Instruction/conversation/tool-use/long-context tuning, curriculum learning |
| 03 | Preference Learning | RLHF, RLAIF, DPO and its variants, ORPO, SimPO, KTO, and the broader preference-optimization family |
| 04 | Reinforcement Learning | PPO, PPO-PTX, REINFORCE variants, online RL methods, RLVR |
| 05 | Reasoning Training | Process/outcome supervision, GRPO, test-time compute, search, MCTS, reasoning distillation |
| 06 | Reward Modeling | Pairwise/pointwise/listwise reward models, judge models, reward hacking and calibration |
| 07 | Verifiers | Verifier models, program execution and mathematical verification |
| 08 | Synthetic Data | Self-Instruct, Evol-Instruct, UltraFeedback, HelpSteer, self-play, critique loops |
| 09 | Distillation | Response, policy, reasoning, and self-distillation; teacher-student training |
| 10 | Multimodal | Vision-language, speech, video post-training, grounding |
| 11 | Agents | Tool use, agentic rollouts, agent benchmarks |
| 12 | Distributed Training | Rollout workers, learners, reward/verifier servers, async RL, cluster architecture |
| 13 | Evaluation | Human eval, LLM judges, and the major benchmarks (Arena-Hard, RewardBench, SWE-Bench, GPQA, AIME, ...) |
| 14 | Frontier Labs | Reconstructed pipelines per lab (cross-referenced with `recipes/`) |
| 15 | Open-Source Ecosystem | TRL, veRL, OpenRLHF, LLaMA-Factory, torchtune, and the broader tooling landscape |
| 16 | Research Frontiers | Open problems and active research directions |

Outside `book/`, three companion trees hold material the chapters reference rather than duplicate:

- **`algorithms/`** — one folder per algorithm (math, derivation, implementation, distributed notes, comparisons) for when you need the deep dive on a specific method rather than the narrative chapter.
- **`recipes/`** — one folder per frontier lab, reconstructing its pipeline end to end.
- **`papers/`** — the paper encyclopedia, organized chronologically and by topic, with one entry per paper (summary, math, implementation notes, criticisms, connections).

## Suggested paths

**New to post-training entirely:** read `00-introduction/timeline.md` and `glossary.md` first, then `01-foundations`, then `02-supervised-finetuning`, then `03-preference-learning` in order. Don't skip to RLVR/GRPO before understanding RLHF and DPO — the later methods are explained as responses to specific limitations of the earlier ones.

**Want to reproduce a frontier lab's pipeline:** go straight to the relevant `recipes/<lab>/` folder, and follow its references back into the specific `algorithms/` and `book/` chapters it depends on.

**Want the math for one specific algorithm:** go straight to `algorithms/<name>/math.md` and `derivation.md`. The book chapter for that topic area gives the historical context the algorithm page assumes.

**Want to know what's verifiably true versus still uncertain about a recent method:** check the chapter's References & Further Reading section and the per-paper entry in `papers/` — both are required to distinguish established fact from informed inference.

**Tracking the field as it moves:** `16-research-frontiers` and the root [`ROADMAP.md`](../../ROADMAP.md) are the places this repository records what's still open.
