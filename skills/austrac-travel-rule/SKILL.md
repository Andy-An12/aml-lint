---
name: austrac-travel-rule
description: Activate when code creates, transforms, or forwards funds transfer messages or payment instructions between institutions — remittance disbursement, payment rails integration, correspondent flows, or digital currency transfers in an Australian context. Checks that required payer/payee information travels with the transfer (AML/CTF "travel rule").
---

# Travel Rule (Transfer Information) Checks

Under Australia's AML/CTF regime, certain payer (and under the reformed rules, payee) information must be collected and passed along the funds transfer chain. Dropping fields in code silently creates a compliance breach that no one sees until a regulator or counterparty asks.

**Engineering guidance only — field requirements differ by transfer type and have changed under the 2026 reforms. Confirm the current required field set against AUSTRAC guidance and the entity's AML/CTF Program.**

## Checks

1. **Field mapping completeness.** When mapping an internal transfer object to an outbound payment API (bank rail, cross-border partner, blockchain transaction), diff the required information set against what the mapping actually sends. Flag any required originator/beneficiary field that exists internally but is dropped, truncated, or defaulted in the outbound payload.
2. **Truncation and encoding.** Flag fixed-length fields, `substring`/`trim` calls, or charset conversions applied to names and addresses in payment messages — silent truncation of a payer name is an incomplete-information breach, not a cosmetic issue.
3. **Placeholder data.** Flag hardcoded or fallback values ("N/A", empty string, business's own address) substituted when customer data is missing. Missing required data should block the transfer, not be papered over.
4. **Intermediary passthrough.** If the code receives a transfer instruction and forwards it, incoming information must be passed through, not regenerated or partially rebuilt. Flag forwarding logic that constructs a new payload from a subset of stored fields.
5. **Batching.** When individual transfers are batched into a single settlement or bulk file, per-transfer originator information must remain reconstructable. Flag aggregation that discards the individual-transfer link.

When a check fires, report the specific field(s) at risk, the code location, a minimal fix, and note that the definitive required-field list is a compliance decision.
