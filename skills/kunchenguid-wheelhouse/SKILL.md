---
name: kunchenguid-wheelhouse
description: IssueOps command center — cross-repo decision cards driven by GitHub Actions, decided by checkbox or plain English. From kunchenguid/wheelhouse. Use when managing open-source maintenance, cross-repo decisions, or automated PR triage.
---

# kunchenguid-wheelhouse — IssueOps Command Center

Based on [kunchenguid/wheelhouse](https://github.com/kunchenguid/wheelhouse).
A personal, always-on, cross-repo "what needs my decision" command center, built entirely on GitHub Issues + GitHub Actions.

## Core Concept

Every issue in the Wheelhouse repo is one pending decision about the repositories you maintain — a PR worth merging, a fork-CI run worth approving, an issue worth triaging. You drive cards by ticking a checkbox, replying with a slash-command, or replying in plain English.

```
 source repos --dispatch--> ingest ---------+
                                            v
 scheduled scan --reconcile-->  this repo's ISSUES  <-- you tick / comment
 (hourly)                           (the queue)             |
                                            +-- decision-handler --acts on--> your fleet repos
```

## Key Techniques

### 1. The Queue is the Issue List
Each open issue is one decision. Open = pending, closed = consumed.

### 2. Labels Carry State
- `needs-decision` — in the queue
- `pending-triage` — first auto-triage attempt in progress
- `processing` — a handler is acting
- `resolved`, `blocked`
- Metadata: `repo:<name>`, `kind:<pr-review|ci-approval|issue-triage>`, `priority:<high|med|low>`

### 3. Decision Cards
Each issue body contains: link to target, situation summary, overlap note, recommended action, and quick-decision checkboxes. Hidden HTML comments hold machine-readable state.

### 4. GitHub Actions as Handlers
Actions create cards, refresh pending cards when targets change, execute decisions, and reconcile the queue against live repo state.

### 5. Auto-Triage (LLM-Powered, Optional)
Lightweight Summary / Product implications / Recommended next step on PR-review and issue-triage cards. Gated by `auto_triage` and `auto_triage_issues` config flags. Runs at most once per head SHA (PRs) or `updatedAt` revision (issues).

### 6. Auto-Approval of Safe Fork-CI
Provably safe fork-CI runs (no CI-file changes, targets default branch, no `pull_request_target`) are auto-approved. Only risky runs raise a card.

### 7. Plain English Decisions
Opt-in `nl_decisions` lets you drive a card by replying in plain English instead of checkboxes or slash commands.

### 8. No Server, No Database
Just one repo, a small config file, and a few secrets. Fork it and you have your own Wheelhouse.

## Setup

```sh
# 1. Fork the repo
gh repo fork kunchenguid/wheelhouse --clone

# 2. Edit wheelhouse.config.yml — list your repos
# 3. Add FLEET_TOKEN secret (repo-scoped PAT with issues/PR/actions read+write)

# That's it. The scheduled scan runs hourly.
```

## Configuration

```yaml
# wheelhouse.config.yml
repos:
  - name: my-service
    compliance_check: "required-policy-check"
    test_check_patterns: ["test", "build", "e2e"]

maintainer: ""            # extra login allowed to drive decisions
auto_triage: true         # LLM PR-card triage (DEFAULT ON)
auto_triage_issues: true  # LLM issue-card triage (DEFAULT ON)
nl_decisions: false       # plain-English decisions (off by default)
card_issues: true         # scan un-addressed issues
auto_approve_ci: true     # auto-approve safe fork-CI runs
thank_on_merge: true      # post thank-you on merged contributor PR
```

## Decision Flow

1. Scan finds a PR from a contributor (not owner/maintainer)
2. Card is created with `pending-triage` label
3. Auto-triage runs (if enabled) — adds Summary, Product implications, Recommended next step
4. Card gets `needs-decision` label with checkboxes
5. You tick a checkbox, reply with slash command, or reply in plain English
6. Handler executes your call on the real repo
7. Card is closed when action is terminal

## Integration with Vibe Coding IDEs

Add to your AGENTS.md:
```
For open-source maintenance automation, use the Wheelhouse pattern:
- One repo = one decision queue (GitHub Issues)
- Scheduled scans reconcile against live repo state
- Drive cards by checkbox, slash-command, or plain English
- Auto-approve safe fork-CI, auto-triage PRs/issues with LLM
```

## Source

- Repo: https://github.com/kunchenguid/wheelhouse
- License: (check repo)
