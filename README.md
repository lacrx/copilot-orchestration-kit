# Copilot CLI orchestration kit

[PLAN.md](PLAN.md) is a plan that GitHub Copilot CLI agents can execute. It installs and tests a small orchestration kit in a repository:

- five custom agents (planner, implementer, reviewer, test-writer, scout);
- a script that runs plan, implement and review stages in order;
- three `/fleet` prompt templates;
- an optional dynamic workflow that runs reviews in parallel.

Each task lists the files it owns, its dependencies, its steps and a check that proves it is done. Before the plan relies on any behavior the docs leave unclear, a verification task tests it on your installed CLI.

Written for Copilot CLI v1.0.117 (2026-11-27). The CLI changes almost daily, so expect to adjust details.

## Use it

1. In your target repository, create a branch and save [PLAN.md](PLAN.md) as `docs/orchestration/PLAN.md`.
2. Follow the section "How a human starts it": one prompt per phase.

The raw file is at `https://raw.githubusercontent.com/lacrx/copilot-orchestration-kit/main/PLAN.md`.

## Safety defaults

- No `--yolo` or `--allow-all`. Tools are granted with `--allow-tool`.
- Agents commit locally and never push.
- Review agents have no edit tool and no shell.

Review the plan against your organisation's policy on AI tools before running it.
