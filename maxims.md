# Maxims (print these in your brain)

## Solana program dev in one sentence
- "**Validate accounts + authority, then mutate program-owned state**."

## The hard-earned rules
- **Never trust the accounts array.** Validate every account's address/owner/type/relationship.
- **Your real API is the account model.** Instruction args are secondary.
- **PDA seeds are namespaces.** Keep them short, stable, and versioned.
- **Authority flows must be obvious.** If you can't explain "who can change what" in 2 sentences, it's too complex.
- **Account validation belongs at the boundary.** Don't scatter checks throughout business logic.
- **Prefer compile-time constraints** (Anchor constraints, typed wrappers) over runtime stringly checks.
- **CPI expands your threat model.** Validate callee program id and critical accounts.
- **Write the negative tests first** for authorization and PDA substitution.
- **Compute is a budget.** Avoid wasted work (deserialization, cloning, heap allocations).
- **Make upgradeability explicit**: multisig/timelock/finalize is a product decision, not an afterthought.
