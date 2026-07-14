# aml-lint

**A compliance linter for AI coding agents.**

aml-lint applies anti-money laundering and counter-terrorism financing (AML/CTF) risk awareness to code as it is written, in **Claude Code** and **Cursor**. It targets software built by and for Australian [AUSTRAC](https://www.austrac.gov.au/) reporting entities — remittance service providers, digital currency exchanges, payment providers, lenders — where a routine engineering change can quietly weaken a regulatory control.

In the same way a security linter surfaces injection risks before they reach production, aml-lint surfaces compliance risks: sanctions screening that fails open, transaction-limit logic vulnerable to structuring, customer-facing output that constitutes tipping off, payment messages that drop required transfer information, and deletion code that breaches record-keeping obligations.

> **Important:** aml-lint provides engineering guidance only. It is not legal advice, not compliance advice, and not a substitute for a documented AML/CTF Program, a designated Compliance Officer, or independent review. It is not affiliated with, endorsed by, or connected to AUSTRAC. See [Disclaimer](#disclaimer).

---

## The compliance–engineering gap

At major banks and mature fintechs, compliance is embedded in the software development lifecycle: significant changes are assessed against the entity's AML/CTF Program before implementation, and compliance, risk, and legal functions participate in design review as a matter of process.

Most reporting entities do not operate at that scale. At a small remittance dealer or an early-stage payments company, the engineer modifying transaction-limit logic and the person accountable for the AML/CTF Program may be two people without a formal review gate between them — or one person performing both roles. In that environment, ordinary engineering decisions carry regulatory consequences that nothing in the toolchain will flag:

- Wrapping a sanctions-screening call in error handling that proceeds on timeout converts a mandatory control into a best-effort one.
- Caching a limit counter to fix a slow query introduces a race condition that materially simplifies structuring.
- A helpful error message informing a customer that their transfer was "flagged as suspicious" may constitute a tipping-off offence.
- Truncating an originator name to satisfy a partner API's field length silently breaches transfer-information obligations.
- A privacy-driven account-deletion feature that hard-deletes transaction records disregards the seven-year retention requirement.

None of these fail a unit test. None of them look wrong to a reviewer without AML/CTF context. Each of them is the kind of finding that appears in regulatory enforcement action.

AI coding agents widen this gap. An agent asked to "skip screening on timeout so transfers don't get stuck" will implement it competently, because it is a reasonable engineering request — unless the agent has been given the context to recognise why it is not.

## What aml-lint does

aml-lint supplies that context and applies it automatically. Three checks activate whenever code touches the relevant domains:

| Check                      | Activates on                                                      | Surfaces                                                                                                                                                                               |
| -------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **austrac-code-review**    | Funds movement, KYC/CDD, transaction limits, screening, reporting | Fail-open screening, structuring surfaces (limit races, aggregation gaps), tipping-off exposure in customer-facing output, verification bypasses, mutable audit trails                 |
| **austrac-travel-rule**    | Payment message construction and forwarding                       | Dropped or truncated originator/beneficiary fields, placeholder substitution for missing customer data, batching that destroys per-transfer traceability                               |
| **austrac-record-keeping** | Deletion, anonymisation, TTL, archival, and migration code        | Hard deletes within the retention period, erasure flows that ignore AML/CTF retention, lifecycle policies that expire compliance records, retention clocks anchored to the wrong event |

In Claude Code these ship as **skills**; in Cursor as **rules** (`.cursor/rules/*.mdc`, Agent Requested — Cursor's model decides relevance from the same description text). Both read as the same checks, delivered in the format each tool expects.

An on-demand command reviews changes before they are committed:

```
/austrac-review    # assess the current git diff against AML/CTF risk patterns
```

Available as a Claude Code command and, identically, as a Cursor command (`.cursor/commands/austrac-review.md`, requires Cursor 1.6+) — type `/austrac-review` in either tool's chat.

Findings identify the location, state the risk in plain language, propose a minimal remediation, and — where the underlying question is a matter of compliance judgement rather than engineering — direct escalation to the entity's Compliance Officer rather than resolving it unilaterally.

## Where it fits

aml-lint is a shift-left control in the same sense as shift-left security: it reduces the volume and severity of issues reaching downstream review. Its role depends on what exists downstream:

- **Entities with embedded compliance review.** aml-lint catches mechanical regressions between formal reviews — the refactor that weakens a control months after the original design was assessed — and improves the quality of what compliance functions receive.
- **Entities without a formal review gate.** aml-lint provides a first line of defence where currently there is none, and prompts engagement with the Compliance Officer at the points that require it.
- **Entities newly within scope of the reformed AML/CTF regime,** and their software vendors: aml-lint expresses regulatory expectations as recognisable code patterns, which is a substantially faster way for an engineering team to build intuition than reading legislation.

A clean result is not a compliance sign-off. It means no known risk pattern was detected — nothing more. The obligations themselves are defined by the AML/CTF Act 2006 and Rules; the authoritative sources for their application are [AUSTRAC guidance](https://www.austrac.gov.au/business/core-guidance) and the entity's own AML/CTF Program.

## Installation

**Claude Code:**

```
/plugin marketplace add Andy-An12/aml-lint
/plugin install aml-lint@aml-lint
```

The skills activate automatically; no configuration is required. To evaluate from a local checkout: `claude --plugin-dir /path/to/aml-lint`.

**Cursor:**

Copy `.cursor/rules/` and `.cursor/commands/` from this repository into your project's `.cursor/` directory (or clone this repository and symlink the two folders in). Cursor has no plugin marketplace or remote-install mechanism — rules and commands are project files, not a package.

```
cp -r aml-lint/.cursor/rules aml-lint/.cursor/commands your-project/.cursor/
```

The rules activate automatically once present; no further configuration is required.

## Design principles

**Pattern-level, not citation-level.** Checks describe code smells and their consequences ("screening failures must fail closed") rather than citing statutory provisions. Code patterns generalise across businesses and survive legislative amendment; section numbers do neither.

**Escalate, never adjudicate.** Where a check reaches a genuine compliance judgement — whether a scenario requires enhanced CDD, how an erasure request should be resolved against retention obligations — its instruction is to stop and refer the question to the Compliance Officer. A tool that appears to make compliance decisions is more dangerous than no tool.

**False positives are defects.** A linter that cries wolf gets disabled. Checks are scoped to fire only on genuinely risky patterns, and the review command reports "nothing in scope" rather than manufacturing findings.

## Disclaimer

aml-lint is provided as general-purpose engineering tooling on a best-effort basis.

1. **No legal or compliance advice.** Nothing in this software, its documentation, or its output constitutes legal advice, compliance advice, or an interpretation of any law as it applies to your circumstances. Obtain advice from qualified professionals.
2. **No substitute for compliance functions.** Use of aml-lint does not discharge, reduce, or affect any obligation of a reporting entity, including obligations relating to its AML/CTF Program, Compliance Officer, employee due diligence and training, or independent review.
3. **No guarantee of detection.** Checks are heuristic and will produce both false negatives and false positives. Absence of findings is not evidence of compliance.
4. **Currency.** Regulatory obligations change, including under the ongoing AML/CTF reforms. Where this software and current AUSTRAC guidance differ, AUSTRAC guidance prevails.
5. **No affiliation.** This is an independent open-source project. It is not affiliated with, endorsed by, or connected to AUSTRAC or any government body.
6. **No warranty; limitation of liability.** The software is provided "as is", without warranty of any kind. To the maximum extent permitted by law, the authors and contributors accept no liability for any loss or damage arising from its use. See [LICENSE](./LICENSE).

## Contributing

Risk patterns are contributed as checks within the relevant `skills/*/SKILL.md`, with the matching `.cursor/rules/*.mdc` updated in the same change — the two are kept in lockstep so Claude Code and Cursor users see identical checks. Contributions should be:

- **Pattern-level** — describe the code smell and its consequence in plain language
- **Actionable** — every check should imply a minimal remediation
- **Honest about their limits** — where a decision belongs to a Compliance Officer, the check escalates rather than guesses

If a check fires on legitimate code, that is a defect: open an issue with the scenario. The current check set targets the Australian regime; the structure is designed to accommodate additional jurisdictions as separately named skill/rule sets, and additional agents (Windsurf, Cline, Copilot) as further per-tool directories alongside `skills/` and `.cursor/`.

## License

[MIT](./LICENSE)
