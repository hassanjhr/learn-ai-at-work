Made by: ChatGPT (independent second reviewer)

# Second opinion on bank-summary.md

The core balances, ageing totals, invoice counts, largest exposure and Harbourline breakdown all reconcile exactly to figures.csv. No arithmetic error was found.

## 1. "Overdue invoices are chased at 7, 21, 35, 45 and 60 days (section 5.1)."

What is wrong: section 5.1 does not prescribe a chase at 60 days. At 60 days the action is "Account placed on hold". The chasing actions are at 7, 21, 35 and 45 days. goal.md uses the same wording, so the summary follows the guide but not the policy.
Confidence: very high.

Decision: accepted. I checked section 5.1: the 60-day row says "Account placed on hold (section 4)". The chase stops at 45 days, and 60 days is the hold.

## 2. "Amounts 1-30 days overdue get written reminders at 7 and 21 days."

What is unclear: read literally, it says every amount in the 1-30 band has had both reminders. figures.csv has 1-30 day invoices at 2, 5, 8, 9, 15, 16, 17, 19 and 29 days, so the 2- and 5-day invoices have not reached the 7-day reminder yet.
Confidence: high.

Decision: accepted. INV-4245 (2 days), INV-4237 and INV-4238 (5 days) have not reached the first reminder at 7 days.

## 3. "its oldest invoice has passed our credit policy's 60-day hold trigger" / "Harbourline's 1,414.76 invoice is 72 days overdue."

What is missing: the summary never says whether Harbourline is actually on hold. Section 4.3 says the Credit Controller proposes a hold and the Finance Manager approves it, and neither source shows whether that has happened.
Confidence: medium-high.

Decision: accepted. The summary should say that a hold needs the Finance Manager's approval (section 4.3), and Rosa should confirm Harbourline's status before she signs.