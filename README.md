# AI-tooling

Custom Claude Code subagents, skills and related tooling.

## Agents

Each file in `agents/` is a Claude Code subagent definition. Copy it into `~/.claude/agents/` to make it available in every project.

| Agent | Role |
|---|---|
| `react-ts-builder` | Builds and changes TypeScript React frontends |
| `react-ts-reviewer` | Reviews TypeScript React changes (read-only) |
| `rust-builder` | Builds and changes Rust code |
| `rust-reviewer` | Reviews Rust changes (read-only) |
| `cpp gui builder` | Builds C++ desktop GUIs |
| `cpp gui reviewer` | Reviews C++ GUI code (read-only) |
| `web designer` | Designs websites for React + Vite projects (design docs, tokens, mockups; no app code) |

The builders and reviewers come in pairs and share the same rules: build or review only what's needed (YAGNI), and don't overcorrect.

## Skills

Each folder in `skills/` is a Claude Code skill. Copy it into `~/.claude/skills/` to use it as a slash command.

| Skill | What it does |
|---|---|
| `daily` | Daily check-in for the Daily Focus tracks in an Obsidian vault: opens today's note, shows the next task per track, and ticks off what was done |
| `weekly` | Weekly review: days worked per track, a review note, and a Progress log checkpoint per project |
| `monthly` | Monthly review: totals, "then vs now", stalled tracks, and next-stage suggestions |
| `spec` | Specs a feature, flow or system through a short interview, ending in commit-sized build tasks |
