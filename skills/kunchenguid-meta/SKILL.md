---
name: kunchenguid-meta
description: Master installer and aggregator for all kunchenguid techniques — git safety, worktrees, crew orchestration, AXI ecosystem, overnight loops, IssueOps, and generative shell. From kunchenguid (former L8 at Meta/Microsoft/Atlassian, 2.5k followers). Use when you want to pull ALL kunchenguid techniques at once or bootstrap a complete agent-native development workflow.
---

# kunchenguid-meta — Complete Kun Chen Technique Suite

Master aggregator for all techniques from [kunchenguid](https://github.com/kunchenguid) — Kun Chen, former L8 engineer at Meta, Microsoft, and Atlassian. 65 repositories, 2.5k GitHub followers.

## The Full Stack

```
                    kunchenguid-meta (this skill)
                           |
        +------------------+-------------------+
        |                  |                   |
   Git Safety          Agent Ops          Developer UX
        |                  |                   |
  no-mistakes          firstmate           gsh (shell)
  treehouse            gnhf (overnight)    lavish-axi
  (worktrees)          wheelhouse          (HTML review)
        |              (IssueOps)          tasks-axi
        |                                  (backlog)
        +------------------+-------------------+
                           |
                      AXI Ecosystem
                    (10 design principles)
                           |
              +-----------+-----------+
              |           |           |
          gh-axi    chrome-     (more AXIs)
          (GitHub)  devtools-axi
                    (browser)
```

## Skill Inventory

| # | Skill | Source Repo | Stars | What It Does |
|---|-------|------------|-------|-------------|
| 1 | `kunchenguid-git-safety` | no-mistakes | 5.4k | Git push safety gate — AI validation pipeline before push |
| 2 | `kunchenguid-worktrees` | treehouse | 773 | Git worktree pool — isolated environments for parallel agents |
| 3 | `kunchenguid-crew` | firstmate | 916 | Multi-agent crew — one coordinator, many autonomous crewmates |
| 4 | `kunchenguid-axi` | axi + gh-axi + chrome-devtools-axi + tasks-axi + lavish-axi | 1.4k+ | AXI ecosystem — 10 principles for agent-ergonomic tools |
| 5 | `kunchenguid-overnight` | gnhf | 3k | Overnight agent loop — incremental commits while you sleep |
| 6 | `kunchenguid-wheelhouse` | wheelhouse | 8 | IssueOps — cross-repo decision cards via GitHub Issues |
| 7 | `kunchenguid-gsh` | gsh | 397 | Generative shell — POSIX shell with built-in AI agents |

## Quick Install — All Skills

```sh
# Install all 7 skills in one go:
npx skills add kunchenguid/no-mistakes --skill no-mistakes -g
npx skills add kunchenguid/gh-axi --skill gh-axi -g
npx skills add kunchenguid/chrome-devtools-axi --skill chrome-devtools-axi -g
npx skills add kunchenguid/tasks-axi --skill tasks-axi -g
npx skills add kunchenguid/lavish-axi --skill lavish -g

# CLI tools:
npm install -g gnhf
# treehouse: go install github.com/kunchenguid/treehouse@latest
# no-mistakes: curl install script (see kunchenguid-git-safety skill)

# Clone firstmate for crew orchestration:
git clone https://github.com/kunchenguid/firstmate ~/firstmate

# Fork wheelhouse for IssueOps:
gh repo fork kunchenguid/wheelhouse --clone
```

## Recommended Workflow

### Daily Development
```
1. treehouse              # get isolated worktree
2. /no-mistakes <task>    # do work + gate it (or git push no-mistakes)
3. tasks-axi done <id>    # mark task complete in backlog
```

### Parallel Work
```
1. firstmate (crew)       # launch crew orchestrator
2. "fix X, investigate Y" # first mate spawns crewmates in treehouse worktrees
3. each crewmate uses     # no-mistakes for safe pushing
```

### Overnight
```
1. gnhf "objective"       # start autonomous loop
2. sleep                  # wake up to committed work
```

### Open-Source Maintenance
```
1. wheelhouse             # check decision queue
2. tick checkboxes        # approve/merge/triage
3. scan reconciles        # auto-closes handled cards
```

## Integration with Vibe Coding IDEs

Add to your AGENTS.md or CLAUDE.md:

```markdown
## Kun Chen Technique Stack

This project uses techniques from kunchenguid (former L8 at Meta/Microsoft/Atlassian):

### Git Workflow
- Push through `no-mistakes` gate: `git push no-mistakes` (never `git push origin`)
- Use `treehouse` for isolated worktrees when running parallel agents

### Agent Operations
- For multi-task work, use the `firstmate` crew pattern
- For overnight work, use `gnhf` with incremental commits
- For open-source maintenance, use the `wheelhouse` IssueOps pattern

### Agent-Native Tools (AXI)
- GitHub: prefer `gh-axi` over raw `gh` (66% cheaper, 100% success)
- Browser: prefer `chrome-devtools-axi` (57% fewer tokens)
- Tasks: use `tasks-axi` with markdown backlog
- HTML review: use `lavish-axi` for human-agent collaboration
- Shell: consider `gsh` for agent-native shell workflows

### Principles
- Token budget is a first-class constraint (AXI principle)
- Content-first output (show data, not help text)
- Idempotent mutations with structured errors
- Contextual next-step suggestions after every output
```

## Architecture Philosophy

The kunchenguid stack embodies these architectural principles:

1. **Agent-native, not human-native** — tools designed for agent consumption first
2. **Token budget as constraint** — every byte of output costs money; minimize it
3. **Git as foundation** — worktrees, safety gates, incremental commits
4. **Event-driven supervision** — zero-token watchers, wake only on real events
5. **Disposable isolation** — every agent gets a clean worktree, returned to pool
6. **Human in charge** — agents propose, humans decide; auto-fix safe things only
7. **Restart-proof** — all state on disk, reconcile on next session
8. **No server, no database** — GitHub Issues + Actions as the platform

## Source

- GitHub: https://github.com/kunchenguid
- All repos MIT licensed (except gsh: GPL-3.0)
- Website: https://linktr.ee/kunchenguid
