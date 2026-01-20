# Solana Ecosystem Snapshot (Jan 2026)

This is a "what you're likely to run into" snapshot.
Always sanity-check "top" rankings using DefiLlama (TVL/volume changes constantly).

## DEX Aggregation
- Jupiter
  - The dominant swap aggregator UX + routing layer; often the default "swap" surface.

## AMMs / DEXs
Common leaders you'll see integrated frequently:
- Raydium (AMM + liquidity)
- Orca (AMM)
- Meteora (liquidity and routing-adjacent primitives)

## Perps / Derivatives
Commonly integrated:
- Drift (perps + margin)
- Jupiter Perps (perps UX integrated with Jupiter surface)

## Lending / Leverage
Commonly integrated:
- Kamino (lending/vault strategies)
- Marginfi (lending/margin)

## Liquid Staking / Staking UX
Commonly integrated:
- Marinade (liquid staking)
- JitoSOL ecosystem (liquid staking with MEV-related positioning)
- Sanctum (LST routing/aggregation layer vibe)

## NFTs / Digital assets
Common surfaces:
- Magic Eden (marketplace)
- Tensor (pro marketplace)
- Metaplex (standards + token metadata tooling ecosystem)

## DePIN / Telecom
- Helium (Solana-based network + token model)

## Infra / RPC / Indexing (practical reality)
Common vendors teams pick from:
- Helius, QuickNode, Alchemy (RPC/indexing platforms)
- (Pick based on latency, reliability, indexing, webhooks, costs)

## "Protocol" vs "Program" mental note
- Many "protocols" are a bundle of on-chain programs + off-chain services + clients.
- When integrating, you need:
  - the program ids + IDLs/interfaces
  - the account schemas + invariants
  - the off-chain endpoints (if any) and trust model

## DefiLlama entry points (update rankings)
- https://defillama.com/chain/Solana
- https://defillama.com/dexs/solana
- https://defillama.com/dex-aggregators/solana
- https://defillama.com/derivatives/solana
- https://defillama.com/lending/solana
- https://defillama.com/protocols/Liquid%20Staking/Solana
