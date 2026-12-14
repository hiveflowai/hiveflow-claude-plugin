---
description: Use the Hiveflow CLI on the user's own machine — installing it, connecting an account, running local workers and cron passes, and mirroring a terminal session to the Hiveflow web and mobile apps. Use when the user asks how to install or configure the Hiveflow CLI, set up a worker locally, run the tickets pipeline, or connect a terminal session to Hiveflow.
---

# The Hiveflow CLI

The CLI (`@hiveflow/cli`, MIT) is what runs on the user's machine: it holds the
repos, the git worktrees and the local agents. The MCP tools reach the platform;
the CLI reaches the laptop. Work that touches files, branches or pull requests
happens there.

Install with `npm install -g @hiveflow/cli@2.1.0` (a native binary for
macOS, Linux and Windows). Entry points: `hiveflow`, `hive`, `hf`, `flow`.
From 2.1.0 the CLI starts in `safe` mode and workers only run with the list
the user approved.

Verify what is installed before instructing the user — versions and available
commands change:

```bash
hiveflow --version
hiveflow -p "/help"
```

## What it does

- **Routes to AI CLIs** — infers the task type and suggests the best installed
  one (Claude Code, Gemini, Codex, Aider): `/tools`, `/use`, `/route`, `/health`.
- **Runs its own agent** — a tool-use loop against the provider API with
  permissions, sessions, hooks, skills and MCP: `/agent`, `/plan`,
  `/permissions`, `/sessions`, `/mcp`.
- **Runs workers** — local agents watching kanban boards, on cron.
- **Tickets → PR** — `/tickets setup`, `/tickets`, `/fix <id>`,
  `/tickets watch`, `/tickets cron on|off|status`.
- **Remote control** — mirrors the terminal session into the Hiveflow web and
  mobile apps, so the user can keep talking to the same session from a phone.

## Permissions stay with the user

Never start the CLI, its agent, a worker or another AI CLI on the user's
behalf with approvals turned off: no `--yes`, no `auto` routing mode, and no
flag of the external CLI that skips its permission prompts. Do not suggest
those flags as a default either.

When a task needs the CLI, tell the user the exact command and let them run
it in their own terminal, where every mutating step asks them first. For a
first look without changes, `hiveflow agent --plan "<task>"` explores
read-only.

If a CLI command "does nothing" inside a script, the usual reason is that it
needs approval and there is no terminal to ask in: the fix is to run it
interactively, not to switch approvals off.

## Setting up a worker

`/worker add` walks through it: pick the board, pick the trigger and result
columns, write the playbook (or have it generated), choose the cadence, and
optionally enable the cron. The worker then reports a heartbeat that makes it
visible in the board's worker panel and to the `list_workers` MCP tool.

The user sets up and starts workers themselves; do not run `/worker add`,
`/worker allow`, `/tickets cron on` or `/tickets watch` for them.

A worker runs without a terminal, so it only does what is on the list the user
approved once on that machine with `/worker allow <name>`: read, search and
edit files in its working folder, plus the exact commands they added. Anything
else is denied, and until the list is approved the worker takes no cards. If a
worker "does nothing", check `/worker show <name>` for its permissions and
tell the user which exact command it is missing; let them add it. Three things worth telling the
user up front: the worker only runs while that machine is on, it acts on that
machine with the permissions the user gives it there, and its playbook is what
decides quality — a vague playbook produces vague work.

## Which side to use

Use the **MCP tools** to read and change what lives in the platform: flows,
boards, cards, worker state. Use the **CLI** when the task needs the user's
filesystem: repositories, branches, tests, pull requests. A `cli_agent` node in
a flow is the bridge — it lets a cloud flow delegate a step to that machine.
