# Task 1 — Weekly Review

**What I asked Claude:** "Review CLAUDE.md, memory.md, and tasks.md. Flag anything no longer true, close finished tasks, and show me what to cut. Then apply the changes."

## Stale / contradictory items found

1. **Template version conflict.** `CLAUDE.md` rules said "Always write the summary using the **report_v1** template," but its own "Random notes" section said the team "switched to the **v2 template** after the March mix-up," and `memory.md` also refers to "the house template (v2)." The v1 rule was stale.
2. **Data-arrival vs. report-day contradiction.** `CLAUDE.md` says raw data arrives every **Tuesday** morning, but also says the report now goes out **Monday** for the Monday leadership call. As written, that means the report ships *before* that week's data has even arrived. The rule didn't say which week's data the Monday report actually uses.
3. **Stale contact.** `CLAUDE.md` said "For database access, ask Sarah — she owns the data pipeline," but a later note in the same file says Sarah left the team in March and access is now self-serve. The instruction to "ask Sarah" was dead.
4. **Irrelevant note.** "Coffee fund is Ali's desk drawer" was sitting in the project's rules file with no bearing on the sales-summary work. Cut.
5. **Duplicate reminder.** `CLAUDE.md`'s "Random notes" had a reminder to "set up a Monday-morning ping," which is the same open item already tracked in `tasks.md`. Kept in one place (`tasks.md`) instead of two.

## Finished task closed

- `tasks.md` — **"Migrate the team notes into this repo"** was still unchecked, but `memory.md` states this was "done — finished last month." Marked complete.

## Changes applied

- `CLAUDE.md` rewritten: template rule updated to v2 (with the March mix-up kept as the one-line reason), the Sarah reference replaced with "self-serve, no dedicated owner," the Tuesday/Monday timing clarified (data lands Tuesday, that data is what ships in the *following* Monday's report), and the coffee-fund/duplicate-reminder notes removed. The whole "Random notes" junk-drawer section is gone — anything worth keeping was folded into "Conventions / rules" or moved to `tasks.md`.
- `tasks.md` — checked off the finished migration task; left the four genuinely open tasks as-is.
- `memory.md` — removed the one-line note that the migration was "done," since that's a task-status fact (now correctly tracked in `tasks.md`), not a decision or lesson worth keeping in team memory long-term.
