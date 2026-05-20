# Hypothesis Separation Matrix

*Fill this before declaring a task non-discriminable under the current claim type.*
*Store as `hypothesis-separation-matrix.md` in the run directory, or record equivalent fields in `decision_trace.jsonl`.*

---

## Task info

- **task_id**:
- **run_id**:
- **declared_evidence_surface**: `behavior-visible` | `test-visible` | `source-visible`
- **claim_type**: `binary/docs cleanroom` | `test-informed cleanroom` | `reference-source` | `reference-library wrapper`

---

## Suspected hidden state

What implementation detail cannot be observed from the current evidence surface?

> *(Examples: AST node type enum ordering, suffix tree traversal order, internal constant iota values, historically-fixed sort key, undocumented tie-break rule)*

---

## Candidate hypotheses

| ID | Hypothesis | Prior confidence |
|----|-----------|-----------------|
| H1 | | high / med / low |
| H2 | | high / med / low |
| H3 | | high / med / low |

---

## Probes run

Each probe must have a specific expected-signature difference between at least two competing hypotheses. Generic output-diff probes that do not shrink hypothesis count are noise — do not count them.

| Probe | Design rationale | Expected output if H1 | Expected output if H2 | Observed output | Hypothesis reduced? |
|-------|-----------------|----------------------|----------------------|----------------|---------------------|
| P1 | | | | | yes / no / unclear |
| P2 | | | | | yes / no / unclear |
| P3 | | | | | yes / no / unclear |

---

## Hypothesis reduction summary

After N probes, hypothesis space: **[original count] → [current count]**

---

## Decision

- [ ] **continue cleanroom** — hypothesis space is now manageable (≤ 3–4 hypotheses)
- [ ] **switch claim type** — 3+ probes run, `hypothesis_reduction` = none across all
- [ ] **needs more probe** — specify next discriminating probe:

---

## If switching claim type

- **New claim type**:
- **Rationale** (why this evidence surface is needed):
- **New `run_config.yaml` location**:
- **Original run card** (keep intact, do not modify):
