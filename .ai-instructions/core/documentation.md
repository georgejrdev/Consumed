# INSTRUCTIONS FOR DOCUMENTATION

## SCOPE
These rules apply to every documentation file the AI creates, changes, moves, or deletes in this repository: `docs/design/DESIGN.md`, `docs/design/TOKENS.md`, `docs/human_guide`, `docs/spec`, and the root README.

## DOCUMENTATION LAYOUT
```text
docs/
├── design/
│   ├── DESIGN.md
│   ├── TOKENS.md          # tokens for the active visual reference
│   └── assets/
│       └── fidelity/      # one 1x contact sheet per slice, at most 500 KB
├── dependencies.md        # dependency inventory, English, outside the parity
├── human_guide/
│   ├── assets/            # shared images and diagrams, language-neutral
│   ├── en/
│   │   ├── README.md      # entry point and index of the English side
│   │   ├── installation.md
│   │   └── usage.md
│   └── pt-BR/
│       ├── README.md      # entry point and index of the Portuguese side
│       ├── installation.md
│       └── usage.md
└── spec/                  # only after a kickoff
    ├── SPEC.md
    └── Kickoff.md
```
- `docs/` is the only home for project documentation. Do not scatter Markdown at the root beyond the README.
- Obligatory: `docs/design/DESIGN.md` and `docs/human_guide/{en,pt-BR}/`, each with a `README.md`.
- `docs/spec/` exists only after a kickoff. It holds the agreed specification and the append-only decision log.
- `docs/design/TOKENS.md` is required whenever a visual reference is active; it is a file, not a folder, and it is outside the `en`/`pt-BR` parity.
- `docs/dependencies.md` is the dependency inventory. It is English and outside the `en`/`pt-BR` parity, and it is mandatory when the project has any dependency; its shape is owned by [dependencies.md](./dependencies.md). The CLI does not install it: each consumer creates its own in the next material change, without a mass migration.
- Fidelity evidence is at most one 1x contact sheet per slice under `docs/design/assets/fidelity/`, capped at 500 KB per file and 2 MB in total for the repository.
- This layout is owned here; how a visual reference is consumed — extraction, tokens, evidence, deviation — is owned by [figma.md](./figma.md).
- No other subfolder under `docs/` without an explicit request.
- A project without `docs/` is incomplete. Create the structure in the first change that touches the project, with real content: the guide README, the `DESIGN.md` with its Figma section, and nothing empty.
- The retired folder name is not used. The canonical name is `human_guide`; never recreate a retired folder or an alias.

## DESIGN.MD
- `docs/design/DESIGN.md` is the design decision log. It records the visual design and the software design: layout, components, interaction, and every deviation from SOLID or the dependency rules.
- The file has exactly two top-level sections, in this order: `## Figma` and `## Decisions`. Never invert them, never omit one.
- `## Figma` is a four-column table with `Name`, `Link`, `Scope`, and `Status`. Every Figma link the user provides is recorded here in the same change in which it was received, even before any implementation. A link `Status` is one of `active`, `archived`, or `superseded by D-XX`.
- Under each link, `## Figma` carries a frame inventory in the shape below. The inventory is append-only and lives in the same section; there is no third top-level section.
- The inventory `Scope` is `in scope` or `out of scope`. Every frame of the file is listed.
- The frame `Fidelity status` is one of `verified`, `pending`, or `deviation D-XX` — a different enum from the link `Status`.
- The `Node ID` column holds a node-id for a Figma frame and the file/region otherwise.
- Figma links are append-only. Never remove or rewrite a link; change its `Status` instead.
- When there is no Figma link, the section keeps the table header and the single line `None.` The section is never deleted.
- Each decision is numbered `D-01`, `D-02`, and so on, and contains `Date`, `Status`, `Context`, `Decision`, `Rationale`, and `Alternatives considered`.
- A decision is never deleted. A new decision supersedes the old one and the old one records `Status: superseded by D-XX`.
- `DESIGN.md` is a single file in English. It is outside the `en`/`pt-BR` parity, like `docs/spec`.
- Read `DESIGN.md` before changing UI, public API shape, or module boundaries. Write to it in the same change that makes the decision.
- Skeleton, to be copied and filled:

  ```markdown
  # Design — <project>

  ## Figma

  | Name | Link | Scope | Status |
  | --- | --- | --- | --- |
  | Home | https://www.figma.com/design/<key>/... | Landing page | active |

  <!-- One frame inventory per link, appended below its row. -->

  | Frame | Node ID | Scope | Fidelity status | Anchors (expected → measured) |
  | --- | --- | --- | --- | --- |
  | <frame> | <node-id> | in scope | pending | <anchor> <expected> → <measured> |

  ## Decisions

  ### D-01 — <title>

  - Date: YYYY-MM-DD
  - Status: active
  - Context: <what forced the decision>
  - Decision: <what was decided>
  - Rationale: <why>
  - Alternatives considered: <what was discarded and why>
  ```

## HUMAN_GUIDE
- The language folder is `en` or `pt-BR`. Never `pt`, `pt_br`, `pt_BR`, `br`, `english`, or a date.
- Each language folder contains a `README.md` that is both the entry point and the index of that language.
- File names are language-neutral and identical in both trees (`installation.md`, `usage.md`). The language lives in the folder, never in the file name.
- `docs/human_guide/{en,pt-BR}/README.md` carry the same sections as the root README, translated and in the same order, so switching language never loses information. They may add guide-only sections, such as the document index.
- Shared images and diagrams live once, in `docs/human_guide/assets/`, and are referenced from both languages. Never duplicate a binary per language.
- Everything a person needs in order to use, install, operate, or contribute to the project belongs here: overview, requirements, installation, configuration, usage, scripts, troubleshooting, FAQ, contributing, license.

## ROOT README
- There is exactly one `README.md` at the repository root, and it is written in English.
- Never create localized READMEs at the root (`README.pt-BR.md`, `README.pt.md`, `README.en.md`). Localization lives in `docs/human_guide`.
- The first line of the file is the language switcher, the third is the project title:
  ```markdown
  English | [Português](docs/human_guide/pt-BR/README.md)

  # Project name
  ```
- Canonical section order:
  1. language switcher, line 1
  2. `# <Project>`, line 3
  3. badge row (only with a public GitHub remote)
  4. blockquote tagline, 2–3 lines
  5. `<img>` preview (optional)
  6. `## Installation`
  7. `## Stack`
  8. `## Contributing` with `### Prerequisites` and `### Project rules`
  9. `## Documentation`
  10. `## License` (except this pack; see `core/README.md`)
- **Stack** lists the language and runtime, the build tool, and the services, one short bullet each. It never duplicates the guide.
- **Installation** is for the person who uses the project: runtime prerequisites, the link to the latest release when the project publishes releases, the shortest command, and a relative link to `docs/human_guide/<lang>/installation.md`. The tutorial stays in the guide.
- **Contributing** has the contributor prerequisites (language and dependency versions, supported operating systems, and the guide to read) and the project rules summarized in three bullets — tests, bilingual documentation, and CI/CD — plus the rules index link (`.ai-instructions/core/README.md` in a consumer).
- **Documentation** links the guide in the file's own language, with relative links.
- **License** uses the exact sentence from `core/licensing.md` and links `LICENSE`. `LICENSE.md` and `{license_name}` are forbidden.
- **Preview** uses the fixed path `docs/human_guide/assets/preview.png`, the alt text `<Project> preview`, and the line is omitted when no image exists. Never use `images/`.
- **Badges** exist only when the repository has a public GitHub remote. Take `<owner>/<repo>` from `git remote get-url origin` only when the host is `github.com`; keep exactly two path segments matching `^[A-Za-z0-9_.-]+$` and discard the scheme, host, port, userinfo, and `.git` suffix. Never copy the remote URL verbatim: a userinfo segment can be a credential. If the remote is missing, not GitHub, or does not match, omit the whole row. Exactly five badges with `?style=for-the-badge`: repo size, language count, open issues, open pull requests, and license. Escape `"` in the alt text.
- The instruction HTML comment in the skeleton is guidance only; remove it from the final README.
- English ↔ `pt-BR` heading table:

  | English | `pt-BR` |
  | --- | --- |
  | Installation | Instalação |
  | Stack | Stack |
  | Contributing | Contribuindo |
  | Prerequisites | Pré-requisitos |
  | Project rules | Normas do projeto |
  | Documentation | Documentação |
  | License | Licença |

- Skeleton, to be copied and filled:

  ```markdown
  English | [Português](docs/human_guide/pt-BR/README.md)

  # <Project name>

  <!-- Replace <owner>/<repo>. Remove this comment and the badge row when the repository is not public. -->

  ![GitHub repo size](https://img.shields.io/github/repo-size/<owner>/<repo>?style=for-the-badge)
  ![GitHub language count](https://img.shields.io/github/languages/count/<owner>/<repo>?style=for-the-badge)
  ![GitHub open issues](https://img.shields.io/github/issues/<owner>/<repo>?style=for-the-badge)
  ![GitHub open pull requests](https://img.shields.io/github/issues-pr/<owner>/<repo>?style=for-the-badge)
  ![License](https://img.shields.io/github/license/<owner>/<repo>?style=for-the-badge)

  > <Two or three lines about what the project does and for whom.>

  <img src="docs/human_guide/assets/preview.png" alt="<Project> preview">

  ## Installation

  <Runtime prerequisites, the link to the latest release, and the shortest command. Written for the person who uses the project, not the one who changes it. Link the guide: [Installation](docs/human_guide/en/installation.md).>

  ## Stack

  - <language and runtime>
  - <build tool or package manager>
  - <data stores, services, and optional tools>

  ## Contributing

  ### Prerequisites

  - <language and dependency versions>
  - <supported operating systems>
  - <guide the contributor must read>

  ### Project rules

  - <tests>
  - <bilingual documentation>
  - <CI/CD>
  - Full rules: .ai-instructions/core/README.md

  ## Documentation

  - [Full guide](docs/human_guide/en/README.md)
  - [Installation](docs/human_guide/en/installation.md)
  - [Usage](docs/human_guide/en/usage.md)

  ## License

  This project is licensed under the GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
  ```
- All links are relative and resolve from the file that contains them. Never link a file of this repository through an absolute `github.com` URL.

## LANGUAGE SWITCHER
- Every entry point starts with the switcher on line 1: the current language as plain text, the other language as a link.
- Root `README.md`:
  ```markdown
  English | [Português](docs/human_guide/pt-BR/README.md)
  ```
- `docs/human_guide/en/README.md`:
  ```markdown
  [README](../../../README.md) | English | [Português](../pt-BR/README.md)
  ```
- `docs/human_guide/pt-BR/README.md`:
  ```markdown
  [README](../../../README.md) | Português | [English](../en/README.md)
  ```
- The switcher is reciprocal: from either side the reader reaches the other language and the project README in a single click.
- Do not add a third language, a third link, or flags and icons to the switcher without explicit instruction.

## TRANSLATION PARITY
- The two trees are mirrors: every file in `en/` has a file with the same relative path in `pt-BR/`, and vice versa. There is no exception and no orphan file.
- Documentation in only one language is not a partial delivery, it is an incomplete change. It must not be committed, pushed, or merged.
- Every change is written on both sides in the same commit. Translation is not a follow-up task, a debt, or a later commit.
- English is the source of truth for structure and meaning; `pt-BR` is the source of truth for Portuguese terminology.
- A translation is not word-for-word, but it must carry the same instructions, warnings, and limits. Never soften a warning and never drop a limitation.
- If a correct translation is beyond reach in the current change, the AI stops and asks the user. It never writes one side as a temporary state.
- Deleting a document means deleting both sides in the same commit.

## LANGUAGE POLICY
- The repository has exactly two documentation languages: English and Brazilian Portuguese (`pt-BR`).
- Everything addressed to a developer, a user, or a future reader is written in English: root README, source comments, commit messages, workflow names, branch names, `DESIGN.md`, `docs/spec`.
- Brazilian Portuguese appears only on the `pt-BR` side of `docs/human_guide`.
- Conversation with the user follows the user's language; documentation does not. A task requested in Portuguese is still documented in English and translated to `pt-BR` in the same change.

## WHAT DOES NOT BELONG HERE
- Design decisions and their rationale: those go to `docs/design/DESIGN.md`.
- Scope, requirements, and acceptance criteria: those go to `docs/spec/`.
- AI agent instructions: those go to `.ai-instructions/`.
- Internal architecture deep dives, unless a user needs them to operate the project.
- Hand-written API references: generate them instead of maintaining two hand-edited copies.

## WRITING RULES
- Every file starts with a single H1 title, and the heading order is identical in both languages, so navigation and anchors line up.
- Code blocks, command names, paths, environment variables, identifiers, and program output are never translated. Only the comments inside them may be.
- Document the command that actually exists in the project, never an aspirational one. When the script changes, the documentation changes in the same commit.
- Do not duplicate content between the root README and `docs/human_guide` beyond the summary the language switch requires. A duplicated paragraph is a paragraph that will eventually contradict itself.
- Screenshots and diagrams are added only when they carry information that text cannot, and both languages reference the same file.
- Tables of commands stay short and aligned with `package.json`, `Makefile`, or the project's task runner — never invented.

## AGENT RULES
- Before writing public documentation, read the root README, `docs/design/DESIGN.md`, and the existing `docs/human_guide` tree, and follow the structure that is already there.
- Every Figma link received from the user is written to `DESIGN.md` in the same change. A link that exists only in the conversation was lost.
- Every documentation change is written in both languages in the same commit. A document on only one side must not be committed.
- Before finishing, verify that each file has its counterpart in the other language and that no page exists on a single side.
- When the root README changes materially, update `docs/human_guide/pt-BR/README.md` in the same commit.
- Never translate identifiers, and never invent product names, features, or limits while translating.
- Never rename a language folder or move a file between languages to fix a broken link. Fix the link.
- Documentation changes are `docs:` commits (see core/commits-and-branches.md).
- If the repository has no `docs/` yet, create it in the first change that produces documentation; do not create empty scaffolding on an unrelated task.

## DEFINITION OF DONE (DOCUMENTATION)
A documentation change is done only when:
- [ ] `docs/design/DESIGN.md` exists with the `## Figma` section before `## Decisions`.
- [ ] Every Figma link provided so far is registered, with no link removed.
- [ ] Visual fidelity: the active reference has `docs/design/TOKENS.md` and a frame inventory in the shape owned by [figma.md](./figma.md).
- [ ] The dependency inventory `docs/dependencies.md` exists when the project has a dependency, in the shape owned by [dependencies.md](./dependencies.md).
- [ ] `docs/human_guide/en/` and `docs/human_guide/pt-BR/` both exist, each with a `README.md`.
- [ ] Every file has a counterpart with the same relative path in the other language.
- [ ] Headings, commands, and code blocks are equivalent on both sides.
- [ ] Every relative link resolves from the file that contains it.
- [ ] The root README is in English and starts with the language switcher.
- [ ] The root README has the model sections in order, with `Installation` before `Stack`.
- [ ] Badges exist only with a public GitHub remote; the preview only when `docs/human_guide/assets/preview.png` exists.
- [ ] The License section uses the `licensing.md` sentence and links `LICENSE`, except in this pack, which is exempt (see `core/README.md`).
- [ ] The `pt-BR/README.md` contains the translated content of the root README, with the same sections and heading order.
- [ ] No localized README at the root, no language in file names, and no retired folder name.
- [ ] Shared assets are stored once and referenced by both languages.

## WHAT NOT TO DO
- Do not write documentation in only one language, for any reason.
- Do not leave a translation for a later commit, a follow-up task, or an issue.
- Do not create `README.pt-BR.md` at the root.
- Do not recreate a retired documentation folder or an alias.
- Do not put the language in a file name inside `docs/human_guide`.
- Do not delete or rewrite a Figma link; mark its status instead.
- Do not put design decisions in the human guide or scope in `DESIGN.md`.
- Do not translate commands, paths, identifiers, or code.
- Do not link a repository file by absolute `github.com` URL.
- Do not duplicate the manual in the root README.
- Do not add a badge row to a private repository or one without a remote.
- Do not link `LICENSE.md`, `images/`, or a license placeholder.
- Do not copy the remote URL verbatim into a badge; userinfo in the URL can be a credential.
- Do not turn `Installation` into a tutorial; the guide owns the steps.
- Do not add sections to the model order without need.
- Do not add a third language or a degenerate switcher layout.
- Do not leave a broken link behind after moving or renaming a document.
- Do not document commands that the project does not have.
