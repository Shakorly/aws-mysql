# Requirements

Cloud: AWS

## Application
Payment and savings app. Users are worldwide.

## Agreed
- RTO: under 1 minute if the main database fails (to be proven by failover tests)
- RPO: zero loss of confirmed transactions if a server or data centre fails
- Cards: a payment provider handles card details; we never store card numbers

## Open questions
- Which payment provider?
- RTO and RPO if a whole AWS region fails?
- Data and traffic, now and in a year?
- What other sensitive data is stored (names, IDs, bank details)?
- Which countries launch first, and in which currencies?
- Which licences and data protection laws apply?
- Monthly budget?

## Scale
- Launch: 1 million users
- 12 months: above 5 million users
- Payments per user per day: not yet known