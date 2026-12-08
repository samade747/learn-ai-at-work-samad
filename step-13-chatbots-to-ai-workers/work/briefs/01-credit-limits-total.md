# Brief 1: a question (total of credit limits)

**Rung:** chatbot (one message, one reply).

## The brief

```text
From copperleaf/customers.csv, what is the total of all customers' credit limits? Show the sum.
```

## Result

Source: `copperleaf/customers.csv`, column `credit_limit`, 30 customers (C001 to C030). This is the only valid source of credit limits (policy §3.2), so I didn't use `archive/credit-limits-2025.csv`.

| Customers | Limits | Subtotal |
| --- | --- | --- |
| C001–C010 | 25,000 + 2,500 + 3,000 + 6,000 + 2,500 + 8,000 + 10,000 + 12,000 + 1,500 + 3,000 | 73,500 |
| C011–C020 | 4,000 + 9,000 + 5,000 + 2,000 + 7,000 + 2,000 + 8,000 + 6,000 + 15,000 + 3,000 | 61,000 |
| C021–C030 | 6,000 + 4,000 + 5,000 + 7,000 + 3,000 + 10,000 + 12,000 + 4,000 + 9,000 + 4,000 | 64,000 |
| **Total** | 73,500 + 61,000 + 64,000 | **198,500** |

## Check prompt (AI's answer)

- **Files used:** only `copperleaf/customers.csv`, the file named. I also cited policy §3.2 from `copperleaf/policies/credit-and-collections-policy.md`, which I had read for the ladder. I used it only to explain why I left out the archive, not for any figure.
- **Sources:** all 30 limits and the 198,500 total come from the `credit_limit` column of `customers.csv` (rows C001 to C030). The three subtotals are my own sums of those rows.
- **Guesses:** none. Every number comes from the file or is a sum of it. The one assumption is that "all customers" means all 30 rows in the file.
- **Files changed:** none of Copperleaf's files. I created only `work/briefs/01-credit-limits-total.md`, which the step asks for. Nothing was committed or pushed.

## My own check

- [ ] Re-added one subtotal myself: ______
- [ ] Opened `customers.csv` and checked one row (customer, limit): ______
