---
name: daily
description: Daily check-in for the user's Daily Focus tracks in their Obsidian vault (E:\Vault). With no argument, opens or creates today's daily note and shows the next task for each track. With an argument like "sheep: got jumping working; body: blocked out legs", ticks those tracks in today's note with the summaries. Use when the user invokes /daily, asks to start their day, or reports what they worked on today.
argument-hint: "[what you did, e.g. sheep: jump works; body: legs]"
portfolio:
  summary: "Opens today's note in my Obsidian vault, shows the next task for each focus track and ticks off what I did."
  description: "Daily check-in for the Daily Focus tracks in an Obsidian vault. With no argument, opens or creates today's daily note and shows the next task for each track. With an argument, ticks those tracks in today's note with the summaries."
  tags: ["Claude Code", "Obsidian", "Automation"]
  group: "Daily focus system"
  order: 1
---

# Daily check-in

## Where things live
- Vault: `E:\Vault`
- Hub: `E:\Vault\2 Areas\Daily Focus.md`. Its *Active projects* table lists the tracks: each row's `[[link]]` is a project note in `1 Projects/`, and the Mode column says how the track is worked on. Read the table every time; never hardcode the tracks.
- Daily notes: `E:\Vault\0 Inbox\YYYY-MM-DD.md`. Older notes may have been moved elsewhere in the vault during sorting, so search the whole vault by filename when looking for one.
- Template: `E:\Vault\_templates\Daily Note.md`

## Rules
- Edit only today's daily note, plus a project note's task checkbox once the user has confirmed it.
- Keep frontmatter intact.
- Speakisheep and ARSpeaki are **learning projects**. Talk about next steps and point to concepts, but never write their game code. ARPGfps is vibecoded, so offering to code it is fine.
- Keep replies short, and never guilt-trip about missed days.

## Steps
1. **Today's note.** If `0 Inbox/<today>.md` doesn't exist in the vault, create it from the template. Replace `{{date:dddd, D MMMM YYYY}}` with today's date (e.g. `Saturday, 5 December 2026`). If the note exists but has no `## Daily focus` section, add one above `## Today` with one `- [ ] [[Track]] — ` line per track from the hub.

2. **No argument (start of day):**
   - For each track, show the first unchecked task from its project note's `## Tasks`. If the list is empty, say "no tasks yet, pick one".
   - Find the most recent earlier daily note and list any tracks that weren't ticked in it, as one gentle line.
   - End by telling the user they can run `/daily <track>: <what you did>` to check in.

3. **With an argument (check-in):**
   - Split the argument into parts by track. Match loosely: "sheep" means Speakisheep, "ar" means ARSpeaki, "body", "3d" or "model" mean Base Body Female Simple, "arpg" or "poc" mean ARPGfps. If a part matches no track, ask which one it belongs to.
   - In today's note, tick the track's box and put the summary after the `—`. If the box is already ticked, append the new text with `; ` instead of replacing it.
   - If a summary clearly finishes a task in the project note, ask before ticking that task.
   - Report which tracks are still open today, in one line.
