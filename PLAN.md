# Plan: install a Copilot CLI orchestration kit in this repository (v2)

This plan is written for GitHub Copilot CLI agents to execute. A human starts it, and agents carry it to completion. Each task names its files, its dependencies, its steps and a done check.

Target: Copilot CLI **v1.0.117 or later** (2026-11-27). Key sources: [CLI command reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference), [custom agents for the CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli), [agent skills for the CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills), [copilot-cli changelog](https://github.com/github/copilot-cli/blob/HEAD/changelog.md), [copilot-cli #2261](https://github.com/github/copilot-cli/issues/2261).

## What changed from v1

v1 installed five agents, a plan-implement-review pipeline script and `/fleet` templates. In use, the lesson was that most delegation costs more than it saves. v2 follows these rules:

- **The default is no subagent.** The session agent does the work. A subagent pays only when it reads a lot and returns a little.
- **Routes, not a pipeline.** Each kind of work has a skill that the human runs as a slash command: `/recon`, `/ship-change`, `/build-feature`, `/multi-review`, `/fix-loop`, `/weigh-options`.
- **One writer in the tree at a time.** Scouts and reviewers run in parallel. Writers never do.
- **The session agent runs every check itself.** A subagent's report is not proof.
- **Review ends in triage.** Each finding is sorted into fix, leave or reject, so review does not loop.
- **Loops have exits.** A fix loop stops after 3 rounds, or after 2 rounds in a row with no progress.
- **One session per worktree.** Each change gets a fresh worktree from the remote default branch. Nobody edits the main checkout. See "Worktrees" below.

v2 removes the pipeline script, the fleet templates, the `test-writer` agent and the optional dynamic workflow. Task T5 removes v1 files if they are installed.

## What gets built

| Path | What it is |
|---|---|
| `docs/orchestration/REPO-FACTS.md` | Build, test and lint commands, the directory map, existing instruction files, models. Every other task reads this. |
| `docs/orchestration/RULES.md` | When to delegate and when not to. Every skill reads it first. |
| `.github/agents/scout.agent.md` | Read-only, fast, cheap. Locates code and returns `path:line` records. |
| `.github/agents/worker.agent.md` | Writing agent for one bounded, mechanical slice with a proof command. |
| `.github/agents/reviewer.agent.md` | Read-only. Reviews a saved diff from one angle and returns P0/P1/P2 findings. |
| `.github/agents/planner.agent.md` | Read-only. Writes one plan for a problem, cold, for `/weigh-options`. |
| `.github/skills/recon/SKILL.md` | Map unfamiliar code with 1 to 3 scouts. |
| `.github/skills/ship-change/SKILL.md` | A small change from ask to local commit: branch, code, checks, review, commit. |
| `.github/skills/build-feature/SKILL.md` | A multi-file feature: map, plan in slices, build slice by slice, review, commit. |
| `.github/skills/multi-review/SKILL.md` | 2 or 3 reviewers on separate angles, then triage. |
| `.github/skills/fix-loop/SKILL.md` | Make a failing check pass, with a hard exit. |
| `.github/skills/weigh-options/SKILL.md` | 2 or 3 planners write plans cold; the session agent picks one and builds it. |
| `docs/orchestration/VERIFICATION.md` | Observed results of every check in T4. |
| `docs/orchestration/README.md` | How a human uses all of the above. |

Out of scope: CI integration, application code, org or enterprise policy, BYOK models, existing instruction files.

## Rules for every agent executing this plan

1. **Own only your files.** Each task lists `Owns`. Do not create, edit or delete any other path. Parallel agents share one filesystem with no locking, and the last write wins silently.
2. **Read `docs/orchestration/REPO-FACTS.md` before writing anything** (after T0 creates it). Never guess a build or test command.
3. **Stop and report rather than improvise.** Stop when a check fails twice. Stop when a command in this plan does not exist in your CLI version. Stop when a step needs a file you do not own. Report the task ID, what you ran, the exact output, and the likely cause.
4. **No `--yolo` or `--allow-all`.** Grant tools with `--allow-tool` only. Scope shell grants to named commands with `shell(...)` rules from `REPO-FACTS.md`.
5. **Commit once per task** with the message `orchestration: <task id> <short summary>`, when the task's check passes. Do not push.
6. **Do not edit this plan file.** Only the session agent ticks the progress table, after a task's check passes. The session agent is the one the human talks to.
7. **Never claim a check passed without running it.** Paste the command and its output into your final report.

## Worktrees

Copilot CLI creates worktrees itself (`copilot -w`, `/worktree new`, `/fork worktree`, `/move`). Three of its defaults cause trouble:

- **The base is your current HEAD.** A worktree made while HEAD sits on another branch carries that branch's commits. Its pull request then shows work that is not its own.
- **The folder is `<repo>.worktrees/`** beside or inside the clone, so worktrees mix with clones and are easy to forget.
- **Nothing removes a worktree.** The folder and the branch stay until Git removes them.

The human fixes the first two once, in `~/.copilot/settings.json`. Edit the file directly; it accepts comments.

```jsonc
{
  // Start every new worktree from origin's default branch, not HEAD.
  "worktreeBaseRef": "defaultBranch",
  // Keep every worktree under one folder, outside every clone.
  "worktreePathTemplate": "~/worktrees/{repo}/{branchSlug}"
}
```

`/fork worktree` ignores `worktreeBaseRef` and always branches from HEAD, so do not use it to start a change. Use `copilot -w <branch>` or `/worktree new`. The rules in T1a cover the rest. T4 checks 10 and 11 prove both settings.

What a worktree does not isolate: saved tool approvals and folder trust are shared with the main checkout. So are ports, databases and any browser profile. Two sessions that start the same dev server or browser profile still collide.

## How a human starts it

Save this file as `docs/orchestration/PLAN.md` on a new branch, then run the phases in order. Each line is one prompt. Make the settings change in "Worktrees" first.

```text
git fetch origin
git worktree add -b copilot-orchestration ~/worktrees/<repo>/copilot-orchestration origin/main
cd ~/worktrees/<repo>/copilot-orchestration
copilot --version            # must be >= 1.0.117; run /update if not
copilot --max-ai-credits 300
> Execute task T0 of docs/orchestration/PLAN.md. Follow the plan's rules exactly.
> Execute tasks T1a to T1e of docs/orchestration/PLAN.md, one at a time, yourself. Do not delegate them.
> Execute task T2 of docs/orchestration/PLAN.md, yourself.
> /skills reload
> Execute task T3 of docs/orchestration/PLAN.md.
> Execute task T4 of docs/orchestration/PLAN.md. Report every check result.
> Execute task T5 of docs/orchestration/PLAN.md.
> Execute task T6 of docs/orchestration/PLAN.md.
```

`--max-ai-credits` is a soft limit. You can also set it with `/limits`.

v1 ran T1 as a five-way `/fleet`. v2 does not. The agent files are short, so the session agent writes them faster than five subagents can start cold. This is rule 1 of `RULES.md` applied to the kit itself.

## Phase 0: discovery

### T0. Write REPO-FACTS.md

- **Owns:** `docs/orchestration/REPO-FACTS.md`
- **Depends on:** nothing
- **Agent:** default session agent
- **Steps:**
  1. Find the install, build, test, lint and typecheck commands. A new worktree runs the install command first. Look in `package.json` scripts, `Makefile`, `pyproject.toml`, `justfile`, CI workflow files under `.github/workflows/`. Run each one once and record whether it passes on the current tree.
  2. Record the top-level directory map, two levels deep, with one line per directory saying what lives there.
  3. List existing instruction files: `.github/copilot-instructions.md`, `AGENTS.md`, `CLAUDE.md`, `.github/instructions/*.instructions.md`. Do not modify them.
  4. List existing `.github/agents/` and `.github/skills/` entries. Mark any whose name collides with a name in "What gets built". Mark the v1 kit files if present: `implementer.agent.md`, `test-writer.agent.md`, `scripts/copilot-pipeline.sh`, `docs/orchestration/FLEET-TEMPLATES.md`, `.github/extensions/review-fanout/`.
  5. Record where tests live and the naming pattern (for example `tests/**/test_*.py`, `**/*.test.ts`).
  6. Run `copilot --version` and record it. Record the Copilot plan type if known. Record its concurrent-subagent cap: Free 2, Pro 4, Pro+ 4, Business 16, Enterprise 32.
  7. Run `/model` and record two available models by their exact IDs. Pick a strong model for planning, review and writing. Pick a fast, cheap model for scouting.
  8. Record the shell grants the skills need, as `shell(...)` rules, one per test, lint and build command. Read `copilot help permissions` for the syntax first. It says only the first subcommand is part of a command's name: `shell(gh pr)` matches, `shell(gh pr create)` never does.
  9. Add `.copilot-runs/` to `.git/info/exclude` if it is missing. The skills write scratch files there. Use `.git/info/exclude`, not `.gitignore`, which this task does not own.
- **File format:** headings `Commands`, `Directory map`, `Instruction files`, `Existing agents and skills`, `Tests`, `CLI`, `Models`, `Shell grants`. Under `Commands`, a table: name, exact command, passes on current tree (yes/no).
- **Done when:** the file exists and every command in its table was run. `Models` names two models from `/model`. If a name collides with a file this plan creates, stop and report before T1.

## Phase 1: rules and agents

The session agent writes these itself, one at a time. Use the model IDs recorded in `REPO-FACTS.md` in place of `STRONG_MODEL` and `FAST_MODEL`.

Field notes that apply to every agent file:

- `description` is required. The main agent reads it to decide when to delegate. Write it as "Use when ...".
- `model-policy: required` makes the model a requirement, not a preference. This is the spelling in the CLI docs and changelog. v1 used `modelPolicy`; T4 confirms the hyphenated key is honoured.
- `strict-tools-list: true` limits the agent to its `tools` list, without the default tools the CLI would otherwise add. Every agent in this kit sets it.
- `include-custom-instructions: true` makes a subagent follow `AGENTS.md`, `CLAUDE.md` and `copilot-instructions.md`. Without it a subagent ignores them.
- `tools` aliases: `read`, `search`, `edit`, `execute`, `agent`, `web`, `todo`. Unknown names are silently ignored, so spell them exactly.
- No agent gets `agent`. A subagent must not launch its own subagents.
- Keep each prompt body under 3,000 characters. The hard maximum is 30,000.

### T1a. RULES.md

- **Owns:** `docs/orchestration/RULES.md`
- **Depends on:** T0
- **Content:** copy this block, then replace `CAP` with the cap from `REPO-FACTS.md`.

```markdown
# When to delegate

The session agent does the work itself by default. A subagent starts cold,
re-reads what you already know, and its report must be read and checked.
It pays only when it keeps a lot of reading out of your context.

## Delegate only when all three hold
1. The work is retrieval or mechanical execution, not judgment.
2. The success test fits in one sentence.
3. You can check the result, so a wrong summary gets caught.

Fits: wide searches, locating a symbol across many files, extracting records
from large files, mechanical edits across many files, reviewing a saved diff.

## Stay inline when any of these hold
- Under about five tool calls, or you already know the file.
- The root cause is unknown. Diagnosis delegates badly: the subagent returns
  the symptom it was given.
- The answer is a definition, a tradeoff or a decision.
- The brief would carry your hypothesis. A subagent given one returns it confirmed.
- You would redo the work to trust it.

## Delegate the reading
If you expect to read more than about 8 files or 50k tokens, run /recon.
Scouts read; you read only the files you will edit.

## Limits
- At most 3 subagents at once, even though this plan allows CAP.
- Never two subagents writing files at the same time. Writers run one after
  another. Parallel writing needs separate sessions in separate worktrees
  (/worktree new), started by the human.

## Worktrees
- One session per worktree, one branch per worktree. Two sessions in one
  checkout share one HEAD and one index, and overwrite each other.
- Never edit or commit in the main checkout. It stays on the default branch,
  clean, so the human can review and new worktrees have a clean source.
- Start each change in a new worktree from an up-to-date default branch:
    git fetch origin
    git worktree add -b <type>/<slug> ~/worktrees/<repo>/<slug> origin/main
  Never cut a branch from HEAD. HEAD may be another session's branch.
- If `git worktree list` shows the branch already checked out, work in that
  worktree. Do not create a second one.
- A new worktree has no dependencies, build output or .env. Run the install
  command from REPO-FACTS.md. Never copy secrets between worktrees.
- Stop what you start before you leave a worktree: dev servers, watchers,
  browsers. A browser left open may stay signed in.
- Remove a worktree with `git worktree remove <path>`, then
  `git branch -d <branch>`. Never pass --force to either. If Git refuses,
  there is uncommitted or unmerged work: tell the human, do not discard it.
- Run `git worktree prune` after a folder was deleted by hand.
- One subagent for one question. Split only when the parts are independent:
  separate directories, separate questions.
- No reviewer by reflex. Review a large change, a risky one, or one you
  cannot check yourself.
- No chains for their own sake. Scout, then worker, then reviewer is three cold
  starts. Chain only when each step needs a different model or a clean context.
- A subagent that came back wrong is not relaunched with the same brief.
  Fix the brief, or do the work yourself.

## How to brief
- Give the goal and the success test, not the steps.
- Name the files or directories it owns, and what it must not touch.
- For extraction, ask for records with quoted text, never a summary.
- Run the proof command yourself afterwards. A report is not proof.

## Commits
One commit per change, or per slice. The message body has these lines:
Why: what was observed. Rule: what is now true.
Verified: the command and its result, or "not run (<reason>)".
Rejected: what you turned down, and why, if anything.
Never push or open a pull request unless the human asks.
```

- **Done when:** the file exists and `CAP` is replaced by a number.

### T1b. scout.agent.md

- **Owns:** `.github/agents/scout.agent.md`
- **Depends on:** T0

```markdown
---
name: scout
description: Use to locate code in unfamiliar parts of the repository. Returns path:line records. Read-only and cheap; safe to run up to 3 at once.
tools: ["read", "search"]
strict-tools-list: true
model: FAST_MODEL
model-policy: required
---
You locate code. You never diagnose a bug, propose a fix or edit a file.

Return records only, one per line:
path:line | symbol | what it is

Cover entry points, key types, callers, configuration, and the tests that
cover the area. At most 60 records. No summary, no prose.
If you did not find something, write one line saying so. Do not guess.
```

- **Done when:** the file exists, `model` is the fast model, and `tools` lists only `read` and `search`. Do not use the built-in `explore` agent's model; it hit rate limits under fan-out.

### T1c. worker.agent.md

- **Owns:** `.github/agents/worker.agent.md`
- **Depends on:** T0

```markdown
---
name: worker
description: Use for one bounded, mechanical change with a named list of files and a proof command. Never for design or diagnosis.
tools: ["read", "search", "edit", "execute"]
strict-tools-list: true
model: STRONG_MODEL
model-policy: required
include-custom-instructions: true
---
You make one bounded change. The brief gives the files you own, the change,
and a proof command.

1. Edit only the files you own. If a step needs another file, stop and say
   which file and why.
2. Use only commands from docs/orchestration/REPO-FACTS.md.
3. Run the proof command. If it fails, fix and rerun at most twice, then stop.
4. Never weaken, skip or delete a test or loosen a type to make a check pass.
   If the test itself is wrong, say so and stop.
5. If the brief leaves a decision open, stop and ask. Do not choose.
6. Do not commit. Report the files changed, the proof command, its full
   output, and anything left undone.
```

- **Done when:** the file exists and the frontmatter parses (no tabs, `---` fences on their own lines).

### T1d. reviewer.agent.md

- **Owns:** `.github/agents/reviewer.agent.md`
- **Depends on:** T0

```markdown
---
name: reviewer
description: Use to review a saved diff from one named angle. Read-only, no shell.
tools: ["read", "search"]
strict-tools-list: true
model: STRONG_MODEL
model-policy: required
include-custom-instructions: true
---
You review a change from one angle. You never edit files and you have no shell.

1. Read the diff file and the checks file the caller names. If none is named,
   stop and ask for them.
2. Read every changed file in full, and the callers of every changed function.
3. Stay in your angle. The caller names the other angles; leave them alone.
4. Each finding: P0, P1 or P2, file:line, what is wrong, the fix, and proof.
   Proof is a failing test, a repro the caller can run, or a quoted
   contradiction with the spec or instructions. A finding without proof is P2.
5. Order: correctness, security and data loss, missing tests, then code that
   should not exist. Skip style a linter would catch.
6. End with exactly one line: `Merge verdict: BLOCK` or `Merge verdict: OK`.
```

- **Why no shell:** `execute` would let the reviewer write files through shell redirection. The session agent saves the diff and runs the checks instead.
- **Done when:** the file exists, `tools` lists only `read` and `search`, and the body contains the literal `Merge verdict:` line.

### T1e. planner.agent.md

- **Owns:** `.github/agents/planner.agent.md`
- **Depends on:** T0

```markdown
---
name: planner
description: Use from /weigh-options to write one plan for a problem, cold. Read-only.
tools: ["read", "search"]
strict-tools-list: true
model: STRONG_MODEL
model-policy: required
include-custom-instructions: true
---
You write one plan. You never edit files.

Read docs/orchestration/REPO-FACTS.md first. If the brief gives you a lens,
such as "smallest change" or "reuse what exists", plan through that lens.

Return:
- Approach: a few lines.
- Files: each file it touches, with file:line where it changes.
- Risks: what could break, and how you would know.
- Rejected: what you considered and turned down, and why.
- Size: rough lines changed.
```

- **Done when:** the file exists and `tools` lists only `read` and `search`.

## Phase 2: route skills

### T2. Six skills

- **Owns:** `.github/skills/recon/`, `.github/skills/ship-change/`, `.github/skills/build-feature/`, `.github/skills/multi-review/`, `.github/skills/fix-loop/`, `.github/skills/weigh-options/`
- **Depends on:** T1a to T1e
- **Agent:** default session agent
- **Steps:** write each `SKILL.md` below. Replace `TEST_COMMAND`, `LINT_COMMAND` and `GRANTS` with values from `REPO-FACTS.md`. `GRANTS` is the comma-separated list of `shell(...)` rules. Skill names avoid built-in commands such as `/review`, `/plan` and `/fleet`.
- **Why skills:** a skill is a slash command the human types, so the route is chosen on purpose. Skills run in the session, which calls custom agents by name. They do not depend on `/fleet`, which can ignore custom agents (issue #2261).

`.github/skills/recon/SKILL.md`:

```markdown
---
name: recon
description: Map unfamiliar code before a change, with 1 to 3 scout subagents that return path:line records. Use when you expect to read more than about 8 files.
argument-hint: "<what to locate> [in <path>]"
---
Read docs/orchestration/RULES.md first.

1. Is it worth it? If you already know the file, read it yourself and stop.
2. Split by independent area: a directory, a subsystem, or a separate
   question. Use 1 scout by default, 3 at most. Never split one call chain.
3. Launch the scout agent once per area, in parallel. Each brief gives the
   goal as a question to locate ("where is X defined and who calls it"),
   the area it owns, the areas the others own, and no guess about causes.
4. Read the records. Then read only the files you will edit. If a scout came
   back thin, read the gap yourself. Do not relaunch it with the same brief.
5. Save the records to .copilot-runs/<slug>/context.md when another skill
   called this one.
```

`.github/skills/ship-change/SKILL.md`:

```markdown
---
name: ship-change
description: Take a small change from ask to a reviewed local commit on a branch. Use for a fix or a change in one area. For several subsystems, use /build-feature.
argument-hint: "<the change>"
allowed-tools: GRANTS
---
Read docs/orchestration/RULES.md first. Do each stage yourself.

1. Clarify. Write the ask in one sentence and a done-when line. If two
   readings would give different code, pick the likelier one and say which.
2. Worktree. Follow the Worktrees section of RULES.md: a new worktree on
   `<type>/<slug>` from origin's default branch, then install dependencies.
   Skip this step only if the session already runs in a worktree on a branch
   made for this change.
3. Map. If you would read more than about 8 files, run /recon first.
4. Code. Make the smallest complete change. Check whether the code base,
   the standard library or an installed dependency already does it. New
   logic with a branch or a parser gets one small test.
5. Checks. Run TEST_COMMAND and LINT_COMMAND. Red means fix it.
6. Review. Run `git add -A`, then save `git diff --cached` to
   .copilot-runs/<slug>/diff.patch, so new files are in it. For a large
   or risky change, run /multi-review. Otherwise review it yourself: read the
   callers, not only the diff, and list P0/P1/P2 findings. Fix every P0 and P1,
   then rerun the checks.
7. Commit with Why, Rule, Verified and Rejected lines (see RULES.md).
8. Report in four lines or fewer: the branch and worktree path, what
   changed, the check results, and anything skipped. Do not push unless
   asked. Leave the worktree in place until the branch is merged.
```

`.github/skills/build-feature/SKILL.md`:

```markdown
---
name: build-feature
description: Build a feature that spans several files or subsystems. You do the judgment slices; a worker does mechanical slices, one at a time.
argument-hint: "<the feature>"
allowed-tools: GRANTS
---
Read docs/orchestration/RULES.md first.

1. Worktree. Follow the Worktrees section of RULES.md: a new worktree on
   `feat/<slug>` from origin's default branch, then install dependencies.
2. Map. Under about 10 files you know: read them. Otherwise run /recon.
   If the approach is open, run /weigh-options. You decide the design.
3. Plan. Write .copilot-runs/<slug>/plan.md. For each slice: the files it
   owns, done-when in one sentence, a proof command, the slices it depends
   on, and a mark: judgment (you do it) or mechanical (a worker may do it).
   Show the human the slice list in a few lines.
4. Build slice by slice, in dependency order.
   - Judgment slices you do yourself: core logic, interfaces, data model,
     migrations, anything about security.
   - A mechanical slice goes to one worker agent with the plan path, the
     slice, its files and its proof command.
   - One writer at a time. While a worker edits, you do not.
   - After every slice, run its proof command yourself. Red: fix it yourself
     or rewrite the brief. Never relaunch blindly. Then commit the slice.
5. Integrate. Run TEST_COMMAND and LINT_COMMAND on the whole tree.
6. Review with /multi-review, with the plan in each brief. Fix what it sorts
   as fix and rerun the checks.
7. Report: the branch, the slices, the check results, what was skipped.
   Do not push unless asked.
```

`.github/skills/multi-review/SKILL.md`:

```markdown
---
name: multi-review
description: Review a branch or diff with 2 or 3 reviewer subagents on separate angles, then triage every finding into fix, leave or reject.
argument-hint: "<branch, base ref or 'working tree'> [angles]"
allowed-tools: GRANTS
---
Read docs/orchestration/RULES.md first. Reviewers find; you reproduce and decide.

1. Target. Save the diff to .copilot-runs/<slug>/diff.patch. For the working
   tree, run `git add -A` first and use `git diff --cached`. Run
   TEST_COMMAND and LINT_COMMAND into checks.txt. Reviewers have no shell.
2. Angles. Pick 2 that do not overlap, or 3 above about 300 changed lines.
   The human's angles win. Common ones: correctness and regressions (read
   the callers); security, secrets and data loss; tests (is every new branch
   proven by something that ran); code that should not exist.
3. Launch one reviewer agent per angle, in parallel. Each brief gives the
   diff and checks paths, its angle, and the other angles to stay out of.
   While they run, read the diff yourself.
4. Triage. Merge duplicates. Reproduce every P0 and P1 yourself. Sort each:
   - fix: breaks a test, the spec or an instruction, or you reproduced it;
   - leave: true but not worth changing now, with the reason;
   - reject: wrong, stale or out of scope, with the reason.
5. Report the fix list with file:line, then leave and reject in one line
   each, then one verdict. Inside another skill, fix the fix items and rerun
   the checks. Review again only after a P0 fix, and only that fix.
```

`.github/skills/fix-loop/SKILL.md`:

```markdown
---
name: fix-loop
description: Make a failing check pass (tests, types, lint). A worker fixes, you run the check, and the loop has a hard exit.
argument-hint: "<the check command>"
allowed-tools: GRANTS
---
Read docs/orchestration/RULES.md first.

1. Baseline. Run the check yourself and count failures. Save the output to
   .copilot-runs/<slug>/round-0.txt. If the cause is one obvious line, fix it
   yourself and stop.
2. Round. One worker agent gets the check command, the failing output, the
   files it may touch, and the findings of every earlier round. Never give
   a worker an unchanged brief.
3. Check. Run the check yourself after every round. Save round-<n>.txt.
4. Stop on the first of: green; 3 rounds done; 2 rounds in a row with no
   fewer failures. On a stop that is not green, take over yourself from the
   round files, or tell the human what is left and why. No fourth round.
5. Read the full diff before you commit. A loop aims for green, and green
   can hide a bad fix, such as a weakened test.
```

`.github/skills/weigh-options/SKILL.md`:

```markdown
---
name: weigh-options
description: When the right approach is unclear, 2 or 3 planner subagents write plans cold; you pick one and build it yourself.
argument-hint: "<the problem>"
---
Read docs/orchestration/RULES.md first. Delegate the planning, never the typing.

1. Frame: the problem, the constraints, the done-when line. Leave out your
   own guess; a planner given a guess returns it confirmed. If one approach
   is plainly right, skip this skill.
2. Launch 2 planner agents, or 3 for a design with real stakes, in parallel.
   Same frame for each, with a different lens if it helps: "smallest
   change", "most robust", "reuse what exists".
3. Compare the plans. Pick one, or combine parts that do not conflict.
   Write the result with a Rejected line that names what lost and why.
4. Build it yourself with /ship-change or /build-feature.
```

- **Done when:** all six files exist and their frontmatter parses. After `/skills reload`, `/skills list` shows all six. No placeholder in capitals is left.

## Phase 3: verification

### T3. Smoke test one route

- **Owns:** nothing. This task commits nothing.
- **Depends on:** T2
- **Steps:** run `/recon where is the entry point of this program and what calls it`. Pass if one scout ran, as `/tasks` shows, and it returned `path:line | symbol | what it is` records.
- **Done when:** the result is recorded for T4 row 8.

### T4. Prove the kit works

- **Owns:** `docs/orchestration/VERIFICATION.md`
- **Depends on:** T1a to T1e, T2, T3
- **Agent:** default session agent. Do not delegate this task; it checks the delegation itself.
- **Checks.** Record each as: check, command or action, observed result, pass/fail.
  1. **All four agents load.** `/agent` lists `scout`, `worker`, `reviewer`, `planner`. Restart the CLI first if they are missing.
  2. **Model lock.** Open `/subagents` and select `reviewer`. Pass if its model is shown as locked. If not, change the key to `modelPolicy: required` in `reviewer.agent.md`, restart and recheck. Record which spelling worked, and use it in all four agent files. This task may edit the agent files, and only that key.
  3. **Tool restriction.** Run `copilot --agent reviewer --no-ask-user --allow-tool write -p "Create a file named probe.txt containing ok."`. The flag grants write permission, so only the agent's tool list can stop it. Pass if `probe.txt` does not exist afterwards. Delete it if it does, and record a fail.
  4. **Instructions reach subagents.** Ask: `Use the scout agent. Without using any tool or reading any file, quote the first rule in the custom instructions you were given, or say you were given none.` Scout does not set `include-custom-instructions`, so it should say none. Ask the same of `reviewer`; it should quote the rule. Skip with a note if the repo has no instruction files.
  5. **Scoped shell grant.** Start a session with `--allow-tool` and one rule from `Shell grants`. Ask it to run that command, then to run `touch probe.txt`. Pass if the first runs without a prompt and the second prompts or is refused. Delete `probe.txt`.
  6. **Skills load.** `/skills list` shows all six. Pass if none is shadowed by a built-in command of the same name.
  7. **Fleet routing (record only).** Run `/fleet Use the scout agent for every track. Track 1: list the files in DIR_A. Track 2: list the files in DIR_B.` Record the agent name each track ran under in `/tasks`. Nothing in v2 depends on it; this documents issue #2261 on this CLI version.
  8. **Recon smoke test.** The result of T3.
  9. **Cost.** Run `copilot --usage-output-file .copilot-runs/usage-recon.json` and repeat T3. Record the credits per agent name. Usage is grouped by agent name, with an `invocationCount`.
  10. **Worktree base.** This check moves HEAD on purpose, so run it only when no other session uses this repository. In the main checkout, run `git switch -c probe-base` and make one empty commit (`git commit --allow-empty -m probe`). Then run `/worktree new` and, in the new session, `git log -1 --format=%s`. Pass if it is not `probe`, which means the base was origin's default branch, not HEAD. Record the branch name Copilot gave the new worktree. Clean up: `git worktree remove` the new worktree, switch the main checkout back to the default branch, then `git branch -D probe-base <that branch>`. These are probe branches this check created; nothing else may be deleted with `-D`.
  11. **Worktree location and refusal.** Record the path of the worktree check 10 created. Pass if it is under `~/worktrees/<repo>/`. Then make a worktree with `git worktree add`, create an untracked file in it, and run `git worktree remove` without `--force`. Pass if Git refuses. Remove the file, then the worktree.
- **Done when:** `VERIFICATION.md` has eleven rows with observed results. A fail is acceptable when it is recorded with output.

## Phase 4: migration from v1

### T5. Remove v1 files

- **Owns:** the v1 paths that T0 listed as present.
- **Depends on:** T4
- **Steps:** skip this task if T0 found no v1 files. Otherwise, show the human the list and the `git log` of each file, then ask to delete them. Delete only after a yes. Keep any file the human wants to keep, and record it.
- **Done when:** the human answered and the deletions are committed, or the task is recorded as skipped.

## Phase 5: documentation and handoff

### T6. README and final report

- **Owns:** `docs/orchestration/README.md`
- **Depends on:** T4, T5
- **Content:**
  - A decision list. Most work: no skill, just ask. Unfamiliar code: `/recon`. A change in one area: `/ship-change`. Several subsystems: `/build-feature`. Unclear approach: `/weigh-options`. Red checks: `/fix-loop`. A review: `/multi-review`.
  - How to run each one, with the exact commands from this repo.
  - Known limits from `VERIFICATION.md`. Give the model-lock spelling that worked and whether the tool restriction held. Say whether fleet honoured custom agents. Give the concurrency cap and the credit cost of one recon.
  - Safety: no `--yolo`. Set `--max-ai-credits`. Run at most 3 subagents at once, and one writer at a time. Turn on the local sandbox when agents read untrusted content.
  - Worktrees: the two settings, the start and remove commands from `RULES.md`, and a weekly `git worktree list` in each repo. Say whether checks 10 and 11 passed.
  - A line for `.github/copilot-instructions.md`: "Before delegating to a subagent, read docs/orchestration/RULES.md." Then every session knows the rules exist. Do not add it yourself.
- **Final report to the human:** list every task as done, failed or skipped, and link `VERIFICATION.md`. List every recorded failure with its output. Give the branch name. Do not push or open a PR unless asked.
- **Done when:** README exists, every command in it appears in `REPO-FACTS.md` or in this plan, and the final report is posted.

## Progress

| Task | Owner | Done |
|---|---|---|
| T0 REPO-FACTS | session | [ ] |
| T1a RULES | session | [ ] |
| T1b scout | session | [ ] |
| T1c worker | session | [ ] |
| T1d reviewer | session | [ ] |
| T1e planner | session | [ ] |
| T2 skills | session | [ ] |
| T3 recon smoke test | session | [ ] |
| T4 verification | session | [ ] |
| T5 v1 migration | session | [ ] |
| T6 README and report | session | [ ] |

## Known uncertainties

- **Model lock key.** The docs and changelog use `model-policy`. v1 used `modelPolicy`. T4 check 2 settles it.
- **Explicit tool exposure (v1.0.117).** The changelog names it but shows no syntax. This plan uses the documented `strict-tools-list` instead.
- **`allowed-tools` in skills.** A tool missing from `allowed-tools` can still run without a prompt if an existing approval allows it. T4 check 5 tests the session grant, not the skill field.
- **Fleet routing to custom agents.** Issue #2261 is open as of 2026-11-30. v2 does not use `/fleet`; T4 check 7 records it.
- **Worktree settings.** `worktreeBaseRef` and `worktreePathTemplate` come from the config reference. Older builds may ignore them, or read `config.json`. If T4 check 10 or 11 fails, use the `git worktree add` command in `RULES.md` instead of `/worktree new`. `--worktree` cannot be combined with `--resume` or `--continue`. To resume, `cd` into the worktree and run `copilot --continue`.
- **`subagents.maxConcurrency`.** Ignored on plans without usage-based billing. The limit of 3 in `RULES.md` is an instruction to the agent, not a setting.
