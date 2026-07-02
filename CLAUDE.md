# CLAUDE.md — Weekly Sales Summary

## About this project
We turn each week's raw sales export into one clean summary report — the same shape, every week.

## Conventions / rules
- Raw data arrives every **Tuesday** morning in `data/`. The **Monday** report (timed for the Monday leadership call) covers the data that arrived the prior Tuesday — a ~6-day turnaround, not same-week.
- Always write the summary using the **report_v2** template — we switched from v1 after the March mix-up; v2 adds a "week-over-week change" line at the top.
- Currency is USD; round to whole numbers.
- Drop empty rows before doing any totals.
- Pipeline/database access is **self-serve** — there's no dedicated owner since Sarah left the team in March.
- Keep the summary to one page.

## House format for the summary
1. Headline number (total sales)
2. Top 3 products
3. Anything unusual (outliers)
4. One-line takeaway
