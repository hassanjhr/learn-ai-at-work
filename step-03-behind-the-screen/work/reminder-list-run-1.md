Sources: `step-02-three-deliverables/work/claude/figures.csv` (open invoices, days overdue as of Monday 2 November 2026) and `copperleaf/policies/credit-and-collections-policy.md`, **version 4.0** (effective 1 March 2026), sections 5 (reminder schedule), 4 (holds) and 6.2 (disputes).

# Draft reminder list, run 1: as of Monday 2 November 2026

> **DRAFT ONLY.** Nothing has been sent and nobody has been contacted. Under policy 5.2 and 5.3, a person checks each line against the ledger, then reads and sends every message.

## How this list was made

- An invoice is **overdue** when `days_overdue` is more than 0 (Appendix B).
- Each overdue invoice is given the **highest stage it has reached** on the section 5.1 schedule: 7, 21, 35, 45 or 60 days after the due date.
- **Left out:** INV-4199 (Brickyard Bistro, 1,084.06, 33 days), because it is disputed. Reminders stop for a disputed invoice until the dispute is settled (6.2). Brickyard Bistro's other invoice, INV-4283, is not yet due, so it does not appear either.
- `days_overdue` was checked again for every row below by counting from the due date to 2 November 2026. Every figure matched the CSV.

## Reminder list

| Invoice | Customer | Due date | Days overdue | Amount open | Highest stage reached | Action (5.1) | Who |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| INV-4141 | Harbourline Hotels Group | 2026-08-22 | 72 | 1,414.76 | 60 | Account placed on hold (section 4) | Finance Manager (approves; Credit Controller proposes, 4.3) |
| INV-4161 | Harbourline Hotels Group | 2026-09-05 | 58 | 1,115.12 | 45 | Final notice, signed by the Finance Manager | Finance Manager (Credit Controller drafts, section 11) |
| INV-4193 | Harbourline Hotels Group | 2026-09-25 | 38 | 2,583.78 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| INV-4196 | Pocket Espresso Bar | 2026-09-26 | 37 | 210.07 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| INV-4206 | Pocket Espresso Bar | 2026-10-04 | 29 | 129.15 | 21 | Second reminder, with a statement of the account | Credit Controller |
| INV-4207 | Harbourline Hotels Group | 2026-10-04 | 29 | 2,852.39 | 21 | Second reminder, with a statement of the account | Credit Controller |
| INV-4217 | Seven Bridges Hostel | 2026-10-14 | 19 | 341.14 | 7 | Friendly reminder email | Credit Controller |
| INV-4220 | Riverside Deli | 2026-10-16 | 17 | 495.46 | 7 | Friendly reminder email | Credit Controller |
| INV-4221 | Maple Court Care Home | 2026-10-17 | 16 | 1,487.44 | 7 | Friendly reminder email | Credit Controller |
| INV-4224 | Westgate College Catering | 2026-10-18 | 15 | 3,037.99 | 7 | Friendly reminder email | Credit Controller |
| INV-4231 | Westgate College Catering | 2026-10-24 | 9 | 941.00 | 7 | Friendly reminder email | Credit Controller |
| INV-4234 | Fig & Honey Patisserie | 2026-10-25 | 8 | 187.61 | 7 | Friendly reminder email | Credit Controller |

**Overdue but no stage reached yet (under 7 days), so no action today:**

| Invoice | Customer | Due date | Days overdue | Amount open | First stage due on |
| --- | --- | --- | ---: | ---: | --- |
| INV-4237 | Morning Tide Coffee | 2026-10-28 | 5 | 202.72 | 2026-11-04 (7 days) |
| INV-4238 | Harbourline Hotels Group | 2026-10-28 | 5 | 2,245.74 | 2026-11-04 (7 days) |
| INV-4245 | Fig & Honey Patisserie | 2026-10-31 | 2 | 521.27 | 2026-11-07 (7 days) |

## Totals by stage

| Stage | Invoices | Amount open |
| --- | ---: | ---: |
| 60: hold | 1 | 1,414.76 |
| 45: final notice | 1 | 1,115.12 |
| 35: phone call | 2 | 2,793.85 |
| 21: second reminder | 2 | 2,981.54 |
| 7: friendly reminder | 6 | 6,490.64 |
| Under 7 days | 3 | 2,969.73 |
| **All overdue, not disputed** | **15** | **17,765.64** |
| Left out: disputed (INV-4199) | 1 | 1,084.06 |

## Points for the person who checks this

1. **Harbourline Hotels Group** meets the hold trigger in 4.1, because INV-4141 is more than 60 days overdue. The Credit Controller proposes the hold and the Finance Manager approves it (4.3). Harbourline has five overdue invoices here (10,211.79 in all), at four different stages.
2. **The "highest stage reached" is not the same as "what to send today".** The files used don't show which reminders were already sent. Check the reminder history before sending, so that a customer doesn't get a stage twice or skip one.
3. **The figures come from the learner's step 2 sheet, not straight from the ledger.** Policy 5.2 says to check every reminder against the ledger before it is sent, in case an invoice has been paid or credited since the sheet was made.
4. Reminders use the approved templates (5.2). This list doesn't draft any messages.
