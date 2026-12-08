# Hand-off: brief 3 run on its own

## The task handed off

Brief 3, word for word: "From figures.csv, list every open invoice that falls due from Monday 2 to Friday 6 November 2026, with customer, amount and due date, and the total."

## How I handed it off

- I gave it to a **Claude cloud session** from my Claude project, not a scheduled task.
- The instruction was complete on its own: the brief; that `figures.csv` is missing from the fork, so rebuild open balances from `copperleaf/invoices.csv` using only week-44 payments that clearly match, and say so; record start and end times; save the result as `step-13-chatbots-to-ai-workers/work/hand-off-result.md`; send nothing; never commit or push.
- I did not watch it or answer questions while it ran. I came back for the result.

## Where it ran

- In a **cloud copy** of my GitHub fork (`samade747/learn-ai-at-work-samad`, branch `claude/project-thread-unofd9`), on a borrowed computer in Anthropic's cloud. **Not on my computer**, and not in my local folder `C:\D\samad\learn-ai-at-work-samad`.
- That is the book's **execution environment** idea: the work ran somewhere else. Because the cloud copy is thrown away later, the result only **persists** once I copy it into my folder and commit it myself.
- The cloud copy didn't have my step 02 `figures.csv` (it was never pushed), which is why the session had to rebuild the figures. A hand-off only sees what's in the fork.

## How long it took

- Started 20:15:49 UTC, result saved 20:16:07 UTC on Tuesday 8 December 2026: **about 18 seconds** of work (under a minute from hand-off to result).

## Did it match brief 3?

**Yes, exactly.**

| | My brief 3 result | Hand-off result |
|---|---:|---:|
| INV-4247 Bluebell Tea House, due Wed 4 Nov | 50.50 | 50.50 |
| INV-4251 Corner Cup Coffee Co., due Fri 6 Nov | 818.52 | 818.52 |
| **Total** | **869.02** | **869.02** |

- Both runs left INV-4247 at 50.50 after the 50.49 part payment (PAY-9035), and both left out INV-4248, INV-4249 and INV-4252 (paid in full last week) and INV-4250 (already Paid).
- The hand-off added one thing mine didn't: a table of the invoices due this week that were already cleared, which makes the check easier.
- The comparison was made only after the hand-off finished, so it couldn't steer the result.

## Checked

- [ ] I re-added the total myself: 50.50 + 818.52 = 869.02
- [ ] I opened `invoices.csv` and `payments-week-44.csv` and found INV-4247 (100.99, PAY-9035 50.49) and INV-4251 (818.52, no payment)
- [ ] The hand-off sent nothing and changed nothing but `hand-off-result.md` (and this note)
