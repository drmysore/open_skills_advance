---
name: kunchenguid-worktrees
description: Git worktree pool management for agent isolation. Manage worktrees without managing worktrees. From kunchenguid/treehouse (773 stars). Use when running parallel agents, isolating work, or managing multiple git branches simultaneously.
---

# kunchenguid-worktrees — Git Worktree Pool for Agent Isolation

Based on [kunchenguid/treehouse](https://github.com/kunchenguid/treehouse) (773 stars).
`treehouse` — manage a pool of reusable, isolated git worktrees so each agent gets its own environment instantly.

## Core Concept

Treehouse manages a **pool of git worktrees** per repository, stored under `~/.treehouse/`. Instead of cloning fresh or losing your build cache on every new worktree, Treehouse reuses existing ones with dependencies and build cache intact.

```
  treehouse
      |
      v
  Find repo root -> git fetch origin
      |
      v
  +-------------------------------------+
  |  Scan pool for available worktree   |
  |  (not leased, not in-use, not dirty)|
  +-------------------------------------+
      |
   Found?  yes -> Reset to latest default branch
        \  no  -> Create new worktree at latest default branch
         \     /
          v   v
  Spawn subshell in worktree (agent works here)
          |
          v
     exit subshell -> reset worktree, return to pool
```

## Key Techniques

### 1. Instant Isolation
`treehouse` drops you into a clean worktree with zero hassle. No cloning, no conflicts.

### 2. Reusable Pool
Worktrees are preserved when you're done, with dependencies and build cache intact, ready for the next agent.

### 3. Conflict-Free
Automatic detection of in-use worktrees. Your agents never step on each other's toes.

### 4. Detached HEAD
Worktrees use detached HEAD mode, reset to whichever of local or remote default branch is further ahead. No branch name conflicts.

### 5. Durable Leases
`treehouse get --lease` reserves a worktree as a persistent home without keeping a process inside it. Survives with zero processes running.

### 6. No Daemon
All operations are inline CLI commands. Pool state is a small on-disk file.

### 7. Safe Pruning
`treehouse prune` removes only idle worktrees whose HEAD is already merged into the default branch and whose working tree is clean.

## Install

```sh
# macOS / Linux
curl -fsSL https://kunchenguid.github.io/treehouse/install.sh | sh

# Windows (PowerShell)
irm https://kunchenguid.github.io/treehouse/install.ps1 | iex

# Go
go install github.com/kunchenguid/treehouse@latest

# Nix
nix run github:kunchenguid/treehouse
```

## Usage Pattern for Agents

```sh
# Basic: get a worktree and work in it
cd myproject
treehouse          # drops you into an isolated worktree subshell
# ... do work, run agents ...
exit               # returns worktree to pool

# Leasing: reserve a worktree for a persistent agent home
path=$(treehouse get --lease)
# $path is the leased worktree's absolute path

# Check pool status
treehouse status

# Release a lease
treehouse return /path/to/worktree

# Clean up stale worktrees (dry run first)
treehouse prune
treehouse prune --yes   # actually remove

# Destroy a specific worktree
treehouse destroy /path --yes
```

## CLI Reference

| Command | Description |
|---------|-------------|
| `treehouse` | Get a worktree and open subshell |
| `treehouse get --lease` | Durably lease without subshell |
| `treehouse status` | Show pool status |
| `treehouse return [path]` | Release lease, return to pool |
| `treehouse prune` | Dry-run removal of stale worktrees |
| `treehouse destroy <path>` | Dry-run removal of one worktree |
| `treehouse init` | Create default config |

## Integration with Vibe Coding IDEs

Add to your AGENTS.md:
```
When running parallel agents or isolated tasks, use `treehouse` to get a clean worktree.
Each agent should work in its own treehouse worktree to avoid conflicts.
```

## Firstmate Integration

Firstmate (the crew orchestrator) uses treehouse for disposable worktrees per crewmate task. Each crewmate gets its own isolated treehouse worktree.

## Source

- Repo: https://github.com/kunchenguid/treehouse
- Docs: https://kunchenguid.github.io/treehouse/
- License: MIT
