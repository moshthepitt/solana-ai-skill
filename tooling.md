# Official & Modern Tooling (Solana, Jan 2026 posture)

## Program build/deploy (core)
- Solana CLI
  - Build: `cargo build-sbf`
  - Deploy: `solana program deploy ...`
  - Manage upgrade authority / finalize: `solana program set-upgrade-authority ...`
- Anchor CLI (when using Anchor)
  - `anchor build`, `anchor test`, `anchor deploy`

## Scaffolding (Anza-maintained)
- `pnpm create solana-program --anchor`
  - Scaffolds a modern program repo and can help migrate an existing Anchor program into the scaffold.

## Testing
- Anchor TS tests (common)
- `solana-program-test` (Rust integration tests)
- Mollusk (lightweight SVM test harness; deterministic account setup)
  - Great for instruction-level testing without full validator simulation
- Local validator / fixtures
  - `solana-test-validator` and curated fixtures

## Modern client development (TypeScript)
- Prefer `@solana/kit` for new projects
- Treat `@solana/web3.js` as legacy unless you have a strong reason

## Client generation (IDL-first)
- Codama generates TypeScript + Rust clients from an IDL:
  - `npx codama init`
  - `npx codama run --all`
- Can convert Anchor IDLs to Codama IDLs, and can render Kit-compatible TS clients.

## Program & tooling sources of truth
- The `solana-program` GitHub org (Anza) contains:
  - core BPF programs (e.g., Address Lookup Table)
  - SPL programs (token, memo, associated token account, token-2022, etc.)
  - scaffolding/tooling repos (create-solana-program)
- Useful when you need official program behavior or client libraries.
