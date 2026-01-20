# solana-program-dev (Claude Code Skill)

An Agent Skills-compatible skill for Claude Code that guides intermediate-to-advanced Solana program development: design, implementation, testing, and security review for on-chain programs (native Rust / Anchor / Steel / Pinocchio / Star Frame) and clients (@solana/kit + Codama).

This repo is meant to be installed as a Claude Code skill (not a runnable program).

## How To Use (Claude Code)
Invoke it directly:

- `/solana-program-dev`

Or let Claude load it automatically when your prompt matches the skill description in `SKILL.md`.

## Install
Claude Code discovers skills from specific directories. This repository is already shaped like a skill directory (it contains `SKILL.md` plus supporting files).

Personal install (all projects):
- Place this repo at: `~/.claude/skills/solana-program-dev/`
- Ensure: `~/.claude/skills/solana-program-dev/SKILL.md` exists

Project install (this project only):
- Copy or vendor this repo into: `.claude/skills/solana-program-dev/`

Tip: to keep it synced, use a git submodule pointing at this repo under `.claude/skills/solana-program-dev/`.

## What's Included
- `SKILL.md` - skill entrypoint (frontmatter + instructions and navigation)
- Supporting reference docs (used by the skill when needed):
  - `security.md`, `concepts.md`, `frameworks.md`, `tooling.md`, etc.
- Templates:
  - `template-program-spec.md`
  - `template-security-review.md`
  - `template-test-plan.md`

## Optional: Cursor Workflow Rules
If you use Cursor, `cursor.cursorrules.template` provides a Spec -> GO! workflow gate and a spec template:
- Copy `cursor.cursorrules.template` into a target repo root as `.cursorrules`
- Specs live in `.cursor/scopes/YYYY-MM-DD-feature-name.md`
- Implement only after the user types `GO!`

## Source
The Spec-first workflow is inspired by:
- https://lukebechtel.com/blog/vibe-speccing

Claude Code skills reference:
- https://code.claude.com/docs/en/skills

## License
MIT. See `LICENSE`.
