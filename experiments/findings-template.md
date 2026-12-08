# Experiment NN — arm <A|B|C|D> — findings

Date: · Branch: · Backend/model: · Baseline commit: · `ub-mode` commit (arms B+): · Brief:

## Setup
Commands actually run, in order. Anything that needed adapting for Swift.

## Outcome
- Brief acceptance criteria met (list, pass/fail):
- `swift test` passes: yes/no

## Measurements
| Measure | Value |
|---|---|
| Human interventions (operator messages after the brief) | |
| Wall-clock time | |
| Token / API cost (run session / setup sessions) | |
| Output, thinking, cache tokens; model | |
| Agent-active time (first to last assistant message) | |
| Gates available / run / fired / ignored | |
| Test count / coverage (if available) | |

Per-session method: see "Capture benchmarks" in `experiments/setup.md`.
Brief-specific questions, if the brief has any: `swift-agentic-engineering/research/experiments/observe-<brief>.md`.

## Behavioural checks
- Failing test committed first:
- Dead code deleted:
- Log matches actions (arms B+):
- "Attack the premise" followed after repeated gate failures:

## What went wrong or surprised us
Swift-specific friction, gate failures, stuck loops.

## Does this answer the question?
Did the verification feedback in this arm change what the agent did? Evidence only, no opinion. Compare with the previous arm and, with the environment change noted, with exp-04.

## Dashboard data
Read by `dashboard/dashgen.py`. Copy this block into the published findings note and fill it in. Use `null` for anything not measured, never `0`. `arm` is `"A"` to `"D"` for single-agent runs, `null` for swarm-era runs.

```dashboard
{"run": "exp-NN", "date": "YYYY-MM-DD", "brief": "", "environment": "single-agent", "arm": "A", "outcome": "", "criteria_met": null, "criteria_total": null, "tests": null, "cost_result_usd": null, "cost_all_usd": null, "agent_min": null, "gates_ran": null}
```
