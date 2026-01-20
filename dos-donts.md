# Dos & Don'ts

## Do
- Do write the instruction+accounts spec before code.
- Do validate owners and PDA derivations on every entry.
- Do design seed namespaces intentionally and document them.
- Do keep handlers small and make invariants explicit.
- Do add negative tests as first-class citizens.
- Do keep IDL changes versioned and intentional.

## Don't
- Don't accept unchecked accounts unless you immediately validate them.
- Don't "trust" CPI callers or assume upstream validation happened.
- Don't hide auth in clever helper functions.
- Don't sprinkle business logic + validation together.
- Don't ship without a plan for upgrade authority + verification.
- Don't hand-roll serializers when Codama/IDL generation can do it reliably.
