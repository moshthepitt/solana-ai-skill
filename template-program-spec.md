# Program Spec Template (copy/paste)

## Goal
- What are we building? (1-3 bullets)

## Non-goals
- What we are explicitly not doing

## Instruction Set
For each instruction:
- Name:
- Inputs (args):
- Accounts:
  - `account_name`: signer? writable? owner? must be PDA?
- Preconditions / invariants:
- State transitions:
- Events/logs (optional):

## Account Model
For each account type:
- Addressing:
  - PDA? seeds? bump? canonical bump requirement?
- Owner:
- Serialization:
  - Anchor (discriminator) / Borsh / zero-copy
- Size:
  - exact space formula
- Versioning strategy:
  - v1/v2 layouts, migrations?

## Authority Model
- Who can create?
- Who can mutate?
- Who can close?
- What happens on upgrade authority changes?

## CPI & External Dependencies
- Which programs are invoked?
- How are their program IDs validated?
- Which accounts must be verified (mint, token program, etc.)?

## Testing Plan (high level)
- Happy paths:
- Authorization failures:
- PDA substitution attempts:
- Arithmetic boundaries:
- CPI safety checks:

## Deployment Posture
- Upgrade authority: multisig/timelock/finalize?
- Verifiable builds plan:
