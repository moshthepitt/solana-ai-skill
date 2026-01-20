# Security Review Template (copy/paste)

## Summary
- What was reviewed?
- What is the threat model?

## Critical Invariants
- List the invariants that must always hold.

## Findings
For each finding:
- Severity: Critical / High / Medium / Low
- Title:
- Impact:
- Exploit sketch:
- Fix:
- Regression test:

## Account Validation Coverage
- Address checks:
- PDA derivation checks:
- Owner checks:
- Signer checks:
- Writable checks:
- Layout/discriminator/version checks:

## CPI Safety
- Callee program-id checks:
- Token program / mint checks:
- Downstream authority checks:

## Arithmetic / Precision
- Checked math:
- Rounding direction:
- Units documented:

## Upgradeability / Trust
- Upgrade authority risks:
- Finalize plan / governance:
- Verified build support:
