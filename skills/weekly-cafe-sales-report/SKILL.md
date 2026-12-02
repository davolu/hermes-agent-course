---
name: weekly-cafe-sales-report
description: "Use when making a weekly cafe report. Aggregate sales CSVs."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [Cafe, Sales, Reports]
    related_skills: []
---

# Weekly cafe sales report

## When to Use

Use when the user provides a weekly cafe sales CSV and wants totals, item rankings, day highlights, practical tips, and a concise saved report.

## Procedure

1. Read the complete CSV before calculating. Expect columns `date`, `item`, `quantity`, and `unit_price`. If headers/data are missing, malformed, or the covered dates are unclear, ask rather than guess.
2. Aggregate with Python's `csv` and `decimal.Decimal` (not binary floats): for each row, revenue = quantity × unit price. Sum units and revenue by item, and revenue by date. Confirm row count and that the sum of item revenue equals the sum of daily revenue.
3. Sort items by revenue descending; show item, total units, and revenue in pounds to two decimal places. Identify highest- and lowest-revenue dates, with date and amount. If there is a tie, report all tied days or state the tie.
4. Write exactly two practical tips grounded in the observed data (for example, stock/staff planning based on item/day patterns, or a measured promotion test). Avoid unsupported causal claims; qualify conclusions drawn from only one week as tentative.
5. Save as `demo/reports/week_<week-start-YYYY-MM-DD>.md`, using the first date in the covered week for the filename. If the immediately preceding week's report exists, include one line in the current report comparing weekly totals: show both GBP totals, the absolute difference, and percentage change with direction. If a report for the immediately following week already exists when creating or revising an earlier week, add or update this comparison line in the following week's report. Omit the comparison when no adjacent week's report exists.
6. Put a one-line summary at the very top in this form: `Week of 23 Nov: £3,095.20, best seller Flat white`. Keep the entire report below 25 lines, including blank lines; aim for about 21 lines. Use a compact Markdown table and short day/tip lines.
7. Read the saved file back and verify its line count (<25), summary, item sort order, totals, day highlights, and two tips before reporting completion and the absolute path.

## Calculation and interpretation checks

- Use the CSV's actual dates and prices; do not infer missing sales or apply tax/discount assumptions.
- Format amounts as `£x.xx`. Keep calculations in Decimal until formatting.
- The best seller in the summary means the item with the highest total revenue, not necessarily the most units; the table is sorted by revenue.
- For day-of-week language, derive weekdays from the dates rather than assuming them. Tips should be actionable and proportional to the evidence; describe a one-week pattern as a signal, not a long-term trend.
- Do not add external citations for figures calculated directly from the supplied file.
