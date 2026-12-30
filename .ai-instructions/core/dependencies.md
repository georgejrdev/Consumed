# INSTRUCTIONS FOR DEPENDENCIES

## SCOPE
- These rules apply to every project that receives this pack and to every change that introduces, updates, or removes a dependency.
- A dependency belongs to exactly one of nine closed classes:
  1. A direct library or package.
  2. A language, runtime, or build tool.
  3. A system command or OS utility used by a script, the Makefile, or the CLI.
  4. A service or piece of infrastructure.
  5. A container image, base image, or runner image.
  6. A CI action.
  7. An external service reached over the network.
  8. A licensed asset.
  9. An agent tool.
- Environment keys and secrets are not dependencies. They are contract and belong to [environment.md](./environment.md).
- This document is the single owner of the rule. `ci-cd.md`, `documentation.md`, `licensing.md`, `environment.md`, `design.md`, and `figma.md` point here and do not repeat it.

## DECLARATION
- Every dependency is traceable in both directions: every use points to an inventory entry and to a native declaration, and every inventory entry points to a real use. An orphan on either side is a defect.
- The declaration exists before the first use and in the same change as the use. A dependency declared after it is used is the silent dependency this rule exists to remove.
- Removing the use removes the inventory entry. An inventory entry without a use is as wrong as a use without an entry.
- The inventory is `docs/dependencies.md`. It is English, it is outside the `en`/`pt-BR` parity, and it is mandatory as soon as the project has any dependency.
- The inventory never replaces the native declaration. It names it and points to it.

## NATIVE DECLARATION MATRIX
Each class has exactly one canonical native declaration. The inventory points to it with `path:key`, and the checker resolves that path and key.

| Class | Native declaration |
| --- | --- |
| 1. Library or package | The stack manifest (`package.json`, `pom.xml`, `pyproject.toml`, `Cargo.toml`) with an exact version, plus the lockfile. |
| 2. Language, runtime and build tool | A single stack file (`.nvmrc`, `.python-version`, `.tool-versions`, `global.json`); in this pack, `tools.txt`. |
| 3. System command | The project's `tools.txt` or the verified prerequisites list, with a declared and checked minimum. |
| 4. Service or infrastructure | The `compose` file, `Dockerfile`, or project configuration, plus the inventory row. |
| 5. Container and runner image | The `Dockerfile` or workflow pinned by digest, with the tag in a comment, plus the inventory row. |
| 6. CI action | The workflow pinned to a full SHA, with the version in a comment, plus the inventory row. |
| 7. External service | A versioned endpoint or contract in the configuration, plus the inventory row. |
| 8. Licensed asset | The inventory with SPDX and origin, plus the license file in the project. |
| 9. Agent tool | The inventory, `Scope: dev`, optional. |

## INVENTORY
`docs/dependencies.md` has eight columns, one row per direct dependency, ordered by class and then by name:

| Column | Content |
| --- | --- |
| `Name` | The name used in the project. |
| `Class` | One of the nine classes. |
| `Scope` | `runtime`, `build`, `test`, `ci`, `dev`, comma-separated when needed. |
| `Declared in` | `path:key` of the native declaration. |
| `Purpose` | One line: why the dependency exists. |
| `License` | SPDX, or `n/a (OS-provided)` / `n/a (not redistributed)`. |
| `Network` | `none`, `install`, or `runtime` (worst case). |
| `Approved` | `<date> <name>`, or `pre-existing` in the initial audit. |

- The canonical version lives in the native declaration; the inventory has no version column and never repeats a version.
- `Declared in` resolves to an existing file and key.
- `Scope` is a list because one dependency can serve several roles; `Network` is a single value and states the worst case (`runtime` over `install` over `none`).
- `License` is mandatory on every row. Use a real SPDX identifier for a library or asset, and a named `n/a` only for an OS-provided command or a non-redistributed image or runner.
- The lifecycle has no `deprecated` state. Add: entry, native declaration, and approval in the same commit. Update within the declared range: the same commit, no approval. Remove: delete the entry and the native declaration in the same commit, with `build(deps): remove X`.
- `docs/human_guide/<lang>/installation.md` summarizes and links the inventory; it never duplicates the table.

## GATE
- An undeclared dependency is not used. The agent stops before using it and declares it in the same change.
- "It is already installed on the machine", "it works without declaring", and "I will document it later" are not permission. The change is incomplete until the declaration exists.
- A command that is not declared is a defect even when it happens to be present in `PATH`.

## APPROVAL
- Every new dependency, of any class, requires explicit user approval before installation, recorded as `Approved-by: <name>, <date>` in the commit body and with the date in the inventory row.
- An update within the declared range does not require approval, but it is a `build:` commit and enters the same change.
- Changing the range (a major) or removing something that is contract requires approval. A contract change follows [change-control.md](./change-control.md).

## VERSION POLICY
- Library or package: an exact version and a lockfile. A range is allowed only for a published library, and it must be justified.
- Language, runtime, and build toolchain: a single file with an exact version.
- System command: a declared and checked minimum version, or a pinned installation with a checksum.
- Container image: a digest, with the tag in a comment.
- CI action: a full commit SHA, with the version in a comment.
- External service: a versioned endpoint or contract.
- Asset: origin, version or commit, and license.
- `latest`, `*`, `^`, and an unversioned `apt-get install` are forbidden as dependency resolution, unless a deviation is approved and recorded.

## TRANSITIVE DEPENDENCIES
- The lockfile is the declaration of the transitive dependencies.
- The inventory lists direct dependencies only. Enumerating transitives inside the inventory duplicates the lockfile and rots.
- Every change to the lockfile is reviewed. A new transitive with an incompatible license blocks the change.

## SINGLE SOURCE OF VERSION
- A version is declared once and read by both the local machine and CI. It is never repeated in YAML, the README, or a script.
- A divergence between the installed version and the declared version is a failure, not a warning.
- For a consumer, the single source is the stack's native file (`.nvmrc`, `.python-version`, `.tool-versions`, `global.json`). In this pack, which has no language manifest, it is `tools.txt`, in the format `name <minimum-version> [url sha256]`, read by `scripts/install-tools.sh` and by `make deps-check`.

## CHECKER
`make deps-check` runs offline and without Docker. It asserts:
1. `docs/dependencies.md` exists when there is a dependency and has the eight columns.
2. Every executable cited in `bin/`, `scripts/`, and the `Makefile` is declared in the inventory.
3. Every tool in `tools.txt` is installed and satisfies its minimum version.
4. No workflow, `Dockerfile`, or script uses a third-party action at `@vN` or a floating container tag without an `allow-floating` inventory row. First-party `actions/*` and `github/*` actions may use `@vN`.
5. Every `Declared in` resolves to an existing file and key.

- A failure names the file and the line.
- The checker runs in CI in the `Lint` job, after the tools are installed.
- Optional tools such as Docker and `act` are declared in the inventory and checked only when present.
- The checker is not distributed to consumers: the rule and the Definition of Done are what travel.

## AGENT TOOLS AND ASSETS
- The inventory is also the single record of license and origin for assets and agent tools. `docs/design/TOKENS.md` and [licensing.md](./licensing.md) point here.
- An agent tool is always `Scope: dev` and optional. It is never a build, test, or runtime requirement.
- MCP configuration stays outside the repository and is never versioned with a token.
- A missing agent tool is reported, never replaced with an improvised substitute.

## PROJECT UTILITIES
- The pack declares its runtime utilities by name: `sh`, `git`, `sha256sum`, `diff`, `awk`, `sed`, `head`, `paste`, `tr`, `mktemp`, `cat`, `rm`, `mkdir`, `cp`, `mv`.
- These utilities come from the operating system (POSIX, coreutils, util-linux). The root README and both installation pages list the same names and state that provider.
- A command used by the project but absent from that list is declared in the inventory as class 3, with its own `Declared in`.

## DEFINITION OF DONE (DEPENDENCIES)
A change that touches a dependency is done only when:
- [ ] The inventory row exists, is complete, and is ordered by class and name.
- [ ] The native declaration exists and is named by `Declared in`.
- [ ] A new dependency was announced to the user before it was installed.
- [ ] The approval is recorded as `Approved-by: <name>, <date>` and dated in the inventory.
- [ ] The version comes from the single source and is not repeated elsewhere.
- [ ] `make deps-check` is green.
- [ ] `docs/human_guide` links the inventory.
- [ ] The license and origin of every added asset are recorded.

## WHAT NOT TO DO
- Do not install a dependency before the user approves it.
- Do not declare a dependency after using it.
- Do not repeat a version in two places.
- Do not resolve an open range at runtime.
- Do not hide a transitive dependency from the lockfile.
- Do not treat an agent tool as a project requirement.
- Do not use `latest`, a third-party `@vN`, or an unversioned `apt-get` without an approved and recorded deviation.
