# Solana Program Security (Checklist-Driven)

## 0) Threat model basics
- Attackers can:
  - pass arbitrary accounts
  - reorder instruction arguments
  - attempt PDA substitution
  - attempt to route CPIs to malicious programs
  - exploit rounding/overflow
- You defend by:
  - validating accounts, then authorization, then inputs, then transitions

## 1) Account validation (must-have)
For each critical account:
- Address validation
  - Is this the exact expected pubkey?
  - If a PDA: do seeds+bump derive to this address?
- Owner validation
  - Program-owned state must be owned by *your* program id.
  - Token accounts must be owned by the token program you support.
- Type/layout validation
  - Ensure data length is correct before deserializing.
  - Ensure discriminator/version matches expected struct (Anchor helps).
- Mutability/signature validation
  - `is_signer` for any authority-gated operation
  - `is_writable` for any account you mutate

## 2) Authorization (must-have)
- Explicitly name the authority for each mutation.
- Prefer "capability accounts" (PDAs storing authority pubkeys) over implicit rules.
- Anchor: use constraints like `has_one`, `seeds/bump`, `owner`, `address` whenever possible.

## 3) PDA pitfalls
- Seed namespace collisions: version your seeds (`b"vault_v1"`).
- Store bump in state if it prevents footguns (or enforce canonical bump).
- Never accept user-provided "bump" without validating derived address.

## 4) CPI pitfalls
- Validate the callee program id (don't allow arbitrary CPI).
- Validate all "downstream critical accounts":
  - token program id
  - mint address
  - destination token account address (ATA derivation if relevant)
- Never assume an upstream CPI caller verified the user/authority.

## 5) Arithmetic & precision
- Use checked math (overflow-safe).
- Be explicit about rounding direction.
- Document units (lamports vs SOL, token decimals, bps).

## 6) State machines
- Use explicit states (enum/flags) and enforce valid transitions.
- Prevent double-init / double-close / replay-like transitions.

## 7) Upgradeability posture
- Treat "upgrade authority exists" as a risk:
  - If production: multisig, timelock, or finalize.
- Plan verifiable builds to allow users to verify on-chain code matches source.

## 8) Testing security properties
Add negative tests for:
- missing signer
- wrong owner
- wrong PDA seeds (substitution)
- wrong CPI program id
- wrong token program id / wrong mint
- boundary arithmetic (0, max, underflow/overflow)
