---
name: kunchenguid-git-safety
description: Git push safety gate with AI-driven validation pipeline. Kill all the slop. Raise clean PR. From kunchenguid/no-mistakes (5.4k stars). Use when pushing code, creating PRs, or gating agent work.
---

# kunchenguid-git-safety — Git Push Safety Gate

Based on [kunchenguid/no-mistakes](https://github.com/kunchenguid/no-mistakes) (5.4k stars).
`git push no-mistakes` — a local git proxy that validates every push through an AI-driven pipeline before it reaches the real remote.

## Core Concept

Put a local git proxy in front of your real remote. Push to `no-mistakes` instead of `origin`, and it spins up a disposable worktree, runs an AI-driven validation pipeline (review → test → docs → lint), forwards the branch only after every check passes, and opens a clean PR automatically.

```
        your branch
            |  git push no-mistakes
            v
   +------------------------------------------+
   |  disposable worktree — your work stays   |
   |  review -> test -> docs -> lint -> PR    |
   +------------------------------------------+
            |  every check green
            v
        clean PR, opened for you
```

## Key Techniques

### 1. Non-blocking Pipeline
The pipeline runs in an isolated worktree without disrupting your work. Each step either passes or stops with a finding.

### 2. Agent-Agnostic
Works with `claude`, `codex`, `rovodev`, `opencode`, `pi`, `copilot`, or `acp:<target>` via `acpx`, with ordered fallbacks.

### 3. Agent-Native Skill
`/no-mistakes` lets your coding agent do a task and gate it, or gate existing committed work. The pipeline applies safe fixes automatically and escalates judgment calls to you.

### 4. Three Trigger Paths
- **`git push no-mistakes`** — explicit Git path, push committed branch to gate remote
- **`no-mistakes`** — TUI, runs after making changes (no commit needed)
- **`/no-mistakes`** — agent skill, tell coding agent to do task + gate it

### 5. Human Stays in Charge
Auto-fix or review findings, your call. Nothing reaches the push target until every check is green.

## Install

```sh
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/kunchenguid/no-mistakes/main/docs/install.sh | sh

# After install, initialize in your repo:
cd your-repo
no-mistakes init
```

## Usage Pattern for Agents

When the user wants to gate work before pushing:

```sh
# Agent workflow:
# 1. Do the work on a branch
# 2. Push through the gate
git push no-mistakes my-branch

# 3. Review findings in the TUI
no-mistakes

# Or use the agent skill:
# "/no-mistakes fix the login bug" — does the work AND gates it
# "/no-mistakes" — gates already-committed work
```

## Integration with Vibe Coding IDEs

Add to your AGENTS.md or CLAUDE.md:
```
Before pushing any code, use `git push no-mistakes` instead of `git push origin`.
If no-mistakes is not initialized, run `no-mistakes init` first.
```

## For Fork Contributors

```sh
no-mistakes init --fork-url git@github.com:your-fork/repo.git
```

## Pipeline Steps (configurable)

1. **Review** — AI code review for bugs, style, security
2. **Test** — run the test suite
3. **Docs** — check documentation coverage
4. **Lint** — run linters and formatters
5. **Push** — forward to real remote
6. **PR** — open clean PR automatically
7. **CI** — watch CI and auto-fix failures

## Agent Integration

The `/no-mistakes` skill is auto-installed by `no-mistakes init`. It uses a non-interactive TOON interface (`no-mistakes axi`) for the same approval flow.

## Source

- Repo: https://github.com/kunchenguid/no-mistakes
- Docs: https://kunchenguid.github.io/no-mistakes/
- License: MIT
