# IFRS 17 GMM Mini-Model (Excel)

A small Excel model of a 10-year term life insurance group under IFRS 17,
using the General Measurement Model (GMM).

## What it does
- Projects policies in force, deaths, lapses, premiums, claims and expenses
- Discounts cash flows at a flat locked-in rate
- Calculates the risk adjustment, fulfilment cash flows and the CSM at initial recognition
- Rolls the CSM forward year by year (interest and release using coverage units)
- Produces insurance revenue, insurance service expenses, finance income/expense
  and a year-end balance sheet
- Includes reconciliation checks on every sheet

## Workbook structure
| Sheet | Purpose |
|---|---|
| Assumptions | All inputs |
| Cash flows | Policy numbers and projected cash flows |
| Discounting | Discount factors and present values |
| Initial recognition | Risk adjustment, fulfilment cash flows, CSM |
| CSM roll-forward | Opening, interest, release, closing |
| Outputs | P&L, liability roll-forward, balance sheet |
| Summary | Key results, checks, methodology |

## Key results (illustrative inputs)
- CSM at initial recognition: 321,206
- Risk adjustment: 60,747
- Total profit over 10 years: 355,612 (equals undiscounted premiums - claims - expenses)

## Simplifications
- Single group and cohort, annual time steps
- Illustrative mortality table (not a published table)
- Risk adjustment is a percentage load on PV of claims
- Actual experience equals expected (no experience variances)
- Coverage units not discounted; CSM released at year end
- Profitable group only in the outputs; no reinsurance, PAA, VFA or transition
