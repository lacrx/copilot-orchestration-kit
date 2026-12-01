# Copilot CLI orchestration kit

[PLAN.md](PLAN.md) is a plan that GitHub Copilot CLI agents can execute. It installs and tests a small orchestration kit in a repository:

- a rules file that says when to use a subagent and when not to;
- four custom agents: scout, worker, reviewer, planner;
- six skills that the human runs as slash commands: `/recon`, `/ship-change`, `/build-feature`, `/multi-review`, `/fix-loop`, `/weigh-options`.

Each task lists the files it owns, its dependencies, its steps and a check that proves it is done. A verification task tests every behaviour the docs leave unclear on your installed CLI.

Written for Copilot CLI v1.0.117 (2026-11-27). The CLI changes almost daily, so expect to adjust details.

## What v2 changes

v2 ports what we learned running the same pattern with Claude Code and pi:

- **Do it yourself by default.** A subagent pays only when it reads a lot and returns a little. Most tasks need none.
- **Skills, not a pipeline.** Each kind of work has a skill, so the human picks the route on purpose.
- **One writer at a time.** Scouts and reviewers run in parallel; writers never do.
- **The session agent runs every check itself.** A subagent's report is not proof.
- **Review ends in triage:** fix, leave or reject. Fix loops stop after 3 rounds.
- **One session per worktree.** Each change starts in a fresh worktree from `origin/main`, under one folder. Two Copilot settings stop worktrees from branching off HEAD. A verification check proves it.
- **No dependence on `/fleet`**, which can ignore custom agents ([copilot-cli #2261](https://github.com/github/copilot-cli/issues/2261)).

v2 drops v1's pipeline script, fleet templates, `implementer` and `test-writer` agents and the dynamic workflow. Task T5 removes them, with your approval, if they are installed.

## Use it

1. In your target repository, create a branch and save [PLAN.md](PLAN.md) as `docs/orchestration/PLAN.md`.
2. Follow the section "How a human starts it": one prompt per phase.

The raw file is at `https://raw.githubusercontent.com/lacrx/copilot-orchestration-kit/main/PLAN.md`.

## Safety defaults

- No `--yolo` or `--allow-all`. Shell access is granted per command with `shell(...)` rules.
- Every agent sets `strict-tools-list: true`. Scouts, reviewers and planners have no edit tool and no shell.
- No agent can launch another agent.
- Agents commit locally and never push.

Review the plan against your organisation's policy on AI tools before running it.
