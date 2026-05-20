# Templates

Use these templates when a benchmark run produces reusable learning.

The normal flow is:

```text
run evidence
-> run card
-> lesson
-> transfer entry
-> benchmark-specific adapter or scaffold change
-> validation / ablation
```

## Templates

- `run-card-template.md`: summarize one important benchmark run.
- `lesson-template.md`: turn one observed pattern into a reusable scaffold/reporting lesson.
- `transfer-entry-template.md`: record movement from one benchmark to another.
- `adapter-template.md`: write a benchmark-specific interpretation of common knowledge.
- `scaffold-pack-template.md`: instantiate a per-task scaffold pack from a lesson index and a matching family pack.

## Do Not Delete Provenance

Keep raw source snapshots in whatever flat directory you treat as the source archive.

Keep root pointer files that gave rise to the methodology — early planning docs, discussion transcripts, root notes. They are lightweight navigation entries; the long content lives in the source archive.

If a source becomes obsolete, mark it as superseded in your source index or transfer ledger; do not silently remove it.

## Cross-benchmark transfer

When one benchmark teaches another (e.g., ProgramBench → Terminal-Bench), use the same flow:

1. Create or update a run card for the source benchmark.
2. Add lessons to the lesson archive.
3. Add failure categories to the cross-benchmark taxonomy if needed.
4. Add a transfer entry to the transfer ledger.
5. Add or update a target-benchmark adapter or family pack pointing to the transferred lesson.
6. Validate with a small subset before claiming the transfer improved score.
