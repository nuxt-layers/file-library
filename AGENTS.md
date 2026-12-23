# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundary

Build File Library, `@nuxt-layers/file-library`, to [CONTRACT.md](CONTRACT.md) and the approved design (entry *File Library conceptual design*). It is a stateless library of attachment value schemas and pure validation. It is not a file store, catalogue or authority.

### Implementation responsibilities

- Every export, type, limit, stage, code and vector in the contract, from the single package root.
- Source in `shared/` (browser-safe, framework-independent, ADR-0009 and ADR-0019); no `src/` tree. Generated `runtime/` output is built from it, committed with it and never edited by hand.
- A package manifest as the contract's *Install* section states: Error Normalisation as a type-only peer dependency, no runtime dependencies or install scripts.
- A test specification under `docs/`, derived from the design and contract, before production code; contract tests first.

### Never add

I/O, hashing or byte inspection, clocks, identifiers, caches, global mutable state, logging, events, settings, permissions, providers, provider ports, Nuxt integration, routes, screens or message wording. No storage register: [infrastructure-requirements.json](infrastructure-requirements.json) stays empty.

### Contract obligations

- The contract is the public interface. Change it and the design together, and keep changes compatible as *Compatibility and versioning* requires.
- Use the published Error Normalisation `Catalogue` type; never copy it or import a private path.
- Never invoke accessors or user functions on input, never throw across a public function and never return a more permissive result on a fault.

### Conventions

- British English in prose; lower camel case fields; codes prefixed `file-library.`.
- Do not use `String.prototype.trim` or `\s` for the contract's White_Space rules.
- Dependencies: permissive licences only (MIT, Apache-2.0, BSD-3-Clause).
- Keep [toolchain.json](toolchain.json) as recorded; run toolchain sync only when authorised and when a package manifest first exists.

### Verification

Prepare tests for every item under *Acceptance* in the contract. Tests and builds run in CI or by the owner; report what was not executed. Never present library tests or doubles as integrated acceptance.
