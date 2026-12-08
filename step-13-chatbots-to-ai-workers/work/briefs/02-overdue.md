# Brief 2: a sheet for Ben (overdue customers)

**Rung:** agent (a task over files, with a finished output I review).

## The brief

```text
From step-02-three-deliverables/work/claude/figures.csv, make a spreadsheet of every customer with an overdue invoice, with balance, overdue amount and oldest days overdue, saved as step-13-chatbots-to-ai-workers/work/briefs/02-overdue.xlsx.
```

**Change I made:** `figures.csv` from step 02 was missing from my repo, so I chose to rebuild it. The rebuilt figures are in `02-figures-rebuilt.csv`, made from `copperleaf/invoices.csv` with last week's payments from `copperleaf/payments-week-44.csv` applied. That's a step 13 file, not my step 02 work.

## How the figures were rebuilt

- Report date: Monday 2 November 2026. Days overdue = 2 November minus the due date.
- A payment was applied only when its reference named the payer's own open invoice(s) and the amounts added up. A smaller payment reduced the invoice (PAY-9035 on INV-4247). Westgate's single payment covered INV-4197 and INV-4256 exactly.
- Left unapplied, as they need a person (policy §8.1): `KESTREL 2211` (640.00, no such customer), `OCT STATEMENT` (Riverside, 495.46), `INV-9999` (212.40, no such invoice), and repeat payments for INV-4122 and INV-4215, which were already paid.
- Station Square overpaid INV-4242 (401.05 against 281.05). I applied 281.05, and the 120.00 extra stays unallocated. Its refund request isn't acted on (§8.3, §9).
- Disputed INV-4199 (1,084.06) is kept out of the overdue figures, as in step 02.

## Result: `02-overdue.xlsx`

| Customer | Balance | Overdue | Oldest days overdue |
| --- | ---: | ---: | ---: |
| C001 Harbourline Hotels Group | 10,211.79 | 10,211.79 | 72 |
| C009 Pocket Espresso Bar | 339.22 | 339.22 | 37 |
| C030 Seven Bridges Hostel | 341.14 | 341.14 | 19 |
| C010 Riverside Deli | 1,144.43 | 495.46 | 17 |
| C024 Maple Court Care Home | 2,417.84 | 1,487.44 | 16 |
| C019 Westgate College Catering | 4,699.53 | 3,978.99 | 15 |
| C025 Fig & Honey Patisserie | 1,316.03 | 708.88 | 8 |
| C005 Morning Tide Coffee | 1,539.89 | 202.72 | 5 |
| **Total (8 customers)** | **22,009.87** | **17,765.64** | 72 |

The sheet's totals are formulas, not typed numbers. A second tab, **Notes**, lists the source and every rule above. The overall total still open in `02-figures-rebuilt.csv` is 36,878.25, and the bands are 18,028.55 / 12,441.91 / 3,908.97 / 1,414.76 / 0.00, with 1,084.06 disputed. These match the answer published in the step 02 README.

## Check prompt (AI's answer)

- **Files used:** *not* only the file named. `step-02-three-deliverables/work/claude/figures.csv` doesn't exist, so with your agreement I used `copperleaf/invoices.csv`, `copperleaf/payments-week-44.csv` and `copperleaf/customers.csv` (for names), and wrote `02-figures-rebuilt.csv`. I also read the step 02 README's published answer, to compare my totals with it.
- **Sources:** balances and overdue amounts are each invoice's `amount − amount_paid` from `invoices.csv`, less the applied payments from `payments-week-44.csv`. Days overdue = 2 November 2026 − `due_date`. The totals (22,009.87 and 17,765.64) are SUM formulas in the sheet.
- **Guesses:** no figure is guessed, but the matching involves **judgment calls** that a person should confirm. They are: applying 281.05 of Station Square's 401.05 to INV-4242 and leaving 120.00 unallocated; applying PAY-9035 as a part payment; and leaving Riverside's "OCT STATEMENT" unapplied. Different choices change the figures (step 02 notes that applying Riverside's payment changes the 1–30 band).
- **Files changed:** none of Copperleaf's files. New: `02-overdue.xlsx`, `02-overdue.md`, `02-figures-rebuilt.csv`. Nothing committed or pushed.

## My own check

- [ ] Re-added the overdue column myself: ______
- [ ] Opened `invoices.csv` for one Harbourline invoice and worked out its days overdue: ______
