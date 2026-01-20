# Test Plan Template (copy/paste)

## Test Harness
- Anchor TS tests / Rust program-test / Mollusk (which and why?)

## Per-instruction test matrix
For each instruction:
- Happy path
- Missing signer
- Wrong owner
- Wrong PDA seeds / bump / substitution
- Wrong token program / mint / ATA
- Boundary arithmetic (0, max, underflow/overflow)
- Replay / double-init / invalid state transition

## Cross-program behaviors
- CPI success paths
- CPI wrong program-id failure
- CPI "wrong accounts" failure

## Invariant tests
- Property: <invariant>
  - tests that prove it holds
