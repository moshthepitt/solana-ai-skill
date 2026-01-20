# solana-program-dev

Opinionated docs and templates for designing, implementing, testing, and security-reviewing modern Solana programs (native Rust / Anchor / Steel / Pinocchio / Star Frame) and clients (@solana/kit + Codama).

This repo is primarily reference material (not a runnable program).

## What's Included
- `SKILL.md` - entrypoint: workflow, output shape, and links.
- `cursor.cursorrules.template` - Cursor rules template with a Spec -> GO! gate for non-trivial work.
- Core references: `security.md`, `concepts.md`, `frameworks.md`, `tooling.md`.
- Templates: `template-program-spec.md`, `template-security-review.md`, `template-test-plan.md`.

## Quickstart (Cursor)
1. Copy `cursor.cursorrules.template` into your target repo root as `.cursorrules`.
2. For non-trivial changes, follow the Spec -> Code workflow:
   - Start by asking: "Should I create a Spec for this task first?"
   - Store committed specs in: `.cursor/scopes/YYYY-MM-DD-feature-name.md`
   - Only implement after the user types `GO!`

## Source
The Spec-first workflow is inspired by:
- https://lukebechtel.com/blog/vibe-speccing

## License
MIT. See `LICENSE`.
