# Working capital cockpit

An interactive calculator for Indian businesses that shows how much cash is locked in day-to-day operations, what it costs, and how to release it.

**Live page:** https://adityavsivaram.github.io/working-capital-cockpit/

## What it does

- **Cash conversion cycle:** days of stock + days to collect from customers − days to pay suppliers, drawn as a timeline.
- **Cash locked and its interest cost** at your borrowing rate.
- **Improvement plan:** cut stock days, collect faster or extend supplier credit, and see the cash released. It warns when supplier credit passes the 45-day limit for micro and small suppliers under Section 43B(h).
- **Dynamic discounting:** converts an early-payment discount into a yearly rate, and shows the discount range where both buyer and supplier gain.
- **Supply chain finance:** compares a supplier's cost of early payment on the buyer's credit (the TReDS model) with its own loan.
- **Just in time vs just in case:** tests whether a buffer stock is worth its carrying cost, and the interest rate at which it stops being worth it.
- **Rate sensitivity:** re-runs every answer at borrowing rates from 2 points below to 3 points above today's.

## Formulas

| Measure | Formula |
|---|---|
| Days of stock (DIO) | inventory ÷ cost of goods × 365 |
| Days to collect (DSO) | receivables ÷ revenue × 365 |
| Days to pay (DPO) | payables ÷ cost of goods × 365 |
| Cash conversion cycle | DIO + DSO − DPO |
| Cash locked | inventory + receivables − payables |
| Cash released | days cut from stock × COGS ÷ 365 + days cut from collection × revenue ÷ 365 + days added to supplier credit × COGS ÷ 365 |
| Discount as a yearly rate | d ÷ (1 − d) × 365 ÷ days early |
| Supply chain finance cost | invoice × rate × days ÷ 365 (simple interest) |
| Buffer carrying cost | buffer value × (borrowing rate + other holding cost) |
| Expected loss prevented | chance of disruption × days covered × margin lost per day |

## Sources

- RBI Monetary Policy Statement, 4 December 2026 (repo rate 6.00%)
- CII on TReDS invoice discounting volumes
- Section 43B(h) of the Income Tax Act (payments to micro and small enterprises)

## Notes

- The company figures loaded on first visit are a sample. The borrowing and financing rates are examples, not bank quotes.
- Inputs are saved only in the visitor's own browser.
- A decision aid, not financial or tax advice.

Built by Aditya V Sivaram Poduri.
