# Solana Program Development Concepts (Intermediate -> Advanced)

## What is Solana program development?
- A **program** is Solana's "smart contract": an executable, **stateless** account containing code. State lives in **data accounts** the program owns.
- Users interact via **transactions** that contain one or more **instructions**. An instruction invokes one program entrypoint with:
  - a list of accounts (pubkeys + metas like signer/writable)
  - serialized instruction data

## Key mental model (the Solana "shape")
- **Programs don't "own storage" implicitly**: everything you read/write is passed in as accounts.
- **Account lists are explicit** -> correctness + security largely come from validating that the accounts passed are exactly what you expect.
- **Parallelism**: transactions/instructions lock accounts; smaller, more precise account sets improve composability/throughput.

## Accounts
- An account has:
  - `lamports` (SOL balance)
  - `data` (bytes)
  - `owner` (program id controlling writes to `data`)
  - flags (executable, rent epoch)
- Common account "kinds" you'll handle:
  - program-owned state (your PDAs)
  - system accounts (wallets / SOL holders)
  - token accounts + mints
  - sysvars (clock, rent, instructions, etc.)

## Instructions & transactions
- Think of an instruction like an API endpoint.
- Your job is to define:
  - required accounts and their constraints
  - required signers (authorization)
  - data schema (instruction args)
  - invariants (the rules that must always hold)

## PDAs (Program Derived Addresses)
- Deterministic addresses derived from:
  - program id + seeds + bump
- No private key exists; the runtime allows **program signing** for PDAs during CPI via `invoke_signed`.
- PDAs are your main tool for:
  - stable, discoverable state
  - authority separation (vaults, escrows)
  - mapping structures (hashmap-like namespace using seeds)

## CPI (Cross-Program Invocation)
- A program can call another program from within an instruction.
- CPI is composability, but also increases your attack surface:
  - you must validate the *target program id*
  - you must validate the accounts passed to the callee are correct
  - do not assume upstream programs verified "your" invariants

## Token programs (SPL Token vs Token-2022)
- SPL Token is the classic token program.
- Token-2022 adds extension-based features (transfer fees, required memos, confidential transfers, etc.).
- For program design: treat "token program id" as a parameter and validate it when you support both.

## Loaders & upgradeability
- Most programs are deployed via upgradeable loaders; a program may be upgradeable until authority is removed.
- Upgrade authority is a security boundary: design assuming upgrades are possible unless explicitly finalized.

## Modern client posture (TS)
- Prefer `@solana/kit` for TS clients.
- Prefer generated clients (Codama) over handwritten serializers whenever possible.
