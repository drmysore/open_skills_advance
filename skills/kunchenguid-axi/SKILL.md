---
name: kunchenguid-axi
description: AXI (Agent eXperience Interface) ecosystem — 10 design principles for agent-ergonomic tools. Covers gh-axi (GitHub), chrome-devtools-axi (browser), tasks-axi (backlog), and lavish-axi (HTML review). From kunchenguid/axi (1.4k stars). Use when building agent-facing CLIs, optimizing token usage, or integrating GitHub/browser/task tools.
---

# kunchenguid-axi — Agent eXperience Interface Ecosystem

Based on [kunchenguid/axi](https://github.com/kunchenguid/axi) (1.4k stars).
AXI is a new paradigm — agent-native CLI tools built from **10 design principles** that treat token budget as a first-class constraint.

## The 10 AXI Principles

| # | Principle | Summary |
|---|-----------|---------|
| 1 | **Token-efficient output** | Use TOON format for ~40% token savings over JSON |
| 2 | **Minimal default schemas** | 3–4 fields per list item, not 10 |
| 3 | **Content truncation** | Truncate large text with size hints and `--full` escape hatch |
| 4 | **Pre-computed aggregates** | Include counts and statuses that eliminate round trips |
| 5 | **Definitive empty states** | Explicit "0 results" rather than ambiguous empty output |
| 6 | **Structured errors & exit codes** | Idempotent mutations, no interactive prompts, fail loud on unknown flags |
| 7 | **Ambient context** | Install opt-in session integrations first, then offer on-demand skill |
| 8 | **Content first** | Running with no arguments shows live data, not help text |
| 9 | **Contextual disclosure** | Include next-step suggestions after each output |
| 10 | **Consistent way to get help** | Concise per-subcommand reference when agents need it |

## Benchmark Results

### Browser (490 runs, Claude Sonnet 4.6)
| Condition | Success | Avg Cost | Avg Duration | Avg Turns |
|-----------|---------|----------|-------------|-----------|
| **chrome-devtools-axi** | **100%** | **$0.074** | **21.5s** | **4.5** |
| chrome-devtools-mcp (raw) | 99% | $0.101 | 26.0s | 6.2 |

57% fewer input tokens, 26% lower cost, 27% fewer agent turns vs raw MCP.

### GitHub (425 runs, Claude Sonnet 4.6)
| Condition | Success | Avg Cost | Avg Duration | Avg Turns |
|-----------|---------|----------|-------------|-----------|
| **gh-axi** | **100%** | **$0.050** | **15.7s** | **3** |
| GitHub MCP (eager) | 87% | $0.148 | 34.2s | 6 |

66% cheaper, 74% fewer input tokens, half the turns vs GitHub MCP.

---

## Sub-Skill: gh-axi — GitHub CLI for Agents

Based on [kunchenguid/gh-axi](https://github.com/kunchenguid/gh-axi) (150 stars).

### Install (one-liner, no npm needed)
```sh
npx skills add kunchenguid/gh-axi --skill gh-axi -g
```

### Key Commands
```sh
gh-axi                          # dashboard — live state
gh-axi issue list               # list issues
gh-axi pr view 42               # view PR
gh-axi run list -R owner/repo   # list workflow runs
gh-axi search issues "bug"      # search issues/PRs/code
gh-axi release create v1.0      # create release
gh-axi secret set KEY < secret  # set Actions secret from stdin
```

### Session Hook (ambient context)
```sh
npm install -g gh-axi
gh-axi setup hooks   # installs SessionStart hook for Claude Code, Codex, OpenCode
```

---

## Sub-Skill: chrome-devtools-axi — Browser Automation

Based on [kunchenguid/chrome-devtools-axi](https://github.com/kunchenguid/chrome-devtools-axi) (226 stars).

### Install
```sh
npx skills add kunchenguid/chrome-devtools-axi --skill chrome-devtools-axi -g
```

### Key Commands
```sh
chrome-devtools-axi open https://example.com     # navigate + snapshot
chrome-devtools-axi click @g1:1                   # click element by ref
chrome-devtools-axi fill @g1:2 "hello"            # fill form field
chrome-devtools-axi fillform @g1:1=val @g1:2=val  # fill multiple fields
chrome-devtools-axi snapshot                      # capture page state
chrome-devtools-axi eval "document.title"          # run JS
chrome-devtools-axi screenshot page.png           # take screenshot
chrome-devtools-axi scroll down                   # scroll
```

### Key Features
- **Stale ref detection** — actions fail loudly with `STALE_REF` instead of silently no-opping
- **Persistent bridge** — Chrome doesn't restart every invocation
- **Contextual suggestions** — every response includes actionable next steps

---

## Sub-Skill: tasks-axi — Task/Backlog Manager

Based on [kunchenguid/tasks-axi](https://github.com/kunchenguid/tasks-axi) (17 stars).

### Install
```sh
npx skills add kunchenguid/tasks-axi --skill tasks-axi -g
```

### Key Commands
```sh
tasks-axi                                    # dashboard of current backlog
tasks-axi add my-task "fix login" --kind ship  # add task
tasks-axi start my-task                      # move to in-flight
tasks-axi done my-task --pr https://...      # complete with PR link
tasks-axi block my-task --by other-task      # add dependency
tasks-axi ready                              # show unblocked work
tasks-axi update my-task --append "notes"    # append to body
tasks-axi show my-task --full                # read full notes
```

### Key Features
- **Byte-exact round-trip** — `render(parse(src)) === src`
- **backlog.md is source of truth** — hand-editable markdown
- **Dependency graph** — block/unblock, ready-queue queries
- **Idempotent mutations** — safe to re-run commands

---

## Sub-Skill: lavish-axi — HTML Artifact Review

Based on [kunchenguid/lavish-axi](https://github.com/kunchenguid/lavish-axi) (1.7k stars).

### Install
```sh
npx skills add kunchenguid/lavish-axi --skill lavish -g
```

### Usage
```sh
# Agent writes artifact, then:
lavish-axi artifact.html     # opens local browser UI for human review
lavish-axi poll              # agent polls for human feedback
lavish-axi export            # inline local assets for sharing
lavish-axi share             # publish to ht-ml.app
```

### Key Features
- **Human-AI collaboration** — annotate elements, text ranges, Mermaid nodes, send feedback
- **Local-first** — no cloud dependency in core feedback loop
- **Layout gate** — auto-audits for overflow, clipping, overlapping text
- **Design system** — agents auto-detect project's Tailwind/theme or fall back to DaisyUI

---

## Integration with Vibe Coding IDEs

Add to your AGENTS.md or CLAUDE.md:
```
For GitHub operations, prefer `gh-axi` over raw `gh` or GitHub MCP — 66% cheaper, 100% success rate.
For browser automation, prefer `chrome-devtools-axi` — 57% fewer tokens than raw MCP.
For task management, use `tasks-axi` with its markdown backlog.
For rich HTML artifacts, use `lavish-axi` for human-agent collaboration.
All AXIs follow: content-first output, TOON encoding, contextual next-step suggestions.
```

## Source

- AXI principles: https://github.com/kunchenguid/axi
- gh-axi: https://github.com/kunchenguid/gh-axi
- chrome-devtools-axi: https://github.com/kunchenguid/chrome-devtools-axi
- tasks-axi: https://github.com/kunchenguid/tasks-axi
- lavish-axi: https://github.com/kunchenguid/lavish-axi
- All licenses: MIT
