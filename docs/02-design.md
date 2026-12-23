# Design decisions

## 001 - How MySQL runs
- Decision: self-managed MySQL on EC2, 3-node InnoDB Cluster across three availability zones, in both countries.
- Reasons: zero loss of confirmed payments, fast failover, and Nigerian data can later move to Nigeria running the same software.
- Cost: more operational work (patching, backups, restore tests, monitoring).
