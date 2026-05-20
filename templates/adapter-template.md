# <Target Benchmark> Adapter: Lessons from <Source Benchmark>

Audience: an LLM agent or scaffold maintainer working on `<target benchmark>`.

This file is a benchmark-specific adapter. The common source of truth should remain in the shared methodology library — the cross-benchmark lesson archive, the failure taxonomy, and the transfer ledger.

## Purpose

`<Explain why lessons from source benchmark are relevant to target benchmark.>`

## Source Context

- Source benchmark: `<source benchmark>`
- Source run: `<run id>`
- Source evidence:
  - `<path>`
  - `<path>`

## What Transfers

- `<principle 1>`
- `<principle 2>`
- `<principle 3>`

## What Does Not Transfer

- `<source-specific tactic that should not be copied>`
- `<source-specific assumption that does not hold>`

## Target-Specific Operating Rules

1. `<rule>`
2. `<rule>`
3. `<rule>`

## Failure Mapping

| Source failure | Target equivalent | Target response |
|---|---|---|
| `<source category>` | `<target category>` | `<what scaffold should do>` |

## Claim Boundary

`<What this adapter does not prove.>`

## Validation Plan

- `<small subset>`
- `<ablation>`
- `<metric>`
