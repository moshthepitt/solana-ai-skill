# Clean, Simple, Idiomatic, DRY Rust (Solana-flavored)

## Design rules
- Prefer small, single-purpose functions:
  - `validate_*()`
  - `derive_*_pda()`
  - `apply_*()`
- Keep "parsing/validation" separate from "state transitions".
- Use types to encode invariants:
  - newtypes for `Bps`, `UnixTimestamp`, `Lamports`, `TokenAmount`
  - enums for state machines (Initialized/Locked/Closed)
- Minimize "global" helpers; keep helpers close to the module using them.

## Error handling
- Use explicit, stable error enums/codes.
- Fail fast with clear errors (especially for authorization and account checks).
- Avoid `unwrap()` / `expect()` on-chain.

## DRY without being clever
- Don't abstract away readability:
  - avoid mega-macros that hide validation steps
  - avoid deeply generic helpers unless they *reduce* cognitive load
- Repeat small checks if it clarifies intent (DRY is not a religion).

## Performance-minded Rust (on-chain)
- Avoid unnecessary allocations:
  - prefer slices and fixed-size arrays where possible
  - avoid building intermediate `Vec`s in hot paths
- Avoid cloning Pubkeys/AccountInfos unless needed.
- Deserialize once; pass references through.

## Module structure suggestions
- `instruction.rs` (instruction data types / discriminators)
- `state.rs` (account data layouts)
- `validation.rs` (account and argument validation)
- `processor.rs` (handlers / state transitions)
- `error.rs` (errors)
- `cpi.rs` (CPI helpers with strict program-id checks)

## Tooling
- Always run:
  - `cargo fmt`
  - `cargo clippy` (treat warnings seriously)
- Keep `deny(warnings)` for CI once stable.
