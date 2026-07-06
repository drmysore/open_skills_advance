---
name: kunchenguid-overnight
description: Overnight autonomous agent loop with incremental commits. Never wake up empty-handed. From kunchenguid/gnhf (3k stars). Use when running long autonomous agent sessions, overnight work, or continuous improvement loops.
---

# kunchenguid-overnight — Overnight Autonomous Agent Loop

Based on [kunchenguid/gnhf](https://github.com/kunchenguid/gnhf) (3k stars).
`gnhf` ("good night, have fun") — an orchestrator that keeps your agents running while you sleep, making one small, committed, documented change per iteration towards an objective.

## Core Concept

```
                    +-------------+
                    |  gnhf start |
                    +------+------+
                           v
                +----------------------+
                |  validate clean git  |
                |  create/use branch   |
                +----------+-----------+
                           v
              +----------------------------+
              |  build iteration prompt    |<--------------+
              |  (inject notes.md context) |               |
              +------------+---------------+               |
                           v                               |
              +----------------------------+               |
              |  invoke agent              |               |
              |  (non-interactive mode)    |               |
              +------------+---------------+               |
                           v                               |
                    +-------------+                        |
                    |  success?   |                        |
                    +--+------+---+                        |
                  yes  |      |  no                        |
                       v      v                            |
              +----------+  +-----------+                  |
              |  commit  |  | reset or  |                  |
              |  append  |  |  repair   |                  |
              | notes.md |  +-----+-----+                  |
              +----+-----+        |                        |
                   |              |                        |
                   |   +----------+                        |
                   v   v                                   |
              +------------+    yes   +----------+         |
              | 3 consec.  +--------->|  abort   |         |
              | failures   |          +----^-----+         |
              | or perm.   +---------------+               |
              | error?     |                               |
              +-----+------+                               |
                 no |                                      |
                    +--------------------------------------+
```

## Key Techniques

### 1. Incremental Commits
Each successful iteration is a separate unsigned git commit. You can cherry-pick or revert individual changes. If `git commit` fails, gnhf preserves uncommitted work and asks the next agent iteration to repair it.

### 2. Failure Handling
- Failed iterations rolled back with `git reset --hard`
- Commit failures preserve uncommitted work for repair
- Agent-reported failures proceed to next iteration immediately
- Retryable hard agent errors use exponential backoff
- Permanent errors (low credit) abort immediately

### 3. Runtime Caps
- `--max-iterations` — stops before next iteration
- `--max-tokens` — can abort mid-iteration
- `--stop-when` — ends loop when natural-language condition is met

### 4. Shared Memory
The agent reads `notes.md` (built up from prior iterations) to communicate across iterations.

### 5. Live Terminal Title
Interactive runs keep terminal title updated with live status, token totals, and commit count.

### 6. Exit Summary
Every run ends with a permanent summary: elapsed time, branch, iterations, tokens, diff stats, notes/log paths, review commands.

### 7. Agent-Agnostic
Works with Claude Code, Codex, Rovo Dev, OpenCode, GitHub Copilot CLI, Pi, or ACP targets.

### 8. Parallel Worktrees
```sh
gnhf --worktree "implement feature X" &
gnhf --worktree "add tests for module Y" &
gnhf --worktree "refactor the API layer" &
```

## Install

```sh
npm install -g gnhf

# Or from source:
git clone https://github.com/kunchenguid/gnhf.git
cd gnhf && pnpm install && pnpm run build && pnpm link --global
```

## Usage

```sh
# Overnight run
gnhf "reduce complexity of the codebase without changing functionality"

# Bounded run
gnhf "improve test coverage" --max-iterations 10 --max-tokens 5000000

# Direct on current branch with auto-push
gnhf --current-branch --push "keep improving this app"

# Parallel runs with worktrees
gnhf --worktree "implement feature X" &
gnhf --worktree "add tests for module Y" &

# Stop when condition met
gnhf "fix all TODO items" --stop-when "all TODOs are resolved"
```

## Agent Skill

The npm package includes an agent-facing skill at `skills/gnhf/SKILL.md`:
- **Hands-Off mode** — bounded overnight work
- **Companion mode** — outer agent steers and reviews a long-running GNHF run

## Integration with Vibe Coding IDEs

Add to your AGENTS.md:
```
For long-running autonomous work, use `gnhf`:
- Start with `gnhf "objective" --max-iterations N`
- Each iteration commits on success, rolls back on failure
- Agents communicate across iterations via notes.md
- Wake up to a branch full of clean, committed work
```

## Source

- Repo: https://github.com/kunchenguid/gnhf
- License: MIT
