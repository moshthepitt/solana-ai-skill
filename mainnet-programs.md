# Common Solana Mainnet Programs (what they do)

## Built-in/core programs (network primitives)
- System Program
  - Create accounts, allocate data, assign owners, transfer SOL.
- Stake + Vote programs
  - Validator staking and vote state management.
- Config program
  - On-chain config data gated by signer keys.
- Compute Budget program
  - Set compute unit limits/prices for transactions (priority fees).
- Address Lookup Table program
  - Store addresses on-chain so v0 txs can reference more accounts.
- Signature verify programs
  - Ed25519 verify
  - Secp256k1 recovery verify
  - Secp256r1 verify

## Loader programs (deployment/upgrade)
- Upgradeable loaders own and manage program executable/programdata accounts.
- Upgrade authority presence/absence matters for trust assumptions.

## SPL / ecosystem-critical programs (you'll integrate constantly)
- SPL Token (classic)
  - Fungible tokens + NFTs (classic model), token accounts per user per mint.
- Token-2022 (extensions)
  - Token extensions: transfer fees, required memos, etc.
- Associated Token Account program
  - Deterministic token account addresses (ATAs) per (wallet, mint, token program).
- Memo program
  - Attach memos/logging payloads to transactions (commonly used).
- Token metadata programs (ecosystem layer)
  - NFT metadata, collections, programmable NFTs (varies by standard/program).

Note: When you need exact program IDs, confirm via the Solana docs, the `solana-program` org, or Solana Explorer for the specific cluster.
