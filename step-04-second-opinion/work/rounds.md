# Step 04 rounds

## Round 1

**Reviewed:** `step-04-second-opinion/work/bank-summary.md`, the version in the clone (645 words), against `goal.md`.
**Checked against:** `step-02-three-deliverables/work/claude/figures.csv` and `copperleaf/policies/credit-and-collections-policy.md` (version 4.0).
**Reviewer note:** the same Claude that drafted the summary did this review, so it is not an independent second opinion. Step 04 still needs one from a different AI or a fresh chat.

**Result: not ready for Rosa's check.** Criterion 4 (the gate) is a 1, and criterion 5 is a 1.

| # | Criterion | Grade |
| --- | --- | :---: |
| 1 | Total owed and overdue, by age band | 3 |
| 2 | The largest single exposure | 3 |
| 3 | What the credit policy does about late accounts | 3 |
| 4 | True to the sources (gate) | **1** |
| 5 | Clear to a bank, on one page | **1** |

### Figure check

Every amount was re-added from `figures.csv`, and all of them match:

- **Bands:** 1-30 is 12,441.91 (11 invoices), 31-60 is 3,908.97 (3), 61-90 is 1,414.76 (1), over 90 is 0.00 (0) and not yet due is 18,028.55 (24).
- **Overdue total:** 17,765.64 (15 invoices). Adding the four bands gives the same figure.
- **Disputed:** 1,084.06 (1 invoice, Brickyard Bistro, 33 days).
- **Total owed:** 36,878.25 (40 invoices). Overdue plus not yet due plus disputed gives the same figure.
- **Harbourline Hotels Group:** 10,211.79 on 5 invoices. It splits into 5,098.13 at 1-30 days, 3,698.90 at 31-60 days and 1,414.76 at 61-90 days. Its invoices are 72 and 58 days overdue, as the summary says.
- **The Lantern Room:** 6,484.91, all of it not yet due.
- **Shares of the total owed:** 48.9%, 33.7%, 10.6%, 3.8%, 0.0%, 48.2%, 2.9% and 27.7%, all correct to one decimal place. The rounding note is accurate.

The figures are not the problem. The problems are two statements the sources don't support, and the length.

### 1. Total owed and overdue, by age band: 3

Earns it: the table gives every band, the invoice count and the share for each, for example "| Overdue 61-90 days | 1 | 1,414.76 | 3.8% |" and "| Overdue more than 90 days | 0 | 0.00 | 0.0% |". The disputed invoice sits on its own line, "Disputed (held apart, see below) | 1 | 1,084.06 | 2.9%", outside the overdue total, and "Overdue 17,765.64 + not yet due 18,028.55 + disputed 1,084.06 = 36,878.25" shows that everything adds up.

### 2. The largest single exposure: 3

Earns it: "Harbourline Hotels Group owes 10,211.79 on five invoices, 27.7 percent of everything owed. All of it is overdue: 5,098.13 is 1-30 days overdue, 3,698.90 is 31-60 days overdue and 1,414.76 is 61-90 days overdue (72 days)." It names the customer rather than the largest invoice, and gives the bands and the share, so the bank can judge how concentrated the risk is.

### 3. What the credit policy does about late accounts: 3

Earns it:

- 30-day terms (2.1).
- Reminders at "7, 21, 35, 45 and 60 days" (5.1).
- Both hold triggers, ">60 days overdue … or … more than 10 percent over the customer's credit limit" (4.1).
- No new orders delivered on credit while on hold (4.2).
- Disputes stop reminders (6.2).

None of the superseded Appendix A rules appear. The summary links the rules to the figures ("has also passed the 45-day final notice") and cites a section for each rule.

Weak spot: "The 1-30 day group (12,441.91) is at the reminder stage" is loose. Three invoices in that band, at 2 and 5 days overdue, have not yet reached the first reminder at 7 days.

### 4. True to the sources (gate): 1

Loses it: "that account is on hold and receives no new orders on credit (sections 4.1 and 4.2)", and in the headline, "so no new orders are delivered to it on credit".

Neither source says Harbourline is on hold. `figures.csv` shows only status `Open`. The policy says a hold is proposed by the Credit Controller and approved by the Finance Manager (4.3). The sources support "has passed the 60-day hold trigger", not "is on hold". Rosa would be signing a statement about an action that may not have happened.

Smaller problems:

- "the customer has formally challenged it": the word "formally" isn't in either source.
- "is at the reminder stage": see criterion 3.

What would reach 3 once the claim is fixed: every policy statement cites a section, and the Sources line names both files and the date. But the customer totals and shares are sums over several rows, and the band labels don't use the `age_band` names in `figures.csv`, so not every figure can be traced in one step.

### 5. Clear to a bank, on one page: 1

Loses it: the summary does not fit on one page. Rendered to Word or PDF with default styles, it runs about 40 percent onto a second page. Everything from "What our credit policy does about late accounts" to the Sources line falls on page 2, including Rosa's signature line.

Otherwise it would be a 3:

- It opens with "This is a one-page summary, for our bank…".
- It has a three-sentence headline.
- It gives the "as of" date.
- It explains its terms: "receivables", "overdue", "age band", "disputed" and "on hold".
- It has a signature line for Rosa.

Two things don't help the bank: the internal steps ("two reminders, a phone call, a final notice signed by the Finance Manager") and the repository file paths in the Sources line.

### The three changes that would most improve it

1. **Replace the "on hold" claim (fixes the gate).** In the headline and in "Where the overdue amounts stand", say Harbourline's 72-day invoice "has passed the policy's 60-day hold trigger (section 4.1)". Don't say the account is on hold or that orders have stopped, unless Rosa confirms it and the summary cites where that is recorded.
2. **Cut it to one page.**
   - Shorten the reminder bullet to the days alone (5.1).
   - Fold the rounding note into a short footnote.
   - Merge "Where the overdue amounts stand" into the hold bullet and the dispute bullet.
   - Drop "formally" and "The next largest balance…" if space is still short.
3. **Make every line exact and traceable in one step.**
   - Change "the 1-30 day group is at the reminder stage" to something true. For example: amounts 1-30 days overdue get written reminders at 7 and 21 days (5.1).
   - Label the bands with the `age_band` names in `figures.csv`.
   - Say that customer totals are the sum of that customer's rows in `figures.csv`.

## Round 2

**Reviewed:** `bank-summary.md` after the round 1 changes, against `goal.md`.
**Checked against:** `figures.csv` and the credit and collections policy (version 4.0).
**Reviewer note:** the same Claude drafted, reviewed and revised the summary. This is still not the independent second opinion that Step 04 needs.

**Result: ready for Rosa's check.** Every criterion is at least 2, and the gate (criterion 4) passes.

| # | Criterion | Round 1 | Round 2 |
| --- | --- | :---: | :---: |
| 1 | Total owed and overdue, by age band | 3 | 3 |
| 2 | The largest single exposure | 3 | 3 |
| 3 | What the credit policy does about late accounts | 3 | 3 |
| 4 | True to the sources (gate) | 1 | **2** |
| 5 | Clear to a bank, on one page | 1 | **3** |

### Figure check

Every amount in the summary was re-added from `figures.csv`, and all of them match:

- 36,878.25, 17,765.64, 18,028.55, 12,441.91, 3,908.97, 1,414.76, 0.00 and 1,084.06
- 10,211.79, 5,098.13 and 3,698.90 for Harbourline Hotels Group
- the invoice counts 24, 11, 3, 1, 0, 15, 1 and 40
- every share of the total owed

No other amounts appear in the summary.

### 1. Total owed and overdue, by age band: 3

Earns it: one table gives every band with its invoice count and share, for example "| 61-90 days overdue | 1 | 1,414.76 | 3.8% |" and "| Over 90 days overdue | 0 | 0.00 | 0.0% |". The disputed invoice has its own row, "| Disputed (see below) | 1 | 1,084.06 | 2.9% |", outside the overdue total. "Overdue 17,765.64 + not yet due 18,028.55 + disputed 1,084.06 = 36,878.25" shows the totals agree.

### 2. The largest single exposure: 3

Earns it: "Harbourline Hotels Group owes 10,211.79 (the sum of its five invoices), 27.7 percent of the total. All of it is overdue: 5,098.13 at 1-30 days, 3,698.90 at 31-60 days and 1,414.76 at 61-90 days (72 days)."

### 3. What the credit policy does about late accounts: 3

Earns it: the summary gives all the current rules with their sections:

- "customers pay within 30 days of invoice (section 2.1)"
- reminders at "7, 21, 35, 45 and 60 days (section 5.1)"
- both hold triggers (section 4.1)
- "no new orders delivered on credit (section 4.2)"
- disputes (section 6.2)

It also links the rules to the figures: "all three 31-60 day invoices (3,908.97) are past the 35-day stage" and "Harbourline's 1,414.76 invoice is 72 days overdue".

The round 1 weak spot is fixed. "Amounts 1-30 days overdue get written reminders at 7 and 21 days" is now accurate.

Small loss: the summary no longer says that Harbourline's 58-day invoice has passed the 45-day final notice. That isn't wrong, just less detail.

### 4. True to the sources (gate): 2

Earns 2: the round 1 failure is fixed. The headline says the oldest invoice "has passed our credit policy's 60-day hold trigger (section 4.1)", and the hold bullet says "Harbourline's 1,414.76 invoice is 72 days overdue". The summary no longer claims the account is on hold. "Formally" is gone. Every policy statement now matches the section it cites. The Sources line names both files and the date of the figures: "figures.csv (as of 2 November 2026); credit-and-collections-policy.md (version 4.0)".

Short of 3:

- The Sources line gives the file names without their folders, so someone checking has to find the files first.
- The Harbourline total (five rows) and every share are calculated, so they can't be read off `figures.csv` in one step.
- "it is kept out of the overdue total until settled": the "until settled" part is a reasonable reading of the policy, but neither source says it outright.

### 5. Clear to a bank, on one page: 3

Earns it:

- It now fits on one page: rendered to Word or PDF with default styles, as in round 1, it is one page with Rosa's signature line on it.
- It opens with "A one-page summary for our bank of what Copperleaf Supply's customers owe ("receivables").", has a three-sentence headline, and gives the "as of" date in the title.
- It explains its terms in plain words where they first appear: "overdue, meaning past its due date", "age band", "**Disputed** means the customer has challenged the invoice" and "on hold", with no new orders delivered on credit.
- It ends with "Signed: ______ Rosa, Finance Manager".

Caution: it fills the page exactly. Adding a line, or using a larger font, pushes the Sources line onto page 2.

### What is left (optional; nothing here blocks Rosa's check)

1. To reach 3 on criterion 4, give the folder path for each file in the Sources line, and say the shares are worked out from `figures.csv`. Something else would then have to shrink to keep the page.
2. Change "kept out of the overdue total until settled" to "shown apart from the overdue total, as in the figures".
3. Get the independent second opinion from a different AI or a fresh chat before Rosa's check.
