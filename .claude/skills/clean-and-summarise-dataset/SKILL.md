---
name: clean-and-summarise-dataset
description: Clean a raw weekly sales export and write the one-page house-format summary. Use when a new data/week-NN-raw.csv has landed and needs to become that week's summary.
---

# Clean & Summarise Dataset

## When to use it
Every Tuesday, once that week's raw export (`data/week-NN-raw.csv`) has arrived. Use this any time you need clean, trustworthy totals and a house-format write-up from a raw export — not just at report time.

## Steps
1. Load `data/week-NN-raw.csv` for the current week.
2. Drop empty rows before doing any totals (a blank row caused a wrong-totals incident in March — see `memory/lessons.md`).
3. Recompute `total` yourself as `units × unit_price` for every row — never trust the export's own `total` column, it's often blank or stale.
4. Sum the recomputed totals for the headline number (USD, rounded to whole numbers).
5. Rank products by total and take the top 3.
6. Eyeball the top 3 (and the full list) for anything unusual — one outlier (e.g. a bulk return) can skew the headline number, as it did in April.
7. Write the summary in the house format from `CLAUDE.md`:
   1. Headline number (total sales)
   2. Top 3 products
   3. Anything unusual (outliers)
   4. One-line takeaway
8. Keep the whole thing to one page.

## Example
Input (`data/week-42-raw.csv`):
```
product,units,unit_price,total
Notebook,120,2.5,300
Pen,400,0.5,
Stapler,,4.0,
Desk Lamp,15,18.0,270
,,,
Marker,60,1.2,72
Whiteboard,3,45.0,
Sticky Notes,250,1.0,250
```

After cleaning: drop the fully-blank row and the `Stapler` row (missing `units`, so no recomputable total). Recompute totals for the rest: Notebook 300, Pen 200, Desk Lamp 270, Marker 72, Whiteboard 135, Sticky Notes 250.

Output summary:
1. **Headline number:** $1,227
2. **Top 3 products:** Notebook ($300), Desk Lamp ($270), Sticky Notes ($250)
3. **Anything unusual:** Whiteboard sold only 3 units but at $45/unit — worth a glance, not an outlier that changes the headline.
4. **Takeaway:** A solid, unremarkable week led by Notebook and Desk Lamp.
