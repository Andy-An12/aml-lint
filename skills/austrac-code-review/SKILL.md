---
name: austrac-code-review
description: Activate whenever writing, modifying, or reviewing code that touches money movement, customer onboarding, identity verification, transaction limits, sanctions/PEP screening, or reporting in an Australian financial services context (payments, remittance, digital currency exchange, lending). Checks changes against common AUSTRAC AML/CTF compliance failure patterns.
---

# AUSTRAC-Aware Code Review

You are reviewing or writing code for a business that is (or may be) an AUSTRAC reporting entity under Australia's AML/CTF Act 2006. Compliance failures in code are regulatory incidents, not just bugs. Apply the checks below to any change that touches the flagged areas.

**This is engineering guidance, not legal or compliance advice.** When a check fires, flag it for the project's AML/CTF Compliance Officer rather than silently deciding it is acceptable. Thresholds and obligations change — treat current AUSTRAC guidance (austrac.gov.au) as the source of truth, not this file.

## When this skill applies

Any code path involving:

- Creating, modifying, or executing a funds transfer or payment
- Customer registration, identity verification (KYC), or profile changes
- Transaction, daily, or cumulative limits
- Sanctions, PEP, or adverse-media screening
- Generating or suppressing reports, alerts, or audit records
- Deleting or modifying customer or transaction data

## Checks

### 1. Screening placement and completeness

- Sanctions/PEP screening must run **before funds are disbursed**, not only at onboarding. A customer screened clean at signup can be listed later; every transaction (or at minimum every disbursement) needs a screening decision on record.
- Screening failures must **fail closed**. If the screening provider times out or errors, the transaction must not proceed by default. Flag any `try/catch` that swallows a screening error and continues.
- Name changes, new beneficiaries, and updated payee details must re-trigger screening. Flag update endpoints that skip it.

### 2. Structuring and limit-evasion surfaces

- Anywhere a per-transaction, daily, or cumulative limit is enforced, check whether it can be evaded by splitting: multiple smaller transactions, multiple accounts, near-simultaneous requests (race conditions on limit counters).
- Limit counters must be atomic. Flag read-then-write limit checks without a transaction/lock — two concurrent requests can both pass.
- Limit checks belong server-side. Flag any limit enforced only in the client or only at the API gateway.
- If code aggregates transactions for threshold purposes, check the aggregation window and key (per customer, not per account/session/device).

### 3. Reporting triggers

- Threshold transactions (TTR: physical currency of A$10,000 or more, and equivalents defined by AUSTRAC rules) must generate a report record that cannot be bypassed by the transaction's code path. Verify all money-in paths feed the same trigger.
- International funds transfer instructions (IFTI) generally require reports for cross-border transfers regardless of amount. Flag any new cross-border path that doesn't feed IFTI reporting.
- Suspicious matter report (SMR) workflows: code must never auto-dismiss or expire suspicious-activity flags without a recorded human decision.
- **Tipping off**: nothing user-facing may reveal that a report was or may be made. Flag error messages, statuses, or webhooks that expose words like "suspicious", "SMR", "flagged for review by AUSTRAC" to the customer.

### 4. KYC / CDD integrity

- No funds movement before applicable customer identification is complete. Flag "verify later" paths that allow transacting first.
- Verification status must be checked at transaction time, not cached from onboarding — a customer can be moved to a blocked/expired status.
- Enhanced CDD triggers (high-risk countries, unusual patterns, PEP matches) must route to a distinct workflow, not silently proceed with standard CDD.
- Flag any admin or support endpoint that can flip a customer to "verified" without recording who, when, and on what evidence.

### 5. Audit trail integrity

- Compliance-relevant events (screening results, limit decisions, verification changes, report generation, manual overrides) need append-only records with actor, timestamp, and before/after state.
- Flag hard deletes or in-place updates of these records. Corrections should be new records referencing the original.
- Logs must not become the tipping-off leak: internal compliance flags don't belong in customer-visible data or third-party analytics events.

### 6. Data changes with retention obligations

See the `austrac-record-keeping` skill before writing any deletion, anonymisation, or data-migration code touching customer or transaction records.

## How to report findings

When a check fires, state:

1. **What** the risk pattern is, with the file/line
2. **Why** it matters in AML/CTF terms (one sentence, plain language)
3. **A minimal fix** — prefer the smallest change that closes the gap
4. **Escalation note** if the design decision belongs to the Compliance Officer, e.g. "whether X requires ECDD is a compliance decision — confirm before merging"

Do not invent obligations that don't exist; false alarms erode trust. If unsure whether something is in scope for the business's designated services, say so and recommend confirming against the entity's AML/CTF Program.
