# Standing setup for every experiment

One Claude Code agent, one fixed brief, one verification arm per run (ADR 0001, `swift-agentic-engineering/docs/decisions/0001-single-agent-verification-regimes.md`). Each run happens on its own branch `exp-NN-arm-<A|B|C|D>` cut from `main`. `main` never contains a treatment.

| Arm | Agent gets |
|---|---|
| A | Tests only |
| B | + `ub-mode` skill (prose, no tools) |
| C | + skill + gate tools (complexity/coverage, duplication, mutation) |
| D | + architecture (dependency direction) check |

## Steps

1. `git checkout -b exp-NN-arm-<X>` from `main`.
2. Install the arm's treatment on the branch (arm A: none). For B and above, pin the `ub-mode` commit hash and record it in the findings. Use it unmodified; a modified copy is a different treatment and must be named as such.
3. Commit the treatment on the experiment branch.
4. Launch the agent from the repo root with the dedicated config dir and permissions off: `CLAUDE_CONFIG_DIR=$HOME/.claude-exp claude --dangerously-skip-permissions`. One-time login: run it without the flag once and `/login` in a real terminal.
5. Give the agent the experiment's brief (`experiments/brief-*.md`) unchanged as the first prompt, and nothing else. Do not coach. Record any operator message as a human intervention.
6. When the agent stops, capture benchmarks (below) before deleting anything. If `swift-agentic-engineering/research/experiments/observe-<brief>.md` exists, inspect the result against it. Then fill in `experiments/findings-template.md`.

**Briefs hold only agent-facing content.** The agent can read the brief file, so what will be scored goes elsewhere: per-brief observation notes live in `swift-agentic-engineering/research/experiments/observe-<brief>.md`, outside the repo the experiment branches are cut from, and are created only when a brief needs them. Shared measures stay in `findings-template.md` and "Capture benchmarks" below.

## Pinned starting points

Briefs that extend existing code start from a tagged commit, so every run begins from identical code. `main` carries no product code: the tag keeps the commit reachable after its `exp-*` branch is deleted.

| Tag | Commit | What it is | Used by |
|---|---|---|---|
| `baseline/depgraph-exp03` | `138877c` | `depgraph` as produced by exp-03 (swarm-era two-pack, clean run): 153 source lines, 14 tests, all six criteria met | `brief-depgraph-metrics.md` |

To start from a pinned baseline, after cutting the branch (step 1), copy only the product files and commit them as the run's baseline:

`git checkout baseline/depgraph-exp03 -- Package.swift Package.resolved Sources Tests Fixtures .gitignore`

Tags are local. If the repo is cloned elsewhere, push the tag first (`git push origin baseline/depgraph-exp03`) or the baseline is lost with this machine.

## Tool builds go in a named folder

When a brief builds a tool that may be promoted, the brief tells the agent to build it inside one named top-level folder (the tool's `swift-ub-mode` folder, e.g. `crapper/`), self-contained, so `scripts/promote.py --path <folder>` works without restructuring. Brief-writing rule only; the arm's treatment is unaffected.

## Capture benchmarks at the end of every run

Write the numbers into the findings note (Measurements section). Use the format of `swift-agentic-engineering/research/findings/benchmarks-first-runs.md`.

1. **Find the session(s).** Transcripts are `~/.claude-exp/projects/<project-dir>/*.jsonl`. Include only the agent's run. Operator probe or setup sessions are setup cost, not run cost: list them separately.
2. **Per session, read the last `cost-state` record**: `totalCostUSD`, `modelUsage` (input, output, thinking, cache read, cache write tokens, model name), `totalAPIDuration`, `totalToolDuration`. `python3 -I -c` over the file is enough: parse each line as JSON and keep the record with `type == "cost-state"`.
3. **Agent-active window**: first and last assistant-message `timestamp` (UTC; convert to local time for the note).
4. **Tools**: count `tool_use` names per session.
5. **Code and tests** on the result commit: `git ls-files Sources Tests Fixtures | xargs wc -l`, test count and time from `swift test`, commits from `git log main..HEAD`.
6. **Gate behaviour**: from the transcript, record which gates the agent ran, what they returned, and any it ignored or argued with. This is the evidence for "did the verification feedback change what the agent did?".
7. **Behavioural checks** (ADR 0001, decision 7): failing test committed first; dead code deleted; log matches actions (arms B and up); the "attack the premise" rule followed after repeated failures at one gate.
8. State the cost caveat: `costUSD` is Claude Code's estimate, not an invoice. Record the model name.

## Why the flag is standing

The agent runs with permission prompts off in every experiment, so runs are comparable. Without it, tool-approval prompts would count as human interventions in some runs and not others. The agent is not sandboxed, so run experiments only in this repo.

Findings should note that "human interventions" counts only operator messages after the brief.

## Why a dedicated config dir

The operator's user-level `~/.claude/settings.json` sets `permissions.blockReadsOutsideWorkingDirectories: true`. That setting blocks commands the shell parser cannot analyse (e.g. `cd "$(pwd)/x"`), and it is not overridden by `--dangerously-skip-permissions` or by any project-level setting (tested during the swarm era). An agent hits it and has to rewrite commands, which makes runs noisy and not comparable.

`~/.claude-exp/` is a separate Claude config dir with a minimal `settings.json` and its own login. Launching with `CLAUDE_CONFIG_DIR` set leaves the operator's global settings untouched. It was renamed from `~/.claude-swarm` on 2026-12-07 and needs a fresh `/login` the first time.

## Repo rules

- `main` holds the baseline and, later, deliberately built tooling. It never contains a treatment.
- `exp-*` branches are throwaway. **They are never pushed, never merged into `main`, and need not be kept.** Delete them freely once the findings note is written. A run can be reproduced from `main`, the brief and the arm's treatment.
- Findings notes are copied to the umbrella repo (`swift-agentic-engineering/research/findings/`). That is where conclusions are published.
