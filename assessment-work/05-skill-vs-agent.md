# Task 5 — Skill or Agent?

**What I asked Claude:** "Look at the three repeated tasks in the README. Sort each as a skill or an agent, with one line of why. Then build one of them."

## The sort

| Task | Skill or Agent | Why |
|---|---|---|
| Clean & summarise the dataset | **Skill** | Fixed steps, same shape every single week, no judgment calls about what to do next — a checklist, not a decision tree. *(Built in Task 4: `.claude/skills/clean-and-summarise-dataset/SKILL.md`.)* |
| Build the weekly bar chart | **Skill** | Also mechanical — same chart type, same inputs (this week's cleaned numbers), same output, every time. |
| Produce the full report pack (clean → chart → write-up → email, deciding what to do as it goes) | **Agent** | This one strings the other two together *and* has to make calls along the way — e.g. what to do if the data looks off, how to phrase the "anything unusual" line, when to hold the email vs. send it. That open-ended sequencing and judgment is what separates an agent from a skill. |

## What I built

Since Task 4 already produced the "clean & summarise" **skill**, for this task I built the **agent**: [`.claude/agents/report-pack-builder.md`](../.claude/agents/report-pack-builder.md). It's a subagent that owns the whole weekly pipeline — clean, chart, write-up, email — and is expected to use judgment (e.g., flagging when something looks broken rather than blindly shipping it) rather than following one fixed script.
