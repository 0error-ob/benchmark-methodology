# Scaffold Pack: [Task Name]

**Claim label**: [binary/docs black-box cleanroom | test-informed cleanroom repair | reference-source control]
**Benchmark**: [ProgramBench | Terminal-Bench | SWE-bench]
**Playbook used**: [link to playbook file]
**Date**: [YYYY-MM-DD]

---

## Task Profile

[2-4 lines: what is the task, what does it accept, what does it produce, what is the acceptance condition]

---

## Selected Lessons

For each lesson below, the prompt snippet was pulled from the lesson index. Do not paste the full lesson prose — only the snippet.

| id | Prompt snippet |
|---|---|
| `<lesson_id>` | [paste retrieval snippet from index] |
| `<lesson_id>` | [paste retrieval snippet from index] |
| ... | |

Target: 5-9 lessons. If more are needed, split by phase.

---

## Excluded Lessons

| id | Reason not applicable |
|---|---|
| `<lesson_id>` | [one line] |

---

## Preflight Instructions

[What the agent must do before any implementation: declare claim label, confirm verifier shape, write PROBE_PLAN or LEDGER]

---

## Verification Instructions

[Exact verifier shape: commands to run, what result constitutes pass, what constitutes fail]

---

## Repair Instructions

[When to retry, when to escalate, when to stop]

---

## Transfer Back

After the run, update:
1. Lesson archive — add new lessons with full prose and evidence paths.
2. Lesson index — add new entries for the new lessons.
3. Transfer ledger — add a transfer entry if lessons move to another benchmark.
4. Relevant family pack — update selected/excluded set if this run changes the recommendation.
