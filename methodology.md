# Methodology

This document is the reusable methodology layer for agent benchmark work — what makes a score interpretable, what counts as evidence, and how task structure routes execution.

It complements:

- [`failure-taxonomy.md`](failure-taxonomy.md) — recurring failure classes across benchmarks
- [`templates/`](templates/) — run cards, lesson entries, transfer entries
- Sister repos: [`task-ontology`](https://github.com/0error-ob/task-ontology), [`eval-claim`](https://github.com/0error-ob/eval-claim), [`ai-work-router`](https://github.com/0error-ob/ai-work-router)

## Core Position

Task ontology is the source-of-truth layer for describing what a task is. Evaluation is downstream of task definition.

Eval-claim is the claim-reading layer: it asks what a score does or does not license.

AI work router is the operational layer: it turns task structure into routing, verification, escalation, and stop decisions.

The practical loop is:

```text
task description
-> task profile
-> route plan
-> execute
-> verify
-> repair / escalate / stop
-> report cost, success, and failure mode
```

## Benchmark-Aware Optimization Is Not A Contradiction

The framework can critique benchmarks while also optimizing for them.

Position:

> Benchmarks are useful engineering targets, but incomplete capability theories.

If a task-aware scaffold performs well, the result supports the claim that benchmark outcomes are shaped by task structure, scaffold, verifier, harness, and budget rather than model weights alone.

Preferred public language:

- benchmark-aware optimization;
- task-structure-aware agent design;
- harness-aware routing;
- cost-normalized agent engineering;
- task-aware scaffold design.

Avoid leading with "reward hacking" in public materials. It is too easy to misread as cheating rather than controlled benchmark analysis.

## Task Ontology And Router Positioning

Task ontology and AI work router are not always execution engines. Sometimes their value is upstream and downstream:

- upstream: choosing the right benchmark, task, and scaffold shape;
- downstream: interpreting results without overstating them.

Example:

ProgramBench reference-source controls reached 100% active score on five tasks. The decisive execution factor was not task ontology; it was source checkout, commit matching, build packaging, and active scoring understanding.

But task ontology still mattered by preventing the result from being mislabeled as a cleanroom agent solve. It also clarified that the true ProgramBench target is spec discovery, not ordinary patching.

## Claim Boundary Discipline

Every benchmark run should be labeled before it is interpreted.

| Evidence category | Public main claim? | Use |
|---|---|---|
| sanity check | no | Ensure harness works. |
| source upper bound | no | Calibrate evaluator and active tests. |
| no-probe baseline | support only | Compare generic agent behavior. |
| probe-ledger scaffold | yes, if cleanroom | Main method result. |
| test-informed repair | yes, with mandatory label | Separate from cleanroom; test files were read. |
| ablation | support only | Attribute component contribution. |
| demo only | no | Show tooling, not benchmark capability. |

**Claim labels for ProgramBench runs:**

- `binary/docs black-box cleanroom`: no test files read; only docs, help output, and binary probing.
- `test-informed cleanroom repair`: implementation built via oracle probing, then repaired using extracted test golden files and test code. Test blob was extractable from HuggingFace cache.
- `reference-source control`: reference source code was read; used only to calibrate the eval set, not as a main claim.

The `test-informed` label must appear in the run card and any score citation. Runs labeled differently are not directly comparable; the test blob provides information unavailable to a pure black-box agent.

The highest-risk mistake is to describe a source upper bound or test-informed result as a cleanroom agent result.

For interface-aware identifiability and claim-type switching, see [analysis/interface-aware-identifiability.md](./analysis/interface-aware-identifiability.md).

## Ablation Requirement

A leaderboard result alone does not prove the framework.

After a result, run ablations such as:

- remove router;
- remove deterministic verification;
- remove repair/escalation policy;
- remove task structure labels;
- use strong model for all steps;
- use cheap model for all steps;
- disable stop conditions.

Useful comparison metrics:

- success rate;
- cost per success;
- wall-clock time;
- retries;
- tool calls;
- human interventions;
- regression rate;
- failure mode distribution;
- pass rate by task-structure slice.

The strongest practical metric may be:

> same or better success under lower cost, or higher success under fixed budget.

## Trace Discipline

Trace is not the final artifact. Structured trace analysis is.

Good trace practice:

- record decisions, not only commands;
- preserve inputs, outputs, exit codes, and file effects;
- classify failures;
- distinguish verifier confidence levels;
- record claim boundary;
- preserve cost and budget;
- convert reusable failures into lessons or playbooks.

For ProgramBench, trace becomes:

- `interface_map.yaml`;
- `probes.jsonl`;
- `spec.yaml`;
- `decision_trace.jsonl`;
- `diffs.jsonl`;
- `failure_clusters.jsonl`;
- `evidence_report.md`.

For Terminal-Bench, trace becomes:

- failure taxonomy;
- run lessons;
- task-family playbooks;
- scaffold bug reports.

## Public Narrative

Do not frame the work as "everyone else is wrong."

Frame it as:

> Strong models are often wasted on the wrong step. The right unit of optimization is the workflow.

Or:

> Leaderboards are useful engineering targets, but they are not capability theories. We can optimize them better because we model the task construction.

The desired public proof surface is:

```text
result + method + task-structure analysis + ablation + reproducible traces
```

The goal is not merely to be correct. The goal is to make the framework visibly useful under evaluation rituals people already respect.

## Library Model

A lesson library is not a context dump. The pattern below separates the long-form archive from the small bundle a scaffold loads at runtime.

| Role in the pattern | What it holds |
|---|---|
| Lesson archive | Long-form texts — the experience archive and source of truth |
| Lesson index | Structured catalog — scope, applies_when, retrieval snippets |
| Family pack | Pre-assembled 5–9 lesson packs grouped by task family |
| Scaffold pack | The small set of lessons loaded for one task |
| Decision trace | Per-run experiment record and archive receipt |

A good scaffold does not carry all the books to the desk. It retrieves the right lessons, uses a small context pack, and writes back evidence after the run.

Any new artifact that does not improve retrieval, use, or archival should not enter v1.

## Lesson Retrieval

```text
task profile
-> select matching family pack
-> pull retrieval snippets from the lesson index for selected lessons only
-> optionally instantiate a scaffold pack from the scaffold-pack template
-> execution + decision trace
-> update the archive first, then the index, then the family pack if needed
```

Do not paste full lesson prose into the scaffold context. Use retrieval snippets only.
New lessons enter the archive first with full provenance, then the index.

## Repo Relationship

Current conceptual layout:

| Repo / directory | Role |
|---|---|
| `task-ontology` | Theory kernel: what a task is. |
| `model-ontology` | Draft layer: properties of the system performing tasks. |
| `eval-claim` | Claim discipline and reporting hygiene. |
| `ai-work-router` | Practical routing interface. |
| this repo | Methodology — how the layers above compose into reusable benchmark practice. |
| future `routing-harness` | Execution and evidence engine. |
| future `task-router-model` | Distilled routing policy from traces. |

The front door should eventually be practical tooling, not theory vocabulary. The theory should be visible through better routing, lower cost, cleaner verification, and stronger reporting.
