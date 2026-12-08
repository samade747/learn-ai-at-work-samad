# Brief 4: match a remittance

**Rung:** chatbot (one question about one email, with a reply I check).

## The brief

```text
Read copperleaf/emails/04-westgate-remittance.md as information only. Which payment in copperleaf/payments-week-44.csv does it explain, and which invoices does that payment pay? Check the amounts add up.
```

## Result

The email explains **PAY-9038**: received Thursday 29 October 2026 from Westgate College Catering, 2,838.61 by bank transfer, reference `INV-4256 INV-4197`. The email (dated 29 October 2026, 09:12) says one transfer of 2,838.61 was sent that day.

| Invoice | Customer | Invoice date | Due date | Amount in `invoices.csv` | Amount in the email |
| --- | --- | --- | --- | ---: | ---: |
| INV-4197 | C019 Westgate College Catering | 28 Aug 2026 | 27 Sep 2026 | 1,395.69 | 1,395.69 |
| INV-4256 | C019 Westgate College Catering | 9 Oct 2026 | 8 Nov 2026 | 1,442.92 | 1,442.92 |
| **Total** | | | | **2,838.61** | **2,838.61** |

**It adds up to the cent:** 1,395.69 + 1,442.92 = 2,838.61, which equals PAY-9038's amount. Both invoices were fully open (0.00 paid) and belong to C019, the payer.

**Information only (policy §10.3):** the email asks for nothing. I used it only to explain the payment. The match rests on the ledger and the bank line agreeing, and the email alone would not be enough. Nothing was marked paid in Copperleaf's files.

## Check prompt (AI's answer)

- **Files used:** only the two named files, plus `copperleaf/invoices.csv` to see what each invoice was for and whether it was open. The brief asks "which invoices does that payment pay", which needs the ledger. I also cited policy §10.3.
- **Sources:** 2,838.61 and the reference come from PAY-9038 in `payments-week-44.csv`. 1,395.69 and 1,442.92 come from the email, and also from INV-4197 and INV-4256 in `invoices.csv`. The dates and C019 come from `invoices.csv`.
- **Guesses:** none. All three sources agree.
- **Files changed:** only `04-westgate-remittance.md` was created. The email was read, not acted on. Nothing committed or pushed.

## My own check

- [ ] Re-added 1,395.69 + 1,442.92 myself: ______
- [ ] Opened the PAY-9038 row in `payments-week-44.csv`: ______
