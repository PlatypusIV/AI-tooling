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

## On the portfolio

The AI tooling section of my portfolio is built from this repo. On every push that touches a tool, `.github/workflows/notify-portfolio.yml` asks the portfolio to rebuild, and its sync script reads each tool's frontmatter.

| Folder | Portfolio lane | Entry file |
|---|---|---|
| `agents/` | Agents | `<name>.md` |
| `skills/` | Skills | `<name>/SKILL.md` |
| `workflows/` | Agentic pipelines | `<name>.md` or `<name>/README.md` |
| `mcp/` | MCP servers | `<name>.md` or `<name>/README.md` |

Add a `portfolio:` block to the frontmatter to control the card:

```yaml
portfolio:
  summary: "One or two sentences for people, not for Claude."
  tags: ["Claude Code", "Rust"]
  group: "Rust builder + reviewer"   # optional: tools with the same group share one card
  order: 1                           # optional: sort position (lower first); otherwise by file path
  hidden: true                       # optional: leave it off the portfolio
```

Without a `summary` the card falls back to this README's table row, then to `description`.

The workflow needs a `PORTFOLIO_DISPATCH_TOKEN` secret: a fine-grained token with **Contents: read and write** on `portfolio_page` only.
