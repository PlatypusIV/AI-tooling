---
name: spec
description: Spec out a feature, user flow or system for whatever project you're working in. Runs a short interview, then writes a Markdown spec (what and why, no code) that ends with commit-sized build tasks. Use when the user asks to spec, design, plan or write up a feature, flow, system or change, or invokes /spec. If the project has its own spec skill, that one takes over.
portfolio:
  summary: "Interviews me about a feature, flow or system, then writes a Markdown spec (what and why, no code) that ends with commit-sized build tasks."
  description: "Spec out a feature, user flow or system for whatever project you're working in. Runs a short interview, then writes a Markdown spec (what and why, no code) that ends with commit-sized build tasks. If the project has its own spec skill, that one takes over."
  tags: ["Claude Code", "Spec-driven development"]
---

# Spec a feature, flow or system

A spec turns an idea into something the user can build one small task at a time. It describes **what** and **why**, not code. The user often works from a phone, so questions and replies stay short.

## 0. Defer to the project
- If the project has its own spec skill (`.claude/skills/spec*/SKILL.md` in the repo), follow that one instead and stop reading this.
- Otherwise follow the project's `CLAUDE.md` (or `AGENTS.md`, `CONTRIBUTING.md`) wherever it conflicts with anything here: build commands, commit rules, folders you must stay inside, tech limits.

## 1. Get oriented (quietly, before asking anything)
- Work out the spec type:
  - **Feature**: something a user or player can do or have.
  - **Flow**: a sequence of screens or states someone goes through (sign-up, checkout, death and respawn).
  - **System**: rules and data that other things are built on (permissions, pricing, damage, sync).
- Find where specs live: an existing `docs/specs/`, `specs/`, `docs/design/` or similar. Otherwise use `docs/specs/` at the repo root, or the current folder if there's no repo.
- Read existing specs this one touches, and link to them rather than repeating them.
- Read the code and data for this area, so the spec builds on what exists and doesn't redesign it by accident.
- Look for design docs (a design doc, PRD, GDD, README, ADRs, a docs vault). If the topic is covered there, follow it. If the request conflicts with it, raise that in the interview.
- Note the project's constraints (stack, target hardware, rules about dependencies or assets) so the spec stays inside them.

## 2. Short interview
- Ask 3 to 6 questions in one go with AskUserQuestion. Give each 2 to 4 concrete options, with your recommendation first and marked "(Recommended)".
- Only ask about things that change the design: the goal and how it should feel, the core rules, the numbers that matter, edge cases, and what's out of scope. Decide everything else yourself or work it out from the code.
- Keep questions short.
- Ask at most one follow-up round. Anything still unclear goes under "Open questions".

## 3. Write the spec
- File: `<specs folder>/<kebab-case-name>.md`. If it already exists, update it and add a line under "Changes".
- Use the template. Drop sections that don't apply and keep the rest tight. Use tables for numbers and data, lists for rules.
- Give every number a starting value. Mark guesses that need tuning with "(tune)".
- Don't spec new dependencies, services or downloaded code unless the user asked for them. If they did, list them under Open questions for approval.
- Say where tunable values should live (config files, data resources, env), so they can change without code changes.

### Template

```markdown
# <Name>
Type: Feature | Flow | System · Status: Draft · Date: YYYY-MM-DD
Related: [other-spec](other-spec.md)

## Goal
One or two sentences: what this adds and why it's needed.

## Experience
What the user sees, does and feels, step by step. For a flow, a numbered list of states or screens and what moves you from one to the next.

## Rules
The exact behaviour as a list, including edge cases: interrupted, offline, empty, full, invalid input, no permission, and so on.

## Numbers
| Value | Start | Notes |
|---|---|---|

## Data
New or changed data structures, config, schemas or files, and where they live.

## Interactions
How this touches existing systems, and what in them has to change.

## UI and feedback
Screens, messages, states, sounds. Placeholders are fine.

## Performance
Anything that could be slow on the target hardware or at scale, and how to keep it cheap.

## Out of scope
What this spec deliberately leaves out.

## Open questions
Anything undecided, each with a suggested answer.

## Build tasks
1. **<Short task title>**: what to build, and how to check it works. One commit each, smallest first, each leaving the project working.

## Changes
- YYYY-MM-DD: Created.
```

### Build tasks
- Each task is one commit: small, testable on its own, and it leaves the project building and usable.
- Order them so the first tasks give something to try as soon as possible. Put tuning and polish last.
- Write each task so the user can paste it as-is, for example "Build task 3 from docs/specs/charge.md".

## 4. Finish
- If the project's rules say to run checks after every change (build, lint, import), run them. A spec changes no code, so they should pass unchanged.
- In a git repo, commit only the spec file by path (`git commit -m "..." -- <path>`) so nothing else that's staged gets swept in. Push if the project's rules say to push. Otherwise ask before pushing.
- Reply in a few lines: the file path, a one-line summary, the open questions that matter most, and the first build task.
