# Fact check: bank-summary.md

Every figure and every policy claim in the final summary, one per line, with where it comes from.

## Figures

| # | In the summary | Where it comes from | Checked |
| --- | --- | --- | --- |
| 1 | Total owed 36,878.25 | Sum of amount_open, all rows in figures.csv | Yes, added in Excel |
| 2 | 40 unpaid invoices | Number of rows in figures.csv | Yes |
| 3 | Overdue 17,765.64 (48.2 percent) | Band totals 1-30 + 31-60 + 61-90 + over 90 | Yes, added in Excel |
| 4 | 1,414.76 more than 60 days overdue | Band total 61-90 (INV-4141) | Yes |
| 5 | Not yet due: 24 invoices, 18,028.55, 48.9% | Band total, not yet due | Yes |
| 6 | 1-30 days overdue: 11 invoices, 12,441.91, 33.7% | Band total, 1-30 | Yes |
| 7 | 31-60 days overdue: 3 invoices, 3,908.97, 10.6% | Band total, 31-60 | Yes |
| 8 | 61-90 days overdue: 1 invoice, 1,414.76, 3.8% | Band total, 61-90 | Yes |
| 9 | Over 90 days overdue: 0 invoices, 0.00, 0.0% | No rows in that band | Yes |
| 10 | Total overdue: 15 invoices, 17,765.64, 48.2% | Sum of the four overdue bands | Yes |
| 11 | Disputed: 1 invoice, 1,084.06, 2.9% | INV-4199, age_band "disputed" | Yes |
| 12 | Total owed: 40 invoices, 36,878.25, 100.0% | Overdue + not yet due + disputed | Yes |
| 13 | Rounded: overdue bands add to 48.1 percent | 33.7 + 10.6 + 3.8 + 0.0 | Yes |
| 14 | Brickyard Bistro, 1,084.06, 33 days past due | INV-4199 row | Yes |
| 15 | Harbourline Hotels Group owes 10,211.79, 27.7 percent of the total | Customer total, 5 rows (INV-4141, INV-4161, INV-4193, INV-4207, INV-4238) | Yes |
| 16 | Harbourline 5,098.13 at 1-30 days | INV-4207 2,852.39 + INV-4238 2,245.74 | Yes |
| 17 | Harbourline 3,698.90 at 31-60 days | INV-4161 1,115.12 + INV-4193 2,583.78 | Yes |
| 18 | Harbourline 1,414.76 at 61-90 days, 72 days | INV-4141 row | Yes |
| 19 | All three 31-60 day invoices (3,908.97) are past the 35-day stage | INV-4161 58, INV-4193 38, INV-4196 37 days | Yes |

## Policy claims

| # | In the summary | Policy section | Checked |
| --- | --- | --- | --- |
| 20 | Credit policy version 4.0 | Header table: Version 4.0 | Yes |
| 21 | Customers pay within 30 days of invoice | 2.1 | Yes |
| 22 | Overdue invoices are chased at 7, 21, 35 and 45 days, and at 60 days the account is placed on hold | 5.1 table | Yes |
| 23 | In the 1-30 day band, only invoices at least 7 days overdue have reached the first reminder | 5.1 (first reminder at 7 days); figures.csv has 1-30 day invoices at 2 and 5 days | Yes |
| 24 | Harbourline's oldest invoice has passed the 60-day hold trigger | 4.1 | Yes |
| 25 | On hold means no new orders on credit | 4.2 | Yes |
| 26 | An account goes on hold if any invoice is over 60 days overdue or its balance is over 10 percent above its credit limit | 4.1 | Yes |
| 27 | The Credit Controller proposes a hold; the Finance Manager approves it | 4.3 | Yes |
| 28 | The figures don't show if Harbourline is on hold | figures.csv shows status "Open" only | Yes |
| 29 | Reminders stop on a disputed invoice until it is settled; other invoices are still chased | 6.2 | Yes |
| 30 | Disputed means the customer has challenged the invoice; it is shown apart from the overdue total, as in the figures | 6.1 (a dispute is raised by the customer); figures.csv age_band "disputed" | Yes |

## Largest exposure

- Largest balance in figures.csv: Harbourline Hotels Group, 10,211.79.
- Its credit limit in customers.csv: 25,000. The balance is within the limit, so the 10 percent rule in 4.1 does not apply; only the 60-day rule does.

## Nothing extra

- The earlier sentence "it is kept out of the overdue total until settled" was not fully supported: "until settled" is not stated in either source. Fixed: the summary now says "it is shown apart from the overdue total, as in the figures".
- To keep the summary on one page after that change, "the" was dropped from the rounding note. No figure changed.

Checked by Hassan Jawaid, 11 December 2026