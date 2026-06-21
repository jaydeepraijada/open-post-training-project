# The Open Post-Training Project (OPTP)

### The Definitive Guide to LLM Post-Training (2017–2026)

An open-source, graduate-level textbook and engineering handbook documenting the complete evolution of LLM post-training — from early instruction tuning through modern reasoning-focused reinforcement learning systems.

This is not a paper summary collection, a blog, or a beginner's tutorial. It aims to be the resource a researcher could use to reproduce the post-training pipeline of any frontier AI lab.

## Project Charter

The full vision, scope, writing standards, and authoring guidelines live in [`CLAUDE_CONTEXT.md`](./CLAUDE_CONTEXT.md). Read that first — it governs everything in this repository.

## Repository Layout

See [`structure.md`](./structure.md) for the full directory tree and the conventions each folder type follows (chapters, algorithm pages, lab recipes, paper entries).

| Directory | Contents |
|---|---|
| `book/` | The textbook itself, organized by topic area |
| `papers/` | Paper encyclopedia, chronological and by-topic |
| `recipes/` | Reconstructed post-training pipelines per frontier lab |
| `algorithms/` | Deep dives per algorithm (math, derivation, implementation) |
| `datasets/` | Dataset documentation by category |
| `implementations/` | Code, organized by framework |
| `diagrams/` | Original SVG diagrams |
| `notebooks/` | Runnable notebooks |
| `references/`, `bibliography/` | Citations and source tracking |

## Status

Early scaffolding stage — structure is in place, content is not yet written. See [`ROADMAP.md`](./ROADMAP.md) for what's planned.

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

Code (`implementations/`, `notebooks/`, and any other source code) is licensed under [Apache 2.0](./LICENSE).

Written content (`book/`, `papers/`, `recipes/`, and other prose) is licensed under [CC BY-SA 4.0](./LICENSE-CONTENT).
