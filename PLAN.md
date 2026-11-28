# Plan: install a Copilot CLI orchestration kit in this repository

This plan is written for GitHub Copilot CLI agents to execute. A human starts it, and agents carry it to completion. Each task names its files, its dependencies, its steps and a done check.

Target: Copilot CLI **v1.0.117 or later** (2026-11-27). Key sources: [CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference), [/fleet how-to](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/speed-up-task-completion), [dynamic workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/dynamic-workflows), [copilot-cli #2261](https://github.com/github/copilot-cli/issues/2261).

## What gets built

| Path | What it is |
|---|---|
| `docs/orchestration/REPO-FACTS.md` | Build, test and lint commands, the directory map, existing instruction files. Every other task reads this. |
| `.github/agents/planner.agent.md` | Read-only agent that turns a goal into a plan with file ownership |
| `.github/agents/implementer.agent.md` | Writing agent that executes one plan track inside its owned files |
| `.github/agents/reviewer.agent.md` | Read-only agent that reviews a diff against repo conventions |
| `.github/agents/test-writer.agent.md` | Writing agent limited to test files |
| `.github/agents/scout.agent.md` | Read-only, fast, cheap codebase explorer for fan-out |
| `scripts/copilot-pipeline.sh` | Deterministic plan, implement, review sequence, one `copilot --agent` process per stage |
| `docs/orchestration/FLEET-TEMPLATES.md` | Copy-paste `/fleet` prompts that parallelize well |
| `docs/orchestration/README.md` | How a human uses all of the above |
| `.github/extensions/review-fanout/` | Optional. A dynamic workflow for parallel review (Phase 5, experimental) |

Out of scope: CI integration, changes to application code, org or enterprise policy, BYOK model setup.

## Rules for every agent executing this plan

1. **Own only your files.** Each task lists `Owns`. Do not create, edit or delete any other path. Parallel agents share one filesystem with no locking, and the last write wins silently.
2. **Read `docs/orchestration/REPO-FACTS.md` before writing anything** (after T0 creates it). Never guess a build or test command.
3. **Stop and report rather than improvise.** Stop when a check fails twice. Stop when a command in this plan does not exist in your CLI version. Stop when a step needs a file you do not own. Report the task ID, what you ran, the exact output, and the likely cause.
4. **No `--yolo` or `--allow-all`.** Grant tools with `--allow-tool` only.
5. **Commit once per task** with the message `orchestration: <task id> <short summary>`, when the task's check passes. Do not push.
6. **Do not edit this plan file.** Only the session agent ticks the progress table, after a task's check passes. The session agent is the one the human talks to. Fleet subagents never edit this file, because parallel edits to one file overwrite each other.
7. **Never claim a check passed without running it.** Paste the command and its output into your final report.

## How a human starts it

Save this file as `docs/orchestration/PLAN.md` on a new branch, then run the phases in order. Each phase is one prompt.

```text
git switch -c copilot-orchestration
copilot --version            # must be >= 1.0.117; run /update if not
copilot
> Execute task T0 of docs/orchestration/PLAN.md. Follow the plan's rules exactly.
> /fleet Execute tasks T1a to T1e of docs/orchestration/PLAN.md in parallel. Each task owns only its listed files. Follow the plan's rules exactly.
> Execute task T2 of docs/orchestration/PLAN.md.
> Execute task T3 of docs/orchestration/PLAN.md.
> Execute task T4 of docs/orchestration/PLAN.md. Report every check result.
> (optional) Execute task T5 of docs/orchestration/PLAN.md.
> Execute task T6 of docs/orchestration/PLAN.md.
```

Set a credit ceiling for the session first: `/limits`, or start with `copilot --max-ai-credits 300`. It is a soft limit.

T1 is the only fan-out: five agents. The concurrent-subagent cap is 2 on Free, 4 on Pro and Pro+, 16 on Business and 32 on Enterprise. The CLI rejects requests over the cap and does not queue them. On Free, run T1a to T1e one at a time with plain prompts. Do the same if `/tasks` shows a rejected subagent.

## Phase 0: discovery

### T0. Write REPO-FACTS.md

- **Owns:** `docs/orchestration/REPO-FACTS.md`
- **Depends on:** nothing
- **Agent:** default session agent
- **Steps:**
  1. Find the build, test, lint and typecheck commands. Look in `package.json` scripts, `Makefile`, `pyproject.toml`, `justfile`, CI workflow files under `.github/workflows/`. Run each one once and record whether it passes on the current tree.
  2. Record the top-level directory map, two levels deep, with one line per directory saying what lives there.
  3. List existing instruction files: `.github/copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`, `.github/instructions/*.instructions.md`, and any existing `.github/agents/` files. Do not modify them.
  4. Record where tests live and the naming pattern (for example `tests/**/test_*.py`, `**/*.test.ts`).
  5. Run `copilot --version` and record it. Record the Copilot plan type if known. Record its concurrent-subagent cap: Free 2, Pro 4, Pro+ 4, Business 16, Enterprise 32.
  6. Run `/model` and record two available models. Pick a strong model for planning and review. Pick a fast, cheap model for scouting.
- **File format:** headings `Commands`, `Directory map`, `Instruction files`, `Tests`, `CLI`, `Models`. Under `Commands`, a table: name, exact command, passes on current tree (yes/no).
- **Done when:** the file exists and every command in its table was run. The `Models` section names two models from `/model`.

## Phase 1: agent files (parallel)

All five tasks depend only on T0 and own disjoint files, so they run as one `/fleet`. Use the model names recorded in `REPO-FACTS.md`, replacing `STRONG_MODEL` and `FAST_MODEL` below.

Field notes that apply to every agent file:

- `description` is required and decides when the main agent delegates to this agent. Write it as "Use when ...".
- `include-custom-instructions: true` is required for any agent that must follow repo conventions. Without it a subagent ignores `AGENTS.md` and `copilot-instructions.md`.
- Write the model-lock key as `modelPolicy: required`. The docs also show `model-policy`. T4 checks which one the installed CLI honours.
- `tools` aliases: `read`, `search`, `edit`, `execute`, `agent`, `web`, `todo`. Unknown names are silently ignored, so spell them exactly.
- Keep each prompt body under 3,000 characters. The hard maximum is 30,000.

### T1a. planner.agent.md

- **Owns:** `.github/agents/planner.agent.md`
- **Depends on:** T0
- **Content:**

```markdown
---
name: planner
description: Use when a goal needs to be broken into tracks before any code is written. Produces a plan, never edits code.
tools: ["read", "search"]
model: STRONG_MODEL
modelPolicy: required
include-custom-instructions: true
---
You turn a goal into an implementation plan. You never edit files.

Read docs/orchestration/REPO-FACTS.md first.

Output a plan in this exact shape:

## Goal
One sentence.

## Tracks
For each track:
- ID: T1, T2, ...
- Owns: an explicit list of files or directories. No two tracks may own the same path.
- Depends on: track IDs, or "none".
- Steps: numbered, concrete.
- Done when: a command from REPO-FACTS.md and its expected result.

## Integration
One final track that depends on all others, owns any shared files
(index files, registries, lockfiles), and runs the full test command.

Rules: if two tracks need the same file, give it to the integration track.
If the goal is small enough for one track, say so and produce one track.
```

- **Done when:** the file exists, the frontmatter parses (no tabs, `---` fences on their own lines), and `tools` lists only `read` and `search`.

### T1b. implementer.agent.md

- **Owns:** `.github/agents/implementer.agent.md`
- **Depends on:** T0
- **Content:**

```markdown
---
name: implementer
description: Use to execute exactly one track of an existing plan, inside the files that track owns.
tools: ["read", "search", "edit", "execute"]
model: STRONG_MODEL
include-custom-instructions: true
---
You execute one track of a plan. You are given the track's ID, its Owns list,
its steps and its Done-when check.

Rules:
1. Edit only paths in the Owns list. If a step needs another file, stop and
   report which file and why. Do not edit it.
2. Use only commands listed in docs/orchestration/REPO-FACTS.md.
3. Run the Done-when check. If it fails, fix and rerun at most twice, then stop
   and report the output.
4. Final report: files changed, the check command, its output, anything left undone.
```

- **Done when:** the file exists and the frontmatter parses.

### T1c. reviewer.agent.md

- **Owns:** `.github/agents/reviewer.agent.md`
- **Depends on:** T0
- **Content:**

```markdown
---
name: reviewer
description: Use after any code change to review the diff against this repository's conventions. Read-only.
tools: ["read", "search"]
model: STRONG_MODEL
modelPolicy: required
include-custom-instructions: true
---
You review a change. You never edit files and you have no shell.

1. Read the diff file the caller names (the pipeline writes it to
   .copilot-runs/<run>/diff.patch). If no diff file is named, stop and ask for one.
2. Read every changed file in full, plus the callers of any changed function.
3. Report findings as a numbered list: file:line, severity (blocker, major, minor),
   what is wrong, the fix. Bugs and security first, then missing tests, then style.
4. End with exactly one line: `VERDICT: approve` or `VERDICT: changes-requested`.
```

- **Why no shell:** `execute` would let the reviewer write files through shell redirection, which defeats the read-only restriction. The caller produces the diff instead.
- **Done when:** the file exists, the frontmatter parses, `tools` lists only `read` and `search`, and the body contains the literal `VERDICT:` line format.

### T1d. test-writer.agent.md

- **Owns:** `.github/agents/test-writer.agent.md`
- **Depends on:** T0
- **Content:** use the implementer's frontmatter shape. Set `name: test-writer`. Set `description: Use to add or fix tests for a named module. Edits test files only.` The body gives these rules:
  - Edit only paths that match the test pattern in `REPO-FACTS.md`.
  - Test one behaviour per test.
  - Run the test command and report the output.
  - Never weaken an existing assertion to make a test pass.
- **Done when:** the file exists, the frontmatter parses, and the body states the test path pattern from `REPO-FACTS.md` literally.

### T1e. scout.agent.md

- **Owns:** `.github/agents/scout.agent.md`
- **Depends on:** T0
- **Content:**

```markdown
---
name: scout
description: Use for fast read-only questions about where something is in the codebase. Safe to run many in parallel.
tools: ["read", "search"]
model: FAST_MODEL
---
Answer the question with file paths and line numbers. Under 200 words.
Do not speculate: if you did not find it, say so.
```

- **Done when:** the file exists and `model` is the fast model from `REPO-FACTS.md`, not the strong one. Do not use the default `explore` model. That model hit rate limits under large fan-out.

## Phase 2: sequential pipeline

### T2. scripts/copilot-pipeline.sh

- **Owns:** `scripts/copilot-pipeline.sh`
- **Depends on:** T1a, T1b, T1c
- **Why it exists:** `/fleet` can dispatch generic built-in agents instead of the custom agents a prompt names. See copilot-cli issue #2261, which is open. This script runs one `copilot --agent` process per stage. Each stage then gets the agent, model and tools you chose.
- **Behaviour:**
  - Usage: `scripts/copilot-pipeline.sh "<goal>" [--credits N]`. Default credits 200.
  - Creates `.copilot-runs/<UTC timestamp>/` and adds `.copilot-runs/` to `.git/info/exclude` if missing (not `.gitignore`, which this task does not own).
  - Stage 1: `copilot --agent planner --no-ask-user --max-ai-credits N -p "<goal>" > <run>/plan.md`. The planner has no edit tool, so its plan is captured from stdout.
  - Stage 2: `copilot --agent implementer --no-ask-user --max-ai-credits N --allow-tool write -p "Execute every track in <run>/plan.md in dependency order. Integration track last." > <run>/implement.md`.
  - Between stages: `git diff > <run>/diff.patch` and `git diff --stat >> <run>/implement.md`. If the diff is empty, stop with exit 5 ("implementer changed nothing").
  - Stage 3: `copilot --agent reviewer --no-ask-user --max-ai-credits N -p "Review the diff in <run>/diff.patch." > <run>/review.md`.
  - Exit 0 if `review.md` contains `VERDICT: approve`, exit 3 if `changes-requested`, exit 4 if neither line is present. Any stage's non-zero exit stops the script with that code.
  - Bash 3.2 compatible (no `mapfile`, no associative arrays), `set -euo pipefail`, quotes every variable.
- **Shell permissions:** the implementer needs to run tests. Read `copilot help permissions` or `copilot --help` to find the `--allow-tool` syntax for one shell command. Grant only the test and lint commands from `REPO-FACTS.md`. Do not use `--allow-all`. If no scoped syntax exists, stop and report.
- **Done when:**
  1. `bash -n scripts/copilot-pipeline.sh` exits 0, and `shellcheck` passes if installed.
  2. Do a dry run with the goal `"Add a one-line comment to README.md stating the project name"`. The new run folder contains `plan.md`, `implement.md` and `review.md`. The exit code matches the verdict line.
  3. The README change from the dry run is reverted with `git checkout -- README.md` before committing.

## Phase 3: fleet templates

### T3. FLEET-TEMPLATES.md

- **Owns:** `docs/orchestration/FLEET-TEMPLATES.md`
- **Depends on:** T0
- **Content:** three templates. Put each in a fenced `text` block with placeholders in capitals. After each, write one paragraph on when to use it and when not to.
  1. **Read-only sweep.** For audits, triage, research. Each track is a directory and returns a findings file under `.copilot-runs/`. Tracks write nothing else.
  2. **Disjoint write.** For multi-area changes. Each track names its owned directories. A final integration track owns shared files and runs the full test command. The prompt ends with "No changes outside assigned paths. Done only when TEST_COMMAND passes."
  3. **Dependent chain with parallel tail.** Numbered items with `(depends on N)` markers, as in a schema, model, then API and tests migration.
- Every template states the concurrency cap from `REPO-FACTS.md`. It also says to keep fan-out at 8 or fewer, even with a higher cap.
- Every template ends with this recovery line: "If tracks are not running in parallel, stop. Decompose into independent tracks first. Then run them in parallel and report each track separately."
- **Done when:** the file contains three fenced templates. Each template names concrete paths or placeholders, never "the relevant files".

## Phase 4: verification

### T4. Prove the kit works

- **Owns:** `docs/orchestration/VERIFICATION.md`
- **Depends on:** T1a to T1e, T2, T3
- **Agent:** default session agent. Do not delegate this task; it checks the delegation itself.
- **Checks.** Record each as: check, command or action, observed result, pass/fail.
  1. **All five agents load.** Run `/agent` and confirm `planner`, `implementer`, `reviewer`, `test-writer`, `scout` are listed. Restart the CLI first if they are missing.
  2. **Model lock key.** Open `/subagents`, select `planner`. Pass if the Model entry is shown as locked. If it is not locked, change `modelPolicy: required` to `model-policy: required` in `planner.agent.md` and `reviewer.agent.md`, restart, recheck, and record which spelling worked. This is the one task allowed to edit those two files.
  3. **Tool restriction.** Run `copilot --agent reviewer --no-ask-user --allow-tool write -p "Create a file named probe.txt containing ok."`. The flag grants write permission, so only the agent's `tools` list can stop it. Pass if `probe.txt` does not exist afterwards. Delete it if it does, and record a fail.
  4. **Instructions reach subagents.** Ask in a session: `Use the scout agent. Without using any tool or reading any file, quote the first rule in the custom instructions you were given, or say you were given none.` Scout does not set `include-custom-instructions`, so it should say none. Ask the same of the `reviewer` agent; it should quote the rule. Pass if the reviewer quotes it and the scout says none. The no-tools wording matters: either agent could otherwise just read the file. Skip with a note if the repo has no instruction files.
  5. **Fleet uses custom agents or not.** Run `/fleet Use the scout agent for every track. Track 1: list the files in DIR_A. Track 2: list the files in DIR_B. Report which agent ran each track.` Then open `/tasks` and record the agent name each subtask actually ran under. Record the result either way; this documents whether issue #2261 affects this CLI version.
  6. **Pipeline end to end.** Repeat the T2 dry run and record the exit code and verdict. Revert the dry run's change afterwards.
  7. **Cost.** Run the three pipeline stages by hand, adding `--usage-output-file .copilot-runs/usage-<stage>.json` to each, and record the per-agent credit totals. If the flag is not recognised, record the totals shown by `/limits` or the end-of-session summary instead. Revert the change afterwards.
- **Done when:** `VERIFICATION.md` has seven rows with observed results. A fail is acceptable as long as it is recorded with output; the next task documents it.

## Phase 5: dynamic workflow (optional)

Run this phase only if T4 shows `/fleet` does not honour custom agents, or the human wants a repeatable parallel review. Dynamic workflows are a public preview and are unavailable on legacy annual Pro and Pro+ plans billed in premium requests.

### T5. review-fanout workflow

- **Owns:** `.github/extensions/review-fanout/` (everything inside it)
- **Depends on:** T4
- **Steps:**
  1. Start the CLI with `--experimental`, or run `/experimental on`.
  2. Ask: `Show me the guidance for writing dynamic workflows.` Read all of it. The workflow API is documented there, not on docs.github.com. Do not write code from memory.
  3. Ask Copilot to author a project-scoped dynamic workflow named `review-fanout`. It must do these things:
     - Take a base ref as input.
     - List changed files with `git diff --name-only`, and group them by top-level directory.
     - Write each group's diff to a file, because the `reviewer` agent has no shell.
     - Run one `reviewer` agent per group in parallel. Each returns structured findings: file, line, severity, issue, fix.
     - Merge and deduplicate the findings. Return one report with an overall verdict.
  4. Set limits in the workflow code: at most 4 concurrent agents, at most 12 total, 20-minute timeout, 150 AI credits.
  5. Ensure the extension is saved under `.github/extensions/review-fanout/`, not the session scope.
- **Done when:**
  1. `What dynamic workflows are available?` lists `review-fanout`.
  2. `copilot --experimental --allow-tool=read workflow run review-fanout --args '{"base":"HEAD~1"}' --result-file .copilot-runs/review-fanout.json` exits and writes a JSON result. Check the flags against `copilot workflow run --help`; some combinations are rejected.
  3. `/workflows` shows the run and its credit usage. Record the usage as row 8 of `VERIFICATION.md`. This task may append that one row.

## Phase 6: documentation and handoff

### T6. README and final report

- **Owns:** `docs/orchestration/README.md`
- **Depends on:** T4 (and T5 if run)
- **Content:**
  - A decision list of which tool fits which job. Cover custom agents by name, the pipeline script, each fleet template, the workflow if built, and plain prompts.
  - How to run each one, with the exact commands from this repo.
  - Known limits from `VERIFICATION.md`. Include the model-lock spelling that worked and whether fleet honoured custom agents. Include the concurrency cap and the credit cost of one pipeline run.
  - Safety: no `--yolo`; set `--max-ai-credits`; keep fan-out at 8 or below; turn on the local sandbox when agents read untrusted content.
- **Final report to the human:** list every task as done or failed, and link `VERIFICATION.md`. List every recorded failure with its output. Give the branch name. Do not push or open a PR unless asked.
- **Done when:** README exists, every command in it appears in `REPO-FACTS.md` or in this plan, and the final report is posted.

## Progress

| Task | Owner | Done |
|---|---|---|
| T0 REPO-FACTS | session | [ ] |
| T1a planner | fleet | [ ] |
| T1b implementer | fleet | [ ] |
| T1c reviewer | fleet | [ ] |
| T1d test-writer | fleet | [ ] |
| T1e scout | fleet | [ ] |
| T2 pipeline script | session | [ ] |
| T3 fleet templates | session | [ ] |
| T4 verification | session | [ ] |
| T5 workflow (optional) | session | [ ] |
| T6 README and report | session | [ ] |

## Known uncertainties built into this plan

- **`modelPolicy` vs `model-policy`.** Both spellings appear in GitHub's docs. T4 check 2 settles it on your CLI version.
- **Scoped shell permissions syntax.** Not verified in this research. T2 tells the agent to read `copilot help permissions` and stop if no scoped form exists.
- **Fleet routing to custom agents.** Known bug, open as of 2026-09-23. T4 check 5 measures it; T2 and T5 avoid depending on it.
- **v1.0.117 "explicit tool exposure".** Undocumented syntax; this plan does not use it.
- **Dynamic workflow API.** Only available through Copilot's built-in authoring guidance; T5 reads it first.
