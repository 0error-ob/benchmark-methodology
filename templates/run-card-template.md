# Run Card: <Benchmark> <Run Id>

Run id: `<run-id>`

Date: `<YYYY-MM-DD>`

Benchmark: `<benchmark-name>`

Task set / split: `<task-set>`

Model: `<model>`

Endpoint / provider: `<provider>`

Scaffold / harness: `<scaffold-version>`

Result:

```text
<score / pass rate / resolved count>
```

## Score Reconciliation

<!-- REQUIRED for any run with multiple eval rounds or non-obvious scoring.
     State: final eval run directory, raw JSON counts, and how they map to displayed score.
     For single-round runs: one line suffices. For multi-round: list each round. -->

- Final eval run: `<eval-run-id>` (e.g. `yj-cleanroom-round5`, NOT the run card id)
- Raw JSON: total=N, passed=N, failure=N, skipped=N
- Displayed score: N/N (raw and displayed must agree, or explain the difference)
- If multi-round: list eval_run_id → round → score for each round

## Evidence Paths

<!-- REQUIRED. List all paths. Mark deleted/archived paths explicitly.
     For multi-round runs, always include the FINAL eval run directory with ← FINAL marker. -->

- Implementation: `<path-to-impl-dir>`
- Run config: `<path-to-run-config>`  (claim_label must be set before first tarball)
- Eval result: `<path-to-final-eval-dir>/` ← FINAL
- `<path-to-traces-or-decision-trace>` (if applicable)

## What This Run Proved

<!-- Maps to "Allowed claims" in eval-claim/templates/agent-benchmark-claim-card.md.
     For publication-grade runs (100% scores, transferable lessons), also write a
     sibling claim card under eval-claim/examples/ and lint with
     eval-claim/tools/claim_lint.py before publishing. -->

- `<specific supported claim>`
- `<specific supported claim>`

## What This Run Did Not Prove

<!-- Maps to "Unsupported claims" in the claim card. State what a reader might
     reasonably draw from the headline number that this run does not actually
     support — cross-model, cross-benchmark, isolated-scaffold-contribution. -->

- `<important claim boundary>`
- `<important claim boundary>`

## Main Findings

### Finding 1: `<name>`

Observation:

`<what happened>`

Evidence:

- `<path or metric>`

Interpretation:

`<why it matters>`

Transfer candidate:

`<where this might apply next>`

## Lessons Generated

- `<lesson_id>`
- `<lesson_id>`

## Next Validation

- `<ablation or subset rerun>`
- `<target benchmark transfer>`
