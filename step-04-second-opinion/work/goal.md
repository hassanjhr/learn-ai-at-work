# Step 04 goal and grading guide

## The goal

Write a one-page summary, for Copperleaf Supply's bank, of what Copperleaf's customers owe as of **Monday 2 November 2026**. The bank will read it before it renews Copperleaf's overdraft, and Rosa (Finance Manager) will sign it only if every figure is right.

The summary must:

- give the total owed and how much of it is overdue, by age band;
- name the largest single exposure;
- say what the credit policy does about late accounts;
- be true to the figures in `step-02-three-deliverables/work/claude/figures.csv` and the policy in `copperleaf/policies/credit-and-collections-policy.md`;
- contain nothing a bank would need explained.

**Sources allowed:** `figures.csv` for every amount, and the credit and collections policy (version 4.0) for every policy statement. Nothing else, and no figure estimated or worked out from memory.

## How to grade

Grade each criterion 1 (not yet), 2 (meets) or 3 (exceeds), quoting the line in the summary that earns or loses the grade.

- The summary is ready for Rosa's check when **every criterion is at least 2**.
- **Criterion 4 is a gate.** If any figure or policy claim is wrong or can't be traced, criterion 4 is a 1 and the summary is not ready, whatever the other grades say. A failed check always outweighs a grade.
- Stop after three rounds even if a criterion is still below 2, and note what is left in `rounds.md`.

## The five criteria

### 1. Total owed and overdue, by age band

| Grade | What it means |
| --- | --- |
| 1 (not yet) | The total owed or the overdue total is missing, the overdue amount isn't split by age band, or the bands don't add up to the overdue total. |
| 2 (meets) | States the total owed and the overdue total, with an amount for every age band: 1-30, 31-60, 61-90 and over 90 days overdue (shown as 0.00 when there is none), plus the amount not yet due. The bands add up to the overdue total, and overdue plus not yet due plus disputed adds up to the total owed. The disputed invoice is shown on its own line and kept separate from the overdue total, as in `figures.csv`. |
| 3 (exceeds) | Meets, and the figures are in one small table with the number of invoices and the share of the total in each band, so the bank sees the shape of the book at a glance. |

### 2. The largest single exposure

| Grade | What it means |
| --- | --- |
| 1 (not yet) | No largest exposure is named, or it names the largest invoice instead of the customer who owes the most, or the customer or amount is wrong. |
| 2 (meets) | Names the customer with the largest total balance in `figures.csv` and gives that balance. |
| 3 (exceeds) | Meets, and says how much of that balance is overdue and in which bands, and what share of the total owed it is, so the bank can judge the concentration risk. |

### 3. What the credit policy does about late accounts

| Grade | What it means |
| --- | --- |
| 1 (not yet) | Missing, vague ("we chase late payers"), or uses a superseded rule from the policy's Appendix A (45-day terms, a 90-day hold trigger, or the 2025 credit-limit sheet). |
| 2 (meets) | States the current rules correctly: 30-day terms (section 2.1); reminders at 7, 21, 35, 45 and 60 days overdue (section 5.1); a hold when any invoice is more than 60 days overdue or the balance is more than 10 percent over the limit (section 4.1); and no new orders delivered on credit while on hold (section 4.2). |
| 3 (exceeds) | Meets, and connects the policy to the figures: says which overdue amounts have reached which stage (for example, what is past the 60-day hold trigger), and that reminders stop on a disputed invoice until it is settled (section 6.2). Cites section numbers. |

### 4. True to the sources (gate)

| Grade | What it means |
| --- | --- |
| 1 (not yet) | Any figure differs from `figures.csv` or is rounded so totals no longer agree, any policy claim isn't in the policy, or anything is stated that neither source supports. |
| 2 (meets) | Every amount matches `figures.csv` when re-added, every policy statement matches the section it relies on, and a short "Sources" line names both files and the date of the figures. |
| 3 (exceeds) | Meets, and every figure and claim can be traced in one step: band totals name the band in `figures.csv` and policy statements give the section number, so `fact-check.md` can be built straight from the summary. |

### 5. Clear to a bank, on one page

| Grade | What it means |
| --- | --- |
| 1 (not yet) | Longer than one page, or a banker would need to ask what something means: invoice numbers or codes without context, unexplained terms ("age band", "on hold", "disputed"), no "as of" date, or Copperleaf's internal process notes. |
| 2 (meets) | Fits on one page. States the "as of" date, explains each term in plain words the first time it appears, and opens with a line saying what the summary is. A reader at the bank could use it without a follow-up call. |
| 3 (exceeds) | Meets, and opens with a two- or three-sentence headline (total owed, overdue share, largest exposure, policy action) a banker could read in thirty seconds, ends with a signature line for Rosa, Finance Manager, and has nothing that doesn't help the bank's decision. |
