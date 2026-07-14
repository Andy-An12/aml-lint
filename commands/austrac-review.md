---
description: Review the current git diff for AUSTRAC AML/CTF compliance risk patterns
---

Review the current uncommitted changes (`git diff` and `git diff --staged`; if both are empty, review the most recent commit) against the AML/CTF risk patterns defined in the `austrac-code-review`, `austrac-travel-rule`, and `austrac-record-keeping` skills.

Steps:

1. Read the diff and identify which changed files touch: money movement, KYC/verification, limits, screening, reporting, payment message construction, or data deletion/retention.
2. If nothing in the diff touches those areas, say so in one line and stop. Do not invent findings.
3. For files that do, apply the relevant skill checks and report findings in severity order:
   - **BLOCKER** — a compliance control is bypassed, removed, or fails open (e.g. screening error swallowed, hard delete of transaction records, tipping-off leak)
   - **WARNING** — a gap that likely needs a fix or a Compliance Officer decision (e.g. limit race condition, truncated payer field, retention clock keyed on wrong date)
   - **NOTE** — worth confirming against the entity's AML/CTF Program
4. For each finding give: file/line, the risk in one plain-language sentence, and the minimal fix.
5. End with a one-line reminder that this is engineering guidance, not compliance sign-off.
