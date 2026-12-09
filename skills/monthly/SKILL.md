---
name: monthly
description: Monthly review of the user's Daily Focus tracks in their Obsidian vault (E:\Vault). Totals the month's work per track, compares the first and last Progress log checkpoints of the month, flags stalled tracks, writes a review note to 2 Areas/Reviews, adds a monthly checkpoint to each project, and suggests archiving finished projects or moving them to their next stage. Use when the user invokes /monthly or asks for a monthly review.
argument-hint: "[optional month, e.g. 2026-12]"
portfolio:
  summary: "Totals the month per track, compares where each project started and ended, flags stalled ones and suggests next stages."
  description: "Monthly review of the Daily Focus tracks. Totals the month's work per track, compares the first and last Progress log checkpoints, flags stalled tracks, writes a review note, and suggests archiving finished projects or moving them to their next stage."
  tags: ["Claude Code", "Obsidian", "Automation"]
  group: "Daily focus system"
  order: 3
---

# Monthly review

## Where things live
- Vault: `E:\Vault`
- Hub: `E:\Vault\2 Areas\Daily Focus.md`. The *Active projects* table lists the tracks; each `[[link]]` is a project note in `1 Projects/`. Read the table every time instead of hardcoding the tracks.
- Daily notes are named `YYYY-MM-DD.md` and can be anywhere in the vault (usually `0 Inbox/`).
- Weekly reviews are in `2 Areas/Reviews/YYYY-Www.md`. Monthly reviews go in the same folder.

## Rules
- Keep frontmatter intact.
- Move, archive or reshape anything only after the user says yes.
- Speakisheep and ARSpeaki are learning projects: suggest next steps, never write their code.
- Keep it short and encouraging, and report the numbers honestly.

## Steps
1. **Pick the month:** the argument if one is given, otherwise the current month. If it's early in a month (day 1–5) and last month has no review yet, ask which month to review.
2. **Gather the data:** the month's daily notes, the weekly reviews whose weeks fall in the month, and each project note's Progress log.
3. **For each track, work out:**
   - Days worked out of the days in the month that have a daily note (and out of the calendar days)
   - Tasks finished during the month
   - "Then vs now": the first checkpoint of the month compared with the latest one
   - Stalled: no ticks in the last 7 or more days
4. **Ask one question:** "Any track to add, pause or reshape for next month? (or skip)"
5. **Write `2 Areas/Reviews/YYYY-MM.md`:**
   ```
   ---
   tags: [review, monthly]
   month: 2026-12
   ---
   # December 2026
   | Track | Days worked | Tasks done | Status |
   |---|---|---|---|
   ## Then vs now
   ## Wins
   ## Stalled / needs attention
   ## Next month
   ```
   Link the month's weekly reviews from it.
6. **Add `### YYYY-MM-DD (monthly)`** checkpoints to each project's `## Progress log`, using the same done / learned / next format.
7. **Suggest next steps:**
   - If a project's tasks are all done, offer to set `status: done` and move it to `4 Archives/`.
   - If a project has a next stage, suggest adding it. For example, once the base body modelling tasks are done, add the rigging tasks.
   - Apply changes to the hub's track table only if the user asks.
8. **Reply:** show the summary table and link the review note.
