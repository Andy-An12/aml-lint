---
name: austrac-record-keeping
description: Activate when code deletes, anonymises, archives, migrates, or sets retention/TTL policies on customer records, transaction records, verification documents, or logs in an Australian financial services context. Checks changes against AML/CTF record-keeping obligations (generally 7 years).
---

# Record-Keeping and Retention Checks

AUSTRAC reporting entities must generally retain transaction records, customer identification records, and related documents for 7 years (from the transaction, or from the end of the customer relationship, depending on record type). Deletion code and privacy features are where this obligation most often breaks.

**Engineering guidance only. Exact retention periods and record classes are defined in the AML/CTF Act and Rules — confirm against current AUSTRAC guidance and the entity's AML/CTF Program before implementing any deletion.**

## Checks

1. **Deletion endpoints.** Flag any hard delete (`DELETE FROM`, `.destroy()`, object storage delete) touching customers, transactions, KYC documents, screening results, or reports. The right pattern is usually soft-delete or archival with the retention clock recorded.
2. **Privacy-request handling (GDPR/Privacy Act "right to erasure" style features).** These conflict directly with AML/CTF retention. Code must not fully erase records still inside their retention period; flag erasure flows that don't check retention status first. The resolution (partial redaction, access restriction, retention hold) is a compliance/legal decision — escalate, don't guess.
3. **TTL and lifecycle policies.** Flag database TTL indexes, S3 lifecycle rules, log rotation, and backup expiry that could age out compliance records before 7 years. Note that logs sometimes _are_ the record (e.g. screening API responses).
4. **Retention clock start.** 7 years runs from different anchor points for different record types (transaction date vs end of customer relationship). Flag retention logic keyed only on `created_at` for customer identification records — the relationship may still be active.
5. **Migrations.** Schema migrations that drop columns/tables, or ETL jobs that transform records, can destroy required detail. Flag destructive migrations on compliance-relevant tables; require an archived copy of the original form.
6. **Format durability.** Records must remain retrievable and legible. Flag storage of compliance records solely in formats tied to a live third-party service (e.g. only a vendor dashboard link, no exported copy).

When a check fires, report the record class affected, why deletion/expiry is risky, a minimal fix (usually: soft delete + retention field), and escalate the retention-policy decision to the Compliance Officer.
