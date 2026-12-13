# autobuild

> **Point it at a backlog. Walk away. Come back to merged PRs.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](pyproject.toml)
[![Runtime deps: 1](https://img.shields.io/badge/runtime%20deps-1%20(PyYAML)-brightgreen.svg)](pyproject.toml)
[![CI](https://github.com/christurgeon/autobuild/actions/workflows/ci.yml/badge.svg)](https://github.com/christurgeon/autobuild/actions/workflows/ci.yml)

autobuild drains a human-curated backlog toward a **`GOAL`** by spawning fresh, isolated
Claude Code sessions in parallel git worktrees — each one **plans, self-reviews, implements,
runs your checks**, then opens a PR or auto-merges. Every session starts from a clean
context; all state lives in **files and git**, so a run is disposable and crash-safe: kill it
mid-flight and re-run, and it recovers from the files alone.

For the workflow that led to this tool, read [Vibe Coding with Guardrails](https://christurgeon.com/blog/vibe-coding-with-guardrails#letting-the-loop-run-itself).

<!-- Demo: a real autobuild run fanning out across worktrees and draining the backlog.
     Recorded token-free against the repo's stub agent (real orchestration, canned edits). -->
![autobuild draining a backlog in parallel worktrees](docs/demo.gif)

## How it works

```
GOAL.md       <- you write this. The north star. Rarely changes.
tasks/        <- one .md per task, each with a unique `id`. Humans own it; agents append follow-ups.
.autobuild/   <- machine state. Safe to delete; rebuilt from tasks/ + git.
```

The session contract (plan -> review -> implement -> `result.json`) is packaged with
autobuild and staged into each session's directory. To customize it, put your own copy in
`.autobuild/CONTRACT.md`. Your project's own `CLAUDE.md` stays yours: sessions read it as
project conventions. Your `checks` reach each session verbatim through its prompt.

1. The **scheduler** atomically claims up to `max_parallel` unblocked tasks.
2. Each gets a **fresh Claude session in its own git worktree** — it plans, self-reviews,
   implements, runs your checks, commits, and writes a `result.json`.
3. The **reaper** re-runs your `checks` against that worktree (*trust, but verify*) and, only
   if they pass, marks the task `done` — opening a PR or auto-merging per config.
4. Failures block the task and keep the branch; timeouts retry on a fresh branch. Repeat
   until the backlog drains.

A worked run and the internals are in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Quick start

```bash
# 1. Install the CLI (uv-managed; provisions Python 3.11+ for you):
uv tool install .         # the `autobuild` command — or run ad hoc: uv run autobuild <command>

# 2. Scaffold a backlog in your project:
cd ~/my-big-project
autobuild init            # lays down GOAL.md, tasks/, .autobuild/config.yml

# 3. Write GOAL.md + a few tasks/, then commit them (run refuses a dirty base tree):
git add -A && git commit -m "autobuild backlog"

# 4. Drain it:
autobuild run             # schedule -> spawn -> verify -> integrate, until done
autobuild status          # task + session state at any time
```

> **New here?** [`examples/quotes-api/`](examples/quotes-api/) is a complete worked backlog —
> a `GOAL.md` plus six tasks with a real dependency graph — to read or copy into a fresh repo.

`autobuild init` also installs four **Claude Code Skills** that help you *author and operate* a
backlog interactively — `autobuild-author-goal`, `autobuild-plan-backlog`, `autobuild-configure`,
and `autobuild-triage`. Run Claude Code in your project and they trigger on what you ask. Each
carries a guard so a spawned single-task session never invokes one, and re-running `init` won't
clobber a skill you've edited.

## Commands

| Command | What it does |
|---|---|
| `autobuild init` | Copy `GOAL.md`, `tasks/`, and `.autobuild/config.yml` into the current project, and install the authoring skills under `.claude/skills/`. |
| `autobuild doctor` | Preflight the environment (`claude` on PATH, git identity, base branch, disk, `gh` auth, task files, contract, `.gitignore` coverage): PASS/WARN/FAIL report, exits non-zero on any FAIL. `run` enforces the critical checks itself. |
| `autobuild run` | Run the outer loop: schedule → spawn sessions in worktrees → reap. Repeats until done. Exit codes are listed below. |
| `autobuild status` | Print every task's status and any in-flight sessions. |
| `autobuild reap` | One-shot: collect finished sessions, update tasks, open PRs / merge per config. |
| `autobuild clean` | Remove finished worktrees and stale session dirs. |

### `run` exit codes

| Code | Meaning |
|---|---|
| 0 | The run ended and every task in `tasks/` is `done` (the backlog is complete). |
| 1 | Refused: the project is not initialized (run `autobuild init`), another `run` holds the run lock, or `run` was started inside a session. |
| 2 | Invalid config, failed preflight, dirty base tree, or a halt (base-branch leak, base not checked out, failed merge undo). |
| 3 | The run ended and at least one task is not `done`. |
| 130 / 143 | Stopped by SIGINT / SIGTERM (see below). |

Exit 0 means the backlog is complete. Any task that is not `done` at run end gives exit 3:
`blocked`, `timeout`, an `invalid` task file, a task stuck on a missing, cyclic or duplicated
dependency, a `review` task, or `todo` work left by `rate_limited`, a budget cap, or
`max_iterations`. A task blocked by an earlier run also gives exit 3, because the backlog is
not complete. A halted run keeps exit 2 and an interrupted run keeps 130 / 143. stderr names
the first 10 tasks that are not `done`; `autobuild status` shows all of them. So
`autobuild run && deploy` deploys only a complete backlog. `autobuild reap` still exits 0
unless it halts (exit 2).

### Stopping a run

Press **Ctrl-C once** (or send `SIGTERM`) for a graceful stop: autobuild kills every running
session (one shared `kill_grace_seconds`), re-queues their tasks to `todo` **without** using
timeout-retry budget, writes `.autobuild/run-summary.json` (reason `interrupted`), and exits
130 (SIGINT) or 143 (SIGTERM). A session that already finished keeps its result; the next
`autobuild run` verifies and integrates it. Press **Ctrl-C again** to skip the grace and kill
at once; a third Ctrl-C kills autobuild itself (the next `run` recovers the state).

Ctrl-C also reaches checks and `git` commands autobuild runs itself. A check or merge that
fails during shutdown is left for the next run instead of blocking the task. Two narrow cases
remain: a Ctrl-C that lands while a session's worktree is being created blocks that task
("worktree creation failed"), and in `pr` mode a `git push` killed mid-flight marks the task
`done` with the branch kept locally and no PR.

### Rate limits

If a session stops on a Claude usage or rate limit, autobuild re-queues its task to `todo`
(no timeout-retry budget used), stops claiming new work, lets running sessions finish, and ends
the run with reason `rate_limited`. `run-summary.json` lists the limited tasks with the limit
type and reset time when known, and `notify_command` gets one `rate_limited` event. Run
`autobuild run` again after the limit resets. Detection uses only the CLI's own structured
stream-json signals; a limit it does not recognize falls back to the old behavior (`blocked`).

## Configuration

Everything lives in `.autobuild/config.yml` — the `model`, `max_parallel`, the `checks` to
run, the `integration` mode (`pr` / `auto-merge` / `branch`), timeouts and retries, a whole-run
budget, and a generic `notify_command` hook. It's validated at load, so a bad value fails fast.
See the annotated reference in **[docs/CONFIGURATION.md](docs/CONFIGURATION.md)**.

## ⚠️ Security — read before running unattended

By default a session runs with `--dangerously-skip-permissions` and **no sandbox**, inheriting
this machine's git credentials and network — safe *only* when those are disposable (a sandbox VM
or no-push credentials). autobuild fences what it can — it strips push tokens from the session
env, keeps each session in its worktree, and refuses to integrate a commit that escaped onto your
base branch — but **the only real isolation is a disposable VM**. Read
**[docs/SECURITY.md](docs/SECURITY.md)** before an unattended run.

## Why not just `/loop`?

The Claude Code `/loop` skill is the fastest way to try the *inner* loop with zero setup (see
[`docs/loop-lite.md`](docs/loop-lite.md)) — but it runs inside **one growing session** (context
rot on long builds) and can't fan out to parallel worktrees. autobuild keeps each iteration a
**fresh, disposable process** and runs several at once. Prototype with `/loop`; drain a backlog
with autobuild.

## Development

```bash
uv sync          # create the venv (Python 3.11+) and install deps
uv run pytest    # full suite — unit tests + a token-free e2e loop against a stub `claude`

# Opt-in: drive ONE real `claude -p` task end-to-end (spends tokens, needs a login).
# Never run by pytest/CI — run it by hand after changing the session contract or spawn:
uv run python tools/live_smoke.py
```

## License

MIT
