# Cross-Benchmark Failure Taxonomy

This taxonomy is shared across benchmark work. Benchmark-specific files may add local details, but should map back to these categories where possible.

## Required Fields

For each failure record, capture:

- `benchmark`
- `run_id`
- `task`
- `outcome`
- `failure_type`
- `evidence_paths`
- `observed_symptom`
- `likely_cause`
- `scaffold_fix`
- `claim_boundary`
- `transferable`

## Categories

| Failure type | Definition | Typical evidence | Transferability |
|---|---|---|---|
| `spec_incomplete` | Agent did not know a required behavior or acceptance condition. | Missing probe, unknown edge case, hidden behavior mismatch. | High |
| `implementation_bug` | Spec was known, but code/action was wrong. | Candidate differs from oracle on a confirmed behavior. | Medium |
| `verifier_false_positive` | Local verifier passed but official eval or stronger diff failed. | `verified_complete` with reward 0 or eval failure. | High |
| `verifier_false_negative` | Local verifier failed but official eval would pass or did pass. | Local stop condition too strict. | Medium |
| `proxy_verifier` | Verifier checked an indirect proxy instead of the task requirement. | Checked file exists, process running, non-empty output. | High |
| `probe_bug` | Probe script tested the wrong thing or used the wrong invocation. | Oracle/candidate not run under comparable conditions. | High |
| `oracle_mismatch` | The supposed oracle was not equivalent to benchmark oracle conditions. | Different flags, env, path, input format, or version. | High |
| `command_executor_bug` | Scaffold changed command semantics. | Heredoc broken, multiline script split, quoting altered. | High |
| `budget_exhaustion` | The run hit turn, time, token, or cost limits. | Max turns, timeout, partial work. | Medium |
| `command_timeout` | A single shell command exceeded the harness per-command time limit. Distinct from `budget_exhaustion` — the outer agent budget was not the binding constraint; the agent issued a blocking command (server start, slow compilation, training loop) without backgrounding. | Harbor per-command 300s limit; agent exits mid-task. | High (scaffold-fixable for blocking-pattern cases) |
| `domain_knowledge_gap` | Task requires specialized knowledge not supplied by model/tools. | Repeated wandering, wrong algorithm family. | Low to medium |
| `harness_packaging` | Submission failed due to build, tarball, executable name, or path issue. | Compile script failure, missing executable, wrong archive layout. | High |
| `infrastructure_transient` | External system failure unrelated to task reasoning. | API error, Docker failure, network hiccup. | Low |
| `forbidden_source_risk` | Run may have used disallowed source, internet, decompilation, or leakage. | Contaminated trace or unclear evidence boundary. | High for reporting, low for scaffold |
| `claim_boundary_risk` | Result may be true but described with the wrong claim label. | Reference-source result described as agent solve. | High |

## Terminal-Bench Mapping

Terminal-Bench examples from `v3-gemini31`:

- `verifier_false_positive`: `verified_complete` but official reward 0.
- `proxy_verifier`: checked file existence, process liveness, or non-empty output.
- `command_executor_bug`: multiline bash blocks split line by line.
- `budget_exhaustion`: 40-turn cap or Harbor timeout.
- `domain_knowledge_gap`: path tracing, MIPS, bioinformatics, cryptanalysis variants.
- `command_timeout`: agent issued blocking command (server start, slow build) without `&` or `timeout`; Harbor killed it at 300s. First observed as a class in v4. 14 affected tasks. Distinct from `budget_exhaustion`.
- `infrastructure_transient`: Docker/runtime/API errors.

Local evidence:

- `D:/dev/ai/terminal-bench/knowledge/failure-taxonomy.md`
- `D:/dev/ai/terminal-bench/knowledge/run-lessons.jsonl`

## ProgramBench Mapping

ProgramBench cleanroom examples should map as:

- `spec_incomplete`: missing binary behavior or edge case.
- `probe_bug`: probe does not match official invocation or input contract.
- `oracle_mismatch`: oracle binary built or invoked differently from candidate.
- `implementation_bug`: candidate differs from confirmed oracle behavior.
- `verifier_false_positive`: local replay passed but official eval failed.
- `harness_packaging`: bad `compile.sh`, missing executable, bad tarball.
- `forbidden_source_risk`: reference source was read during a cleanroom claim.
- `claim_boundary_risk`: reference-source control confused with cleanroom result.

Local evidence:

- `D:/dev/ai/programbench/cleanroom/TRACE_SCHEMA.md`
- `D:/dev/ai/programbench/AGENT_CONTEXT_FROM_TBENCH.md`

## Reporting Rule

Do not collapse all failures into "model failed." First decide whether the failure came from:

```text
task understanding
-> scaffold execution
-> verifier design
-> implementation
-> harness/packaging
-> benchmark/oracle boundary
-> model/domain capability
```

Only the last category is primarily a model capability claim.
