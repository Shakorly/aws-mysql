# Requirements

Cloud: AWS

## Application
Payment and savings app. Users are worldwide.

## Agreed
- RTO: under 1 minute if the main database fails (to be proven by failover tests)

## Open questions
- How much data can be lost? (RPO)
- How fast must we recover if a whole AWS region fails?
- Data and traffic, now and in a year?
- What sensitive data is stored? Are card numbers involved?
- Which countries launch first, and in which currencies?
- Which licences and data protection laws apply?
- Monthly budget?
