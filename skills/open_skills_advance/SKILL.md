---
name: open_skills_advance
description: Sync Claude Code agents, skills, commands, and hooks from the user's personal GitHub repo at https://github.com/drmysore/open_skills_advance into ~/.claude. Use when the user asks to "pull my skills", "sync my skills", "update my agents from git", "refresh my open skills", or invokes /open_skills_advance.
---

# open_skills_advance — pull-and-install the user's personal Claude config from GitHub

This skill keeps `~/.claude/agents`, `~/.claude/skills`, `~/.claude/commands`, and `~/.claude/hooks` in sync with the upstream repo at:

> https://github.com/drmysore/open_skills_advance

## When this skill fires

Run the steps below in order. Do not skip the safety checks.

### Step 1 — Locate or create the local mirror

The local clone lives at `C:/Users/mssup/claude-config-cache/open_skills_advance`.

- If the directory already exists and contains a `.git` folder:
  - Run `git -C C:/Users/mssup/claude-config-cache/open_skills_advance fetch --quiet`
  - Run `git -C C:/Users/mssup/claude-config-cache/open_skills_advance pull --ff-only`
- If it does not exist:
  - Run `mkdir -p C:/Users/mssup/claude-config-cache`
  - Run `git clone https://github.com/drmysore/open_skills_advance.git C:/Users/mssup/claude-config-cache/open_skills_advance`
- If the clone fails with `Repository not found` or HTTP 404:
  - **Stop.** Do not proceed to step 2.
  - Tell the user the repo `https://github.com/drmysore/open_skills_advance` has not been created yet, and show them this exact command set to bootstrap it:
    ```
    gh auth status                       # confirm authenticated
    gh repo create drmysore/open_skills_advance --public --description "Personal Claude Code agents and skills" --confirm
    cd C:/Users/mssup/claude-config-cache && mkdir open_skills_advance && cd open_skills_advance
    git init && git branch -M main
    git remote add origin https://github.com/drmysore/open_skills_advance.git
    # add agents/ skills/ commands/ as needed, then:
    git add . && git commit -m "Initial commit"
    git push -u origin main
    ```

### Step 2 — Sync content into ~/.claude (additive, never destructive)

For each of these directories that exists in the cloned repo, copy its contents into the matching `~/.claude` subdirectory. **Overwrite same-named files but do not delete files that exist locally and not in the repo.**

| Repo path | Local target |
|---|---|
| `agents/` | `C:/Users/mssup/.claude/agents/` |
| `skills/` | `C:/Users/mssup/.claude/skills/` |
| `commands/` | `C:/Users/mssup/.claude/commands/` |
| `hooks/` | `C:/Users/mssup/.claude/hooks/` |

Use this Bash one-liner (works on Windows Git Bash):

```bash
SRC=C:/Users/mssup/claude-config-cache/open_skills_advance
DST=C:/Users/mssup/.claude
for d in agents skills commands hooks; do
  if [ -d "$SRC/$d" ]; then
    mkdir -p "$DST/$d"
    cp -r "$SRC/$d/." "$DST/$d/"
  fi
done
```

### Step 3 — Hard rules: never touch these paths

Do not overwrite, delete, or modify any of:
- `C:/Users/mssup/.claude/projects/` (session transcripts)
- `C:/Users/mssup/.claude/settings.json`
- `C:/Users/mssup/.claude/settings.local.json`
- `C:/Users/mssup/.claude/oauth_account.json` or any `*.token` file
- `C:/Users/mssup/.claude/memory/`
- `C:/Users/mssup/.claude/statsig/`

If the cloned repo contains a top-level file that would land in any of those paths, skip it and warn the user.

### Step 4 — Report back

After the sync, tell the user:

1. **Source** — the upstream commit pulled: hash + first line of commit message (`git -C <cache> log -1 --pretty=format:"%h %s"`).
2. **Counts** — how many files were copied per category (agents/skills/commands/hooks).
3. **New vs updated** — if practical, note which were newly added vs. overwritten.
4. **Anything skipped** — list any files that were skipped because they targeted protected paths.

Keep the report under 10 lines.

## Notes on usage

- This skill is **pull-only**. It never pushes back to the repo. To publish a new agent/skill, the user edits files in `C:/Users/mssup/claude-config-cache/open_skills_advance` directly and pushes themselves (or asks for a `/push_open_skills` companion skill).
- Sync is additive. If the user wants to remove a skill, deleting it from the repo will not delete the local copy on next pull. They must remove it locally too. (This is intentional — protects against accidental upstream deletes wiping a working setup.)
- If `git` is not on PATH, stop and tell the user to install Git for Windows.
- The skill assumes HTTPS clone with cached credentials or public repo. If auth fails on a private repo, suggest `gh auth setup-git` to enable gh's credential helper for git.
