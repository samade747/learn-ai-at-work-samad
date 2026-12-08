# Brief 3: what falls due this week

**Rung:** agent (a task over a file, with a finished list I review). This is also the brief to hand off in instruction 5.

## The brief

```text
From figures.csv, list every open invoice that falls due from Monday 2 to Friday 6 November 2026, with customer, amount and due date, and the total.
```

**Change I made:** I used `02-figures-rebuilt.csv` (in this folder) instead of step 02's `figures.csv`, which was missing. It is rebuilt from `copperleaf/invoices.csv` with last week's clear payments applied (see `02-overdue.md`).

## Result

| Invoice | Customer | Amount open | Due date |
| --- | --- | ---: | --- |
| INV-4247 | C016 Bluebell Tea House | 50.50 | Wednesday 4 November 2026 |
| INV-4251 | C026 Corner Cup Coffee Co. | 818.52 | Friday 6 November 2026 |
| **Total** | | **869.02** | |

- INV-4247 was invoiced at 100.99. PAY-9035 paid 50.49 of it last week, so 50.50 is still open (100.99 − 50.49).
- No open invoice falls due on Monday 2, Tuesday 3 or Thursday 5 November.
- "Open" means the amount still unpaid in the rebuilt figures. The disputed INV-4199 is not due this week either way (due 30 September).

## Check prompt (AI's answer)

- **Files used:** not `figures.csv`, which is missing. I used `02-figures-rebuilt.csv`, and checked INV-4247 and INV-4251 against `copperleaf/invoices.csv` and PAY-9035 in `payments-week-44.csv`.
- **Sources:** amounts and due dates come from `invoices.csv` (INV-4247: 100.99, due 2026-11-04; INV-4251: 818.52, due 2026-11-06). 50.50 = 100.99 − 50.49 (PAY-9035). 869.02 = 50.50 + 818.52.
- **Guesses:** none. One assumption: "falls due from Monday 2 to Friday 6" includes both end dates.
- **Files changed:** only `03-due-this-week.md` was created. Nothing committed or pushed.

## My own check

- [ ] Re-added the total myself: 50.50 + 818.52 = ______
- [ ] Opened `copperleaf/invoices.csv` and `payments-week-44.csv` for INV-4247: ______
