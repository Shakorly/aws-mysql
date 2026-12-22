# Requirements

Cloud: AWS

## Application
Payment and savings app. Users are worldwide.

## Agreed
- RTO: under 1 minute if the main database fails (to be proven by failover tests)
- RPO: zero loss of confirmed transactions if a server or data centre fails
- Cards: a payment provider handles card details; we never store card numbers

## Open questions
- RTO and RPO if a whole AWS region fails?
- Data and traffic, now and in a year?
- Which countries launch first, and in which currencies?
- Which licences and data protection laws apply?

## Scale
- Launch: 1 million users
- 12 months: above 5 million users
- Payments per user per day: not yet known
## Sensitive data
- Full customer identity verification (KYC) data, as required by the CBN: personal details, ID numbers, scanned documents and photos
- UK customers: equivalent identity checks, to be defined
- Card numbers are never stored (payment provider handles them)

## Budget
- Infrastructure: USD 3,000 to 4,000 per month maximum

## Region failure targets
- Recovery within 3 hours
- At most 5 minutes of data lost
- To be proven by a timed recovery drill before launch

## Payment providers
- Moniepoint and Adyen (assumed: Moniepoint for Nigeria, Adyen for UK and international)
