# Ambition

## Why this exists

Between 2017 and 2026, the dominant bottleneck in producing a useful large language model shifted. Pretraining — predicting the next token over trillions of words of text — stopped being the part that determined whether a model was actually good to talk to, code with, or reason alongside. What came *after* pretraining became the differentiator: how a base model is taught to follow instructions, how its outputs are shaped to match human (or AI-generated) preferences, how it is rewarded for verifiably correct reasoning rather than merely fluent text, and how all of that is built and run at the scale of a frontier lab.

That second phase — post-training — is now where most of the field's research effort, infrastructure investment, and competitive differentiation actually live. And yet there is no single place that treats it with the rigor it deserves: the history, the mathematics, the engineering, and the reproducible detail, presented together rather than scattered across a few hundred papers, blog posts, and conference talks.

This repository exists to be that place.

## What "definitive" means here

It does not mean finished. It means held to a standard: every chapter should let a reader understand not just *what* a method does, but why it had to be invented — what came before it, what that approach couldn't do, and what tradeoff the new method actually made. A reader who finishes a chapter should be closer to being able to reproduce the system it describes, not just able to summarize it in a sentence.

Concretely, this repository aims to document:

- Every major post-training algorithm, from the earliest RLHF formulations through the current generation of preference-optimization and verifiable-reward methods.
- The publicly reconstructable post-training pipelines of the frontier labs — OpenAI, Anthropic, Google DeepMind, Meta, NVIDIA, Ai2, DeepSeek, Alibaba, Microsoft, Mistral, and xAI.
- The datasets, reward models, verifiers, and synthetic data pipelines that make those algorithms work in practice.
- The distributed systems engineering — rollout workers, reward servers, async RL — that makes them work at scale.
- The evaluation methodology used to tell whether any of it actually worked.

## Who this is for

A researcher trying to understand why a field moved from PPO to DPO to GRPO. An engineer trying to actually reproduce a training pipeline, not just read about one. A student trying to build a real mental model of post-training instead of a collection of acronyms. A practitioner trying to decide which of a dozen preference-optimization variants is the right one for their problem.

It is explicitly not for someone who wants a prompting guide, a product overview of "what ChatGPT can do," or a breezy survey that summarizes ten papers in a paragraph each. Depth is the point.

## How it stays honest

Every claim in this repository should be traceable to a primary source — a paper, a technical report, an official blog post, a model card, an open-source implementation, or public engineering documentation. Where a fact isn't publicly confirmed, the gap should be stated as a gap, not papered over with a confident-sounding guess. The field moves fast enough that this repository will always be catching up to the frontier; what it can control is whether what it does say is accurate.

## What success looks like

This repository succeeds if a researcher consults it to understand a method, an engineer uses it to implement one, a student uses it to learn the field from first principles, and a contributor can keep extending it as the field moves — without the whole thing collapsing into the paper-summary blog it explicitly refuses to be.

The full charter — scope, writing standards, and chapter structure — lives in [`CLAUDE_CONTEXT.md`](../../CLAUDE_CONTEXT.md) at the repository root.
