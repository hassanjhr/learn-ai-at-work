# My checks — Step 02

## Rosa's decisions

- Apply PAY-9035's 50.49 to INV-4247 as a part payment (50.50 stays open).
- Apply 281.05 of PAY-9036 to INV-4242; hold the 120.00 extra as unallocated (policy 8.1).
- Apply PAY-9038: 1,395.69 to INV-4197 and 1,442.92 to INV-4256, as Westgate's remittance (emails/04) shows.
- Hold PAY-9037 (Riverside) until Ben confirms with the customer.
- Hold PAY-9039, PAY-9040, PAY-9041 and PAY-9042 until the customer is contacted (policy 8.2).

## Checks (instruction 4)

- Grand total by hand: the open amounts in figures.csv add up to 36,878.25. Claude reported 36,878.25. Match: yes.
- Three ages by hand (to 2 Nov 2026):
  - INV-4141, due 22 Aug 2026: 72 days, band 61-90. Match: yes.
  - INV-4217, due 14 Oct 2026: 19 days, band 1-30. Match: yes.
  - INV-4251, due 6 Nov 2026: -4 days, band not yet due. Match: yes.
- Payments applied: INV-4260 (PAY-9006, 467.51) and INV-4235 (PAY-9007, 270.69) were paid by matched payments and are not in figures.csv. Match: yes.
- Rosa's part payment: INV-4247 shows 50.50 still open, so PAY-9035 was applied as she approved. Match: yes.
- Rosa's other decisions: INV-4242, INV-4197 and INV-4256 are not in figures.csv, so PAY-9036 and PAY-9038 were applied as she approved. Match: yes.
- Claude's plan said 34 matched payments, which matches Step 01. Match: yes.
- Unallocated: 2,413.22 (PAY-9036's 120.00 extra plus the five held payments).

## Checks (instruction 9)

- The disputed invoice (INV-4199, Brickyard Bistro, 1,084.06) is on its own line and is not counted in the bands, in the sheet, the memo and the slides. Match: yes.
- The sheet uses formulas: Summary!B8 = 36,878.25 (=SUM(B2:B7)), and every band total is a formula over the Invoices tab, not a typed number. Match: yes.
- The formulas cover every row: I added a test row of 1,000.00, not yet due, at the bottom of the Invoices tab. Not yet due went from 18,028.55 to 19,028.55 and the grand total from 36,878.25 to 37,878.25. After deleting the row, both came back. Match: yes.
- Filter: the .xlsx copy has a filter on the Invoices header row (A1:I41). The online sheet can't store a filter, so the filter is only in the .xlsx copy.
- All three agree: the total owed is 36,878.25 and the overdue total is 17,765.64 in the sheet, the memo and the slides. Match: yes.
- No rounded figures: the slides show every figure in full (for example 36,878.25, not "36.9k"), and slide 3 shows each band amount beside its bar. Match: yes.
- All three are still private: Share on the sheet, the memo and the slides shows "Only you". Match: yes.
- The copies match: aged-receivables.xlsx, overdue-memo.docx and monday-slides.pptx in work/claude/ show the same total owed as their artifacts, and the memo copy has my 6a changes. Match: yes.
- Every policy claim in the memo is right: I checked sections 4.1-4.4, 5.1-5.3, 6.2, 6.3, 8.1 and 11 against the policy. The memo uses the 60-day hold, not the superseded 90-day rule (Appendix A). Match: yes.
- Credit limits in the memo match customers.csv: Harbourline 25,000, Pocket Espresso Bar 1,500, Brickyard Bistro 6,000. Match: yes.