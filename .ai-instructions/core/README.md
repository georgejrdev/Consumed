# AI INSTRUCTIONS

These are the rules AI agents must follow in this repository.

## DOCUMENTS
- [Commits and branches](./commits-and-branches.md) — commit format, branch naming, merge strategy, step-by-step workflow, and pull requests.
- [Written tests](./written-tests.md) — test selection, triple coverage, design conventions, mocking, coverage, execution, and definition of done.
- [Change control](./change-control.md) — explicit approval for test edits and contract changes, and how the decision is recorded.
- [Design](./design.md) — early return, SOLID with a negotiated exception, dependency inversion and injection, and complex types instead of primitives.
- [Figma and visual reference](./figma.md) — the reference as a contract, the closed extraction list, `docs/design/TOKENS.md`, work order, frame evidence, deviations, and omissions.
- [Documentation](./documentation.md) — `docs/design`, `docs/human_guide`, `docs/spec`, `DESIGN.md`, the root README model and rules, and mandatory translation parity.
- [Dependencies](./dependencies.md) — the nine classes, the native declaration matrix, `docs/dependencies.md`, the gate, approval, version policy, transitive dependencies, single source, and the checker.
- [Environment and secrets](./environment.md) — `.env`, `.env.example`, rotation, and CI secrets.
- [Licensing](./licensing.md) — AGPL-3.0-or-later, the `LICENSE` file, the README notice, and manifest metadata.
- [CI/CD](./ci-cd.md) — GitHub Actions workflows, required CI gate, local replay with `act`, tag-based releases, permissions, security, and definition of done.

## TEMPLATES
- [`LICENSE.md`](./LICENSE.md) — canonical GNU AGPL v3 text with the project copyright line. Copy it to `LICENSE` at the project root, byte for byte. It is a template, not an instruction document.

## PRECEDENCE
When instructions conflict, follow this order:
1. Explicit instructions from the user for the current task.
2. The documents in this directory.
3. Conventions already present in the repository.
4. General best practices.

If a repository convention conflicts with these instructions, follow these instructions and point out the conflict to the user.

## MODULES
A module adds rules for one stack — a language, a platform such as `android`, a runtime, or a combination. Only the modules recorded in `.ai-instructions.lock` apply, and they live under `modules/<name>/INSTRUCTIONS.md`.

## EXCEPTION — THIS PACK
This pack is the only repository exempt from the license and design rules it publishes: it has no `LICENSE` and no `docs/design`. The exemption ends if the pack is published or distributed as a product. Do not report this exemption as a violation.

## VERIFICATION
Run `aii check` to confirm the installed files match the recorded version.
