---
name: weekly
description: Weekly review of the user's Daily Focus tracks in their Obsidian vault (E:\Vault). Counts the days each track was worked on over the last 7 days, writes a review note to 2 Areas/Reviews, adds a checkpoint to each project's Progress log, and reminds the user to sort the inbox. Use when the user invokes /weekly or asks for a weekly review.
portfolio:
  summary: "Counts the days each track was worked on, writes a review note and adds a progress checkpoint to every project."
  description: "Weekly review of the Daily Focus tracks. Counts the days each track was worked on over the last 7 days, writes a review note, adds a checkpoint to each project's Progress log, and reminds you to sort the inbox."
  tags: ["Claude Code", "Obsidian", "Automation"]
  group: "Daily focus system"
  order: 2
---

# Weekly review

## Where things live
- Vault: `E:\Vault`
- Hub: `E:\Vault\2 Areas\Daily Focus.md`. The *Active projects* table lists the tracks; each `[[link]]` is a project note in `1 Projects/`. Read the table every time instead of hardcoding the tracks.
- Daily notes are named `YYYY-MM-DD.md`. They're usually in `0 Inbox/`, but the user may have moved some, so search the whole vault by filename.
- Reviews go in `E:\Vault\2 Areas\Reviews\`. Create the folder if it doesn't exist.

## Rules
- Keep frontmatter intact. Don't move or delete notes without asking.
- Speakisheep and ARSpeaki are learning projects: suggest next steps, never write their code.
- Keep it short and encouraging. Report the numbers honestly, with no guilt-tripping.

## Steps
1. **Gather the data:** the daily notes from the last 7 days (today and the 6 days before it), and the most recent earlier review in `Reviews/`, if there is one.
2. **For each track, work out:**
   - Days worked out of 7, counting ticked `[x] [[Track]]` lines in the daily notes
   - The summaries written after the `—`
   - Project tasks that are now ticked but weren't mentioned in the previous review's checkpoint (or in the project's last Progress log entry)
   - The next unchecked task
3. **Ask one question:** "Anything you learned or got stuck on this week? (or skip)"
4. **Write `2 Areas/Reviews/YYYY-[W]WW.md`** using the ISO week, e.g. `2026-W49.md`:
   ```
   ---
   tags: [review, weekly]
   week: 2026-W49
   ---
   # Week 49, 2026
   | Track | Days | Highlights |
   |---|---|---|
   ...
   ## Learned / stuck
   ## Next per track
   ```
   If the file already exists, update it in place.
5. **Add a checkpoint to each project's `## Progress log`**, at the bottom of the note, under any existing HTML comment:
   ```
   ### YYYY-MM-DD (weekly)
   - Done since last: ...
   - Learned: ...
   - Next: ...
   ```
6. **Inbox reminder:** list the notes in `0 Inbox/` that are not daily notes, and offer to help sort them into Projects, Areas, Resources or Archives (see `Home.md`).
7. **Reply:** show the days-per-track table and link the review note.
