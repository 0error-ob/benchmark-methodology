# benchmark-methodology

Reusable methodology for agent benchmark work — what makes a score interpretable, what counts as evidence, and how task structure routes execution.

This repo is the **methodology layer**. It is intentionally abstract: it does not contain run data, leaderboards, or scaffold implementations. Concrete runs and scaffolds live in their own repos.

## Position in the broader stack

| Layer | Question | Repo |
|---|---|---|
| Task ontology | What is the task? | [task-ontology](https://github.com/0error-ob/task-ontology) |
| Eval claim | What does a score license? | [eval-claim](https://github.com/0error-ob/eval-claim) |
| Routing | How should it be executed? | [ai-work-router](https://github.com/0error-ob/ai-work-router) |
| **Methodology** | **How do we organize and reuse what we learn across runs?** | **this repo** |

## Contents

- [`methodology.md`](methodology.md) — the practical loop (task profile → route plan → run card → lesson → transfer), and the discipline that holds across benchmarks.
- [`failure-taxonomy.md`](failure-taxonomy.md) — shared failure classes for cross-benchmark comparison.
- [`templates/`](templates/) — run cards, lesson entries, transfer entries, scaffold packs, benchmark adapters.

## When to use this

You are running an agent against a benchmark and want to:

- write a defensible claim card from the score
- turn one good run or one painful failure into a reusable lesson without re-deriving it next time
- transfer a lesson from one benchmark to another without overgeneralizing
- separate "what the model can do" from "what the scaffold gave it"

If you are looking for active benchmark scores, scaffold code, or specific run traces — those live in benchmark-specific repos, not here.

## License

MIT.
