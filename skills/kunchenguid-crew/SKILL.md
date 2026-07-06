---
name: kunchenguid-crew
description: Multi-agent crew orchestration — talk to one agent, ship with a crew. From kunchenguid/firstmate (916 stars). Use when running multiple agents in parallel, managing agent fleets, or coordinating multi-task work.
---

# kunchenguid-crew — Multi-Agent Crew Orchestration

Based on [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate) (916 stars).
`firstmate` — talk to one agent (the first mate), and it runs a crew of autonomous agents for you.

## Core Concept

You talk to a single agent — the first mate — and it spawns autonomous agents in a visible session backend (tmux by default), giving each a clean git worktree via treehouse, supervising them to completion, and handing you finished PRs, approved local merges, or standalone investigation reports.

```
            you (the captain)
                  |  chat: requests, decisions, "merge it"
                  v
 +------------------------------------+
 | firstmate            (this agent)  |
 | reads projects/ + firstmate routes |
 | writes guarded backlog/briefs      |
 +---+----------+----------+---------+
     | backend sends / status files   |
     v          v          v
 +--------+ +--------+ +--------+
 |fm-task1| |fm-task2| |fm-taskN|   tmux windows
 |crewmate| |crewmate| |crewmate|   one autonomous agent each
 +---+----+ +---+----+ +---+----+
     v          v          v
  treehouse worktree (isolated git worktree)
     |
     +-- ship: PR/local merge -> teardown
     +-- scout: report -> relay findings -> teardown
```

## Key Techniques

### 1. One Liaison
You talk only to the first mate. It dispatches, supervises, escalates only real decisions, and reports plain outcomes.

### 2. Visible Crew
Every crewmate works in its own tmux window (or herdr/zellij tab, cmux workspace, Orca terminal) you can watch or type into.

### 3. Disposable Worktrees
Each task runs in a clean treehouse git worktree, so parallel work on one repo never collides.

### 4. Two Task Shapes
- **Ship tasks** — deliver a change (PR or local merge)
- **Scout tasks** — investigate, plan, reproduce, or audit and leave a report

### 5. Explicit Project Modes
Each project ships via `no-mistakes`, `direct-PR`, or `local-only`, with an optional `+yolo` autonomy flag.

### 6. Event-Driven, Zero-Token Supervision
A bash watcher sleeps on the fleet and wakes the first mate only when something needs you.

### 7. Restart-Proof
All state lives on disk and in the active session backend. Kill the session anytime and the next one reconciles and carries on.

### 8. Optional Secondmates
Persistent domain supervisors that run from isolated firstmate homes with their own state, projects, and session lock.

## Quick Start

```sh
gh auth login
git clone https://github.com/kunchenguid/firstmate
cd firstmate && claude   # launch your harness; AGENTS.md takes over

# Then just talk:
> ahoy! look at my github project xyz, then fix the flaky login test and add dark mode

# firstmate checks toolchain, clones project, spawns two crewmates.
# Minutes later:
  PR ready for review, captain: https://github.com/you/xyz/pull/42
  (fix flaky login test - risk: low - CI green)

> alright merge it
```

## Built-in Skills

| Skill | What it does |
|-------|-------------|
| `/afk` | Enter away-mode: sub-supervisor handles routine wakes, escalates only captain-relevant events |
| `/updatefirstmate` | Self-update the running firstmate and secondmates |
| `/stow` | Sweep session for uncaptured knowledge, route to disk, file undone next steps |

## Agent Integration Pattern

When you need to orchestrate multiple agents:
1. Clone firstmate and launch your harness there
2. The first mate reads `AGENTS.md` and becomes the crew orchestrator
3. Talk naturally — "fix X, investigate Y, plan Z"
4. First mate spawns crewmates in tmux windows with isolated worktrees
5. Crewmates use `no-mistakes` for safe pushing, `treehouse` for isolation
6. First mate brings you finished PRs, reports, and decisions

## Integration with Vibe Coding IDEs

Add to your AGENTS.md:
```
For multi-task work, use the firstmate pattern: one coordinating agent spawns
autonomous crewmates in isolated treehouse worktrees, supervised by an
event-driven watcher that only wakes the coordinator for real decisions.
```

## Source

- Repo: https://github.com/kunchenguid/firstmate
- Docs: https://github.com/kunchenguid/firstmate/tree/main/docs
- License: MIT
