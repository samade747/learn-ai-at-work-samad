# For Amira: "Bringing QuickBooks Financial Platform into Claude"

**Announcement:** [Bringing QuickBooks Financial Platform into Claude](https://claude.com/resources/articles/intuit-quickbooks-in-claude), Anthropic, **dated 8 December 2026**. Read and checked against the page on 8 December 2026, using the four questions in chapter 1.6 of *The AI Agent Factory*.

**What is lasting.** The move from message to task is the real shift here. You no longer ask Claude what to do and then do it yourself. You ask it to "categorize transactions, reconcile accounts, manage bills, and draft reminders for overdue invoices", and it does the work on the books while a person approves each change before it is saved. That pattern (the AI prepares, a person approves, every change is traced) matches our policy (§1.2) and will outlast this product.

**What this product is today.**
1. *Rung:* task (agent). It finishes jobs you give it, but it holds no role: nobody owns it as a worker, and it has no written limits of ours.
2. *Where it runs and what is kept:* the books "stay in QuickBooks", and each change carries "a traceable ID" linking it to the chat behind it. The record survives, not the chat.
3. *Acting as:* the QuickBooks account you connect, with read and write access to the general ledger. You approve each change and each rule, and can disconnect at any time.
4. *Status:* new today, "in the U.S. on all Claude plans"; the accountants' plugin is "beta in the U.S."; some features depend on your QuickBooks plan.

**What it would change for Copperleaf.** Matching payments to invoices and listing who is late are the jobs it is built for, and reminders arrive as drafts we approve.

**What it wouldn't change.** We don't use QuickBooks (our sales ledger is `invoices.csv`), and the page names only the U.S. Its setup connects bank accounts, but our policy says bank details are never uploaded to an AI tool (§10.2). A person still reads and sends every reminder (§5.3), and holds, credit notes and write-offs are still approved by the people in §11. The usage figures (85,000 businesses, 120,000 reconciliations) are the vendors' claims, not something we have tested.
