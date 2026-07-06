# open_skills_advance

Personal Claude Code / Windsurf / vibe-coding IDE agent skills, commands, hooks, and agents.

Pull into any vibe-coding IDE with:
```sh
npx skills add drmysore/open_skills_advance --skill <skill-name> -g
```

Or sync the entire collection:
```sh
git clone https://github.com/drmysore/open_skills_advance.git ~/claude-config-cache/open_skills_advance
cp -r ~/claude-config-cache/open_skills_advance/skills/* ~/.claude/skills/
```

## Kun Chen (kunchenguid) Technique Stack

The `kunchenguid-*` skills incorporate techniques from [Kun Chen](https://github.com/kunchenguid) (former L8 at Meta/Microsoft/Atlassian, 2.5k followers):

| Skill | Source | Stars | What |
|-------|--------|-------|------|
| `kunchenguid-git-safety` | [no-mistakes](https://github.com/kunchenguid/no-mistakes) | 5.4k | Git push safety gate |
| `kunchenguid-worktrees` | [treehouse](https://github.com/kunchenguid/treehouse) | 773 | Git worktree pool |
| `kunchenguid-crew` | [firstmate](https://github.com/kunchenguid/firstmate) | 916 | Multi-agent crew |
| `kunchenguid-axi` | [axi](https://github.com/kunchenguid/axi) ecosystem | 1.4k+ | Agent-ergonomic tools |
| `kunchenguid-overnight` | [gnhf](https://github.com/kunchenguid/gnhf) | 3k | Overnight agent loop |
| `kunchenguid-wheelhouse` | [wheelhouse](https://github.com/kunchenguid/wheelhouse) | 8 | IssueOps |
| `kunchenguid-gsh` | [gsh](https://github.com/kunchenguid/gsh) | 397 | Generative shell |
| `kunchenguid-meta` | all above | — | Master installer |

## Structure

```
skills/          # Agent skills (SKILL.md per skill)
agents/          # Agent definitions
commands/        # Slash commands
hooks/           # Session hooks
```
