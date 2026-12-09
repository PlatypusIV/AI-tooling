# AI-tooling

Custom Claude Code subagents and related tooling.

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
