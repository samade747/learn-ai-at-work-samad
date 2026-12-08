# Brief 3 hand-off result: invoices due this week

**The brief:** From figures.csv, list every open invoice that falls due from Monday 2 to Friday 6 November 2026, with customer, amount and due date, and the total.

**Run by:** a Claude cloud session, on its own, unwatched (no one checked in during the run)
**Started:** Tuesday 8 December 2026, 20:15:49 UTC
**Finished:** Tuesday 8 December 2026, 20:16:07 UTC (about 18 seconds)

## A note on the input

`step-02-three-deliverables/work/claude/figures.csv` is not in the cloud copy of the repo (it was never pushed), so I rebuilt the open balances myself:

- Started from `copperleaf/invoices.csv` (amount minus amount_paid, status Open).
- Applied only the week-44 payments in `copperleaf/payments-week-44.csv` that clearly match: the reference names the invoice and the payer is that invoice's customer.
- Left out anything unclear (the payment with no invoice reference, the "OCT STATEMENT" payment, the payment quoting INV-9999, the combined Westgate payment and the duplicate Sunny Side payment). None of these is for a customer with an invoice due this week, so they don't change the answer.

## Invoices due Monday 2 to Friday 6 November 2026

| Invoice | Customer | Due date | Invoice amount | Paid in week 44 | Still open |
|---|---|---|---:|---:|---:|
| INV-4247 | Bluebell Tea House | Wed 4 Nov 2026 | 100.99 | 50.49 (PAY-9035, partial) | **50.50** |
| INV-4251 | Corner Cup Coffee Co. | Fri 6 Nov 2026 | 818.52 | none | **818.52** |
| | | | | **Total** | **869.02** |

## Due this week but already cleared (not listed above)

| Invoice | Customer | Due date | Amount | Cleared by |
|---|---|---|---:|---|
| INV-4248 | Northfield Canteen Services | 4 Nov | 1,946.95 | PAY-9011, paid in full |
| INV-4249 | Seven Bridges Hostel | 5 Nov | 696.54 | PAY-9018, paid in full |
| INV-4250 | Peppercorn Noodle Bar | 5 Nov | 447.33 | already marked Paid in invoices.csv |
| INV-4252 | Lakeview Conference Centre | 6 Nov | 1,075.65 | PAY-9008, paid in full |

No invoices fall due on Monday 2 or Tuesday 3 November.

## How to check it

- Filter `invoices.csv` on due_date from 2026-11-02 to 2026-11-06: six rows.
- Search `payments-week-44.csv` for each invoice number: four have a payment, and only INV-4247's is short (100.99 − 50.49 = 50.50).
- 50.50 + 818.52 = 869.02.
