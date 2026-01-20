# Frameworks (high-level chooser, no deep dives)

## Anchor
What it is:
- The dominant Solana framework with IDL, account validation macros, and a CLI.

Pros
- Fast iteration, strong DX, constraints reduce common security mistakes
- Great ecosystem + docs + examples
- Built-in IDL and client generation path

Cons
- Extra abstraction and overhead (compute + binary size vs minimal native)
- Macro-heavy; can hide what's really happening if misused

Good for
- Most applications, teams, and production programs with typical complexity

---

## Native Rust (no framework)
Pros
- Maximum control, minimal abstraction
- Easier to reason about exactly what happens

Cons
- More boilerplate, more room for validation mistakes
- You must build your own IDL and client story (Codama macros can help)

Good for
- Low-level primitives, custom runtimes, deep optimization work

---

## Pinocchio (Anza)
What it is:
- A zero-/low-dependency approach optimized for compute + binary size.

Pros
- Very small dependency surface area
- Efficient, "close to the metal" ergonomics for performance work

Cons
- Smaller ecosystem than Anchor
- You'll lean on additional tooling for IDL/client generation

Good for
- Performance-critical programs, minimal binaries, controlled environments

---

## Star Frame (Star Atlas / ATMTA)
What it is:
- Trait-based, modular framework focused on safety, ergonomics, and performance.

Pros
- Strong architectural patterns for complex programs
- Compile-time validation style can reduce certain classes of runtime bugs

Cons
- Newer/less common; team onboarding may take time
- Fewer "drop-in" examples than Anchor

Good for
- Large, complex programs where architecture discipline is a feature

---

## Steel
What it is:
- Lightweight modular framework aiming for native-like performance with better DX.

Pros
- Less boilerplate than pure native
- Less opinionated than Anchor

Cons
- Newer; fewer battle-tested conventions vs Anchor
- You may still assemble parts of your toolchain manually

Good for
- Teams wanting more control than Anchor without going fully bare-metal
