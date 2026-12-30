# Kickoff — Consumed

**Started:** 2026-11-10
**Status:** complete — Round 16 approved on 2026-12-01 (Rounds 16A–16D)

## Repository context (verified before the first question)

- Repository practically empty: only `.git/` and `.ia-instructions/` (the pack in force at the time,
  replaced by `.ai-instructions/` in Round 15).
- No `README.md`, `AGENTS.md`, build manifests, code or previous `docs/spec/`.
- `.ia-instructions/` (historical name) established rules that became **project constraints**:
  - Commits in English, format `<type>(<scope>): <imperative description>`, closed type list (`feat`,
    `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `style`, `chore`), `wip:` only on a
    branch.
  - Branch per type (`feature/`, `bugfix/`, `hotfix/`, `refactor/`, `chore/`, `docs/`, `test/`,
    `ci/`), `--no-ff` merge preserving commits, never squash the whole branch, `--force-with-lease`.
  - Tests: mandatory triple coverage (happy / edge / failure), ≥80% line and branch coverage on new
    code, deterministic and isolated tests, mocking only at system boundaries, mandatory local run
    of the suite, editing a legacy test to "make it pass" is forbidden.

---

## Round 0 — Framing

**Date:** 2026-11-10

**Questions**

1. Q: What is "Consumed"? (a) consumed-media log, (b) recurring-consumption control, (c)
   metering/billing, (d) other.
   A: **(a) Consumed-media log**, initially **films and books**.
2. Q: Project type and spec depth (script, internal tool, MVP, production, library).
   A: **MVP** (3–4 interview rounds).
3. Q: Who uses it and in what situation.
   A: **The author himself, on the PC, initially.** Extra context given by the user: in the future
   there will be **two versions** — one in **Docker on the PC serving a web page**, and later **an
   app**. The repository is, from the start, a **monorepo**. The app part is explicitly deferred.
4. Q: What does "it worked" mean at the first milestone.
   A: **Accepted the recommendation**: in a 5-minute session, record what was consumed and be able
   to answer "what did I consume this month?" without a spreadsheet.
5. Q: Non-goals to declare from the start.
   A: **Accepted the full recommendation**: (a) no native mobile app in the MVP — only responsive
   web; (b) no multi-user/social; (c) no external integrations; (d) no monetisation/billing/plans;
   (e) no AI/automatic recommendations.

**Decisions**

- **D1 — The product is a consumed-media log.** Initial media scope: **films and books**.
  Rationale: the most direct reading of the name, a small MVP, immediate value for a single user.
- **D2 — Depth: MVP (3–4 rounds).** Rationale: empty repository, the cost of getting the scope wrong
  is high now; it covers the one-way doors without demanding premature compliance/observability.
- **D3 — Single user, personal use, on the PC through the browser.** Rationale: removes
  multi-tenancy and complex auth from the MVP while keeping the path open.
- **D4 — The repository is a monorepo, with two planned targets: web (now, in Docker on the PC) and
  app (future, deferred).** Rationale: explicit user decision. Architectural consequence: the
  backend cannot be coupled to the web renderer; it needs a contract consumable by another client.
- **D5 — MVP non-goals:** native app, multi-user/social, external integrations, monetisation,
  AI/recommendations. Rationale: each one adds a one-way door (multi-user auth, billing,
  third-party ingestion) without blocking the success milestone.

**Deferred**

- Mobile app: out of the MVP by user decision ("leave it for later"). It only requires that the
  monorepo and the API contract do not prevent it.

**Assumptions**

- The MVP can be delivered by one person, without a hard external deadline. Validate in Round 1.
- "Consumed" means "already finished/watched", not "currently consuming". Validate in Round 3 (data
  model).

---

## Research — stack facts (November 2026)

Survey done in parallel with Rounds 0–1, so that Round 2 arrives with real versions. **It is not a
decision**; decisions only enter Round 2.

| Layer | Stable version | Confidence |
| --- | --- | --- |
| Node.js LTS | 26.13.0 (Active LTS since 2026-10-28; EOL 2029-04-30) | Confirmed (nodejs.org, schedule.json) |
| TypeScript | 7.0.2 | Confirmed (npm registry, MS blog) |
| pnpm | 12.18.0 | Confirmed (npm registry) |
| Turborepo / Nx | 2.11.10 / 24.0.5 | Confirmed (npm registry) |
| Next.js | 16.4.6 | Confirmed (npm registry, Next 16 blog) |
| Vite / React / plugin-react | 8.3.7 / 19.3.1 / 6 | Confirmed (npm registry, blogs) |
| Hono / Fastify / NestJS | 4.13.17 / 5.12.8 / 12.4.2 | Confirmed (npm registry) |
| Elysia | 2.0.0-rc on the `latest` dist-tag | Confirmed (npm registry) — **`latest` is an RC** |
| Drizzle ORM | 0.45.4 (1.0 in RC) | Confirmed (npm registry) |
| Prisma | client 7.10.1; CLI `latest` = 8.0.0-rc.33 | Confirmed (npm registry) — **`latest` is an RC** |
| better-sqlite3 | 13.0.3 | Confirmed (npm registry) |
| Zod / Valibot | 4.6.7 / 1.5.0 | Confirmed (npm registry) |
| Vitest / Playwright | 5.1.0 / 1.65.0 | Confirmed (npm registry) |
| Expo | 58.0.23 (SDK 58) | Confirmed (npm registry) |
| Litestream | 0.5.18 (Go binary, active on 2026-11-03) | Confirmed (GitHub release) |

Findings that affect future decisions:

- **TypeScript 7.0 does not expose a compiler API.** Tools that import `typescript`
  (typescript-eslint) require an alias to TS 6. Alternative: adopt **Biome** instead of ESLint.
  Decide in Round 4.
- **Drizzle is on 0.x** with 1.0 in RC: pin the exact version, without `^`.
- **Prisma's and Elysia's `latest` point to an RC** — installing without a pin gets an unstable
  release.
- **The npm package `litestream` (0.0.5, 2022) is not the real Litestream** — use the Go binary
  0.5.18.

Research gaps (Undetermined, no primary source): SQLite best practices in Docker (WAL/backup),
stability of `node:sqlite` on Node 26, coverage syntax in Vitest 5 in a monorepo, Elysia 1.x, Bun/npm
workspaces, React Native inside SDK 58, self-hosting Next (`output: 'standalone'`). None of them
blocks Round 2; the Next vs Vite+Hono comparison will be redone with a primary source before the
decision.

---

## Round 1 — Constraints

**Date:** 2026-11-10

**Questions**

1. Q: Deadline, team and cost. (a) solo/no deadline/zero cost, (b) solo with cheap hosting, (c) fixed
   delivery date.
   A: **(a) solo, no fixed deadline, zero cost** — only the PC, no cloud.
2. Q: Offline-first or online-only? (a) online-only, (b) offline-capable from the MVP, (c)
   online-only with a design that does not prevent sync later.
   A: **Deferred by the user**: "we need to discuss this better, starting from the infrastructure we
   are going to work with."
3. Q: Network exposure and authentication. (a) only `localhost`, (b) LAN with a password, (c)
   internet with real auth.
   A: **(a) only `localhost`, no authentication in the MVP**, with an auth trigger when leaving
   localhost.
4. Q: Privacy, telemetry and LGPD. (a) no telemetry/third parties, (b) anonymous analytics, (c)
   detailed logs with content.
   A: **(a) no telemetry, no analytics, no third parties**; data only in the local volume.
5. Q: Backup and durability. (a) export/import through the interface, (b) automated backup on the
   host, (c) nothing in the MVP.
   A: **(a) export and import through the interface in the MVP.**
6. Q: Interface language and date semantics. (a) pt-BR UI + code/commits in English + `dd/mm/aaaa`,
   (b) English UI, (c) i18n.
   A: **(a) pt-BR UI, code and commits in English, dates `dd/mm/aaaa`.**

**Decisions**

- **D6 — Zero-cost operation, solo, no external deadline.** Rationale: a personal MVP does not
  justify recurring cost or ops; it also eliminates the managed Postgres option and any third-party
  service.
- **D7 — The application listens only on `localhost`, without authentication in the MVP.**
  Rationale: a single user on their own machine; a login without distinct users only adds friction.
  **Explicit trigger:** the moment the application is exposed outside `localhost` — LAN or app —
  authentication becomes a prerequisite of the first external access, not a future improvement.
- **D8 — No telemetry, no analytics, no third-party services; logs do not record item content**
  (title, rating, comment). Rationale: no data leaves the machine; LGPD is solved by the absence of
  third-party processing, not by a written policy.
- **D9 — Export and import the history as JSON through the interface itself, in the MVP.**
  Rationale: it is the only irreversible loss of the project; manual export is cheaper than
  automation, is testable and serves as a migration when the app arrives. Automated backup
  (Litestream) comes later.
- **D10 — Language: pt-BR UI, English identifiers and commits, dates displayed as `dd/mm/aaaa`.**
  Rationale: i18n in the MVP is cost without a user; separating product language from code language
  keeps consistency with `.ia-instructions` (now `.ai-instructions`).

**Deferred**

- **Offline vs online-only (Q2)** — depends on the infrastructure chosen in Round 2. It returns in
  Round 3, together with the data model, so that synchronisation is not decided before knowing where
  the data lives.
- Continuous automated backup (Litestream) — after the MVP; manual export covers the risk until
  then.
- Authentication — deferred with a trigger (D7), not forgotten.

---

## Round 2 — Stack and architecture (opened, then reopened)

**Date:** 2026-11-10

**First formulation (agent recommendations, NOT adopted):** Vite+React / Hono / Drizzle / SQLite /
pnpm with `packages/contract` in Zod / single container.

**User answers (replace the recommendations):**

1. Q: Web format + backend.
   A: **Angular + Java Spring.** Fully replaces the TypeScript option.
2. Q: Database.
   A: **(c) SQLite now, with a rehearsed migration path.**
3. Q: Data access.
   A: **"The Spring ORM"** — that is, Spring Data JPA / Hibernate (to confirm whether JPA or JDBC;
   see the conflict below).
4. Q: Monorepo format.
   A: **(a)** — but the original option was pnpm/Turbo, invalid on this stack. It needs to be
   reinterpreted.
5. Q: Where the API contract lives.
   A: **(a)** — but the original option was Zod in `packages/contract`, invalid between Java and
   TypeScript. It needs to be reinterpreted.
6. Q: Docker packaging.
   A: **(a) one container**, same origin. It translates to Spring Boot serving the static Angular
   build.

**Accepted consequences**

- **D11 — Language and runtime: Java + Spring on the backend, Angular on the frontend.** User
  decision; replaces the TypeScript recommendation. It will not be reopened, only detailed
  (versions, build tool).
- **D12 — Persistence via "the Spring ORM".** Detail (JPA vs JDBC) still open because of the
  conflict with SQLite.
- **D13 — The monorepo now has two build ecosystems** (Maven or Gradle + npm). That invalidates the
  use of pnpm workspaces as the single orchestrator.

**Conflict identified (factual, to be resolved)**

- SQLite is not a first-class dialect in Hibernate; support tends to come through
  `hibernate-community-dialects`, with limitations on DDL, `ALTER TABLE`, `IDENTITY` and locking. In
  other words: **Q2=c (SQLite) + Q3 (JPA) is the highest-friction combination of this stack.**
  Postgres in a container remains compatible with D6 (zero cost), because it is local and
  unmanaged.
- Consequence: the "database × persistence" decision has to be taken together, not separately.

---

## Round 2 — final decisions

**Date:** 2026-11-10

**Questions**

1. Q: Database × persistence: (a) SQLite+JPA, (b) SQLite+JdbcClient, (c) Postgres+JPA.
   A: **(c) Postgres 17 in a container + Spring Data JPA + Flyway.**
2. Q: Java ↔ Angular contract: (a) generated OpenAPI + generated TS types, (b) duplicated DTOs, (c)
   spec only as documentation.
   A: **(a) OpenAPI generated by `springdoc` + type generation for Angular.**
3. Q: Backend build: Maven or Gradle.
   A: **Maven.**
4. Q: Monorepo layout: (a) apps/api + apps/web + Makefile, (b) Maven multi-module with
   `frontend-maven-plugin`, (c) Nx.
   A: **(a)** — separate native builds, Makefile at the root.
5. Q: Docker packaging: (a) one container, (b) two containers with a proxy.
   A: **(b) two containers** — nginx serving Angular + Spring behind the `/api` proxy.

**Decisions**

- **D14 — Postgres in a container + Spring Data JPA + Flyway.** *Supersedes the SQLite answer (Q2=c)
  of the previous formulation.* Rationale: JPA is only first-class over Postgres; SQLite would
  require Hibernate's community dialect with limitations on DDL/`ALTER TABLE`/`IDENTITY`. D6 (zero
  cost) is preserved: it is a local container, not a managed service.
- **D15 — Single contract via OpenAPI generated by `springdoc`, with TypeScript types generated for
  Angular.** Rationale: it preserves the "single source of contract" intent of the original answer
  (Zod), adapted to the Java/TypeScript boundary. Divergence becomes a build error, not a silent
  bug.
- **D16 — Maven** as the backend build (versioned `mvnw`). Rationale: the universal Spring
  convention, less ceremony than Gradle for 2 tables and few routes.
- **D17 — Layout: `apps/api` (Maven), `apps/web` (Angular/npm), `contracts/openapi.yaml`, `Makefile`
  and `docker-compose.yml` at the root.** Rationale: each ecosystem with a native build; a single
  documented entry point; no orchestrator (Turbo/Nx) for 2 apps.
- **D18 — Two containers: nginx (Angular static files + `/api` proxy) and Spring.** *Supersedes the
  "one container" answer of the previous formulation (Q6=a).* Rationale: explicit user decision in
  the review. Accepted consequence: more configuration (proxy), but the browser keeps talking to a
  single origin — **CORS is not needed** as long as `/api` is proxied by nginx; that becomes an
  acceptance criterion.

**Reversals recorded**

| Item | Before | Now | Reason |
| --- | --- | --- | --- |
| Database | SQLite (Q2=c, 1st formulation) | Postgres in a container (D14) | Dialect friction with JPA |
| Packaging | One container (Q6=a) | Two containers (D18) | User choice in the review |

---

## Research — Java/Spring/Angular stack (November 2026)

Replaces, **for decision purposes**, the previous TypeScript research (kept above as history).
Sources: `repo1.maven.org` maven-metadata, npm registry, official docs and endoflife.date. The
`search.maven.org` index is stale and was discarded as a source.

| Layer | Version | Confidence |
| --- | --- | --- |
| JVM | Temurin **25** LTS (25.0.5+8), EOL 2031-09 | Confirmed |
| Framework | **Spring Boot 4.1.2** (Spring Framework 7.0.10+), accepts Java 17–27 | Confirmed |
| Build | Maven 3.6.3+ (wrapper) | Confirmed |
| ORM | Hibernate 7.4.x (via the Boot BOM) | Artifact confirmed; exact BOM version pending |
| Migration | Flyway (via the BOM) | same |
| Docs/contract | `springdoc-openapi-starter-webmvc-ui` **3.2.0** | Artifact confirmed; compatibility with 4.1.2 **not verified** |
| Web codegen | `orval` **8.47.0** (Angular `HttpClient` client) | Confirmed |
| Web | Angular **22.2.5** (CLI 22.2.6), `application` builder | Confirmed |
| Web tests | **Vitest** — the Angular default; `zone.js` is no longer required (zoneless default since v21) | Confirmed |
| E2E | Playwright **1.65.0** | Confirmed |
| API tests | JUnit 6.1.3, Testcontainers 2.0.5 | Artifact confirmed; the Boot BOM may manage older versions |
| Coverage | JaCoCo **0.8.16** | Confirmed |

**Findings that change decisions**

- **Spring Boot 3.5 left OSS support on 2026-06-30 and 4.0 ends on 2026-12-31.** For a new project,
  4.1.2 is the only rational line (OSS until 2027-07-31). It is not a preference: the other lines are
  dead or dying.
- **D14 (Postgres) is validated.** SQLite with JPA would require **two** community artifacts —
  `hibernate-community-dialects` (dialect `org.hibernate.community.dialect.SQLiteDialect`,
  "best-effort") and `flyway-database-nc-sqlite` (`flyway-database-sqlite` does not exist). Exactly
  the debt D14 avoided.
- **D18 (two containers) is validated for another reason:** Spring has no native SPA fallback, and a
  Java fallback would need to exclude `/api`, `/actuator` and `/v3/api-docs` so as not to swallow the
  API. With nginx, the problem does not exist.
- **New risk in D15:** `springdoc` 3.2.0 is the line for Boot 4, but compatibility with 4.1.2 was not
  confirmed in a primary source. Mitigation: smoke test of `/v3/api-docs` in the first API commit; if
  it fails, the spec becomes hand-written in `contracts/openapi.yaml` and becomes the source of
  truth, with a contract test against the API.

**Gaps that block only the final pin (not the decision)**

- **Node** version and **TypeScript** peer required by Angular 22 (`typescript@7` is probably outside
  the peer range; `ng update` should require TS 6.x).
- Exact versions of **Hibernate / Flyway / JUnit** managed by the Boot 4.1.2 BOM.
- Current tag of the **postgres** image and the existence of a distroless image for Java 25.
- Whether `springdoc` 3.2.0 emits **OpenAPI 3.1** by default.

---

## Open questions (consolidated)

| Question | Why it matters | Owner | Needed by |
| --- | --- | --- | --- |
| Data model, REST contract, export/import, UI (Round 3) | Defines what will be built and tested | User | Before the code |
| Offline vs online-only (deferred in Round 1) | Decides IDs and whether there is synchronisation | User | Round 3 |
| Lint/format for Java and Angular (Round 4) | CI criterion | User | Before the code |
| Node/TS for Angular 22, Boot 4.1.2 BOM, Postgres tag, OpenAPI 3.1 | Exact pins | Agent (research) | Before the first commit |

## Assumptions

- "Consumed" means already finished — validate in Round 3.
- `springdoc` 3.2.0 works with Boot 4.1.2 — validate with a smoke test; fallback already defined.
- The user does not intend to expose the application outside `localhost` in the MVP — D7 has a
  written trigger in case that changes.

---
## Round 3 — interrupted by a new requirement (synchronisation)

**Date:** 2026-11-10

**Answer received**

1. Q: Offline vs online-only.
   A: **(a)**, accompanied by a requirement that was not in the option set: *"when the app arrives, it
   will work like Obsidian free: it will need an app like Syncthing to synchronise a vault, which
   will hold all the user's information. That folder must be exposed outside Docker to allow that."*

**Contradiction identified (fact, not preference)**

- Syncthing synchronises **files**. A **Postgres** data directory (D14) is not file-synchronisable,
  and a live-copied SQLite file risks corruption. Therefore **D14 + "vault synchronised by
  Syncthing" cannot coexist**.
- "Online-only with the server as the source of truth" (Q1=a) does not survive either: in a
  file-synchronised vault there is no server — the local file is the source of truth.
- Decisions D13 (two-ecosystem monorepo), D16 (Maven), D17 (layout) and D18 (containers) are **on
  hold** until the target architecture is defined.

**Questions 2–6 of Round 3**

They were not answered and **will not be repeated in this frame**: "single `consumption` table"
presupposes a relational database. If storage becomes files, the data model changes in nature and
will be asked again in Round 5.

**User's question to the agent**

> "Thinking it over, what do you think about throwing the whole current stack away and thinking about
> a native app, like Obsidian, for PC?"

**Deferred**

- Round 3 (data, contract, UI), Round 4 (quality/ops) and Round 5 (confirmation) — suspended until the
  architecture decision.

---

## Research — local-first native app (November 2026)

Sources: crates.io, npm, GitHub Releases, official Tauri/Electron/Syncthing docs.

| Item | Version | Confidence |
| --- | --- | --- |
| Tauri (crate) | **2.12.5** (3.0 in alpha) | Confirmed |
| `@tauri-apps/api` / `cli` | 2.12.4 | Confirmed |
| `tauri-plugin-fs` | 2.7.1 | Confirmed |
| `tauri-driver` / `@wdio/tauri-service` | 2.1.0 / exists (exact version pending) | Confirmed |
| Electron | **45.2.3** (Chromium 156, Node 24) | Confirmed |
| Playwright | 1.65.0 (Electron support is **experimental**) | Confirmed |
| Avalonia / Flutter / Compose MP / egui / iced | 12.1.6 / 3.47.9 / 1.12.2 / 0.37.0 / 0.14.0 | Confirmed |
| Syncthing | **2.1.7** | Confirmed |
| Angular | 22.2.5 | Confirmed |
| Capacitor / Ionic Angular | 8.6.0 / 9.0.10 | Confirmed |
| `gray-matter` / `js-yaml` / `remark-frontmatter` | 4.0.3 / 5.5.0 / 5.0.0 | Confirmed |
| Rust YAML | `yaml-rust2` 0.13.0 — **`serde_yaml` is deprecated** | Confirmed |
| `cr-sqlite` | 0.16.3, **no release since Jan/2024** | Confirmed → do not use |

**Findings that change decisions**

- **Angular is an official `create-tauri-app` template.** The pivot does **not** discard the Angular
  choice (D11 partially survives): Spring/Postgres/Maven/Flyway/Docker/nginx die, not the frontend.
  That greatly reduces the cost of the pivot.
- **Syncthing resolves conflicts per whole file.** The loser becomes
  `<file>.sync-conflict-<date>-<time>-<device>.<ext>` and **the conflict file is then synchronised as
  a normal file** to every device. The oldest mtime wins. Direct consequence: **one file per item is
  a requirement, not a preference** — a single large file loses everything in a conflict and
  re-hashes the whole file on every save.
- **Mobile through Syncthing has real friction.** The official Syncthing Android app has an
  **archived** repository (last push 2024-12); the active path is **Syncthing-Fork**. On iOS there is
  no free official app: **Möbius Sync is paid** and `SushiTrain` exists (open source). This does not
  invalidate the model, but it has to enter the SPEC as a constraint of the future app, not as a
  detail.
- **E2E of a Tauri app is viable** (satisfies `.ia-instructions`, now `.ai-instructions`):
  `@wdio/tauri-service` with an
  embedded WebDriver on Windows/Linux/macOS, plus "browser mode" for fast component tests. Pure
  `tauri-driver` does not cover macOS.
- **Windows distribution has a real cost:** Win11's Smart App Control blocks unsigned apps even
  without a download, and an EV certificate no longer gives instant reputation on SmartScreen. Cheap
  alternative cited: Azure Artifact Signing.
- **Electron as an alternative:** 45.2.3, mature E2E through Playwright (experimental, but
  supported), however with an embedded Chromium (size/RAM) and the recommendation not to use
  `file://`.

**Research gaps (Undetermined)**

- Tauri 2.12 MSRV; real maturity of Tauri Mobile; Tauri vs Electron size/RAM with a source; whether
  Obsidian's vault format is documented for third-party writes; risk of SQLite inside a Syncthing
  folder (today only *Inferred*); Angular inside the `tauri://` protocol (routing/CSP/`fetch`).

---

## Round 4 — Target architecture (decided) + doubt about Obsidian

**Date:** 2026-11-10

**Questions**

1. Q: Target architecture: (a) native app + vault, (b) current server, (c) hybrid, (d) do not build.
   A: **(a) native app + file vault.**
2. Q: Why build the app, instead of using Obsidian.
   A: **Not answered.** The user returned the question: *"My biggest problem would be handling the
   data, for example having more advanced statistics, like how many pages were read in a given time,
   which publisher was read the most. Wouldn't Obsidian already solve that?"*

**Decisions**

- **D19 — Architecture: native desktop app + file vault synchronised by Syncthing.** Rationale: it is
  the only model in which the user's requirement ("a vault like Obsidian free, synchronised by
  Syncthing") is coherent by construction. Discarded for incompatibility: D12 (JPA), D13 (two
  ecosystems), D14 (Postgres), D15 (OpenAPI), D16 (Maven), D17 (layout), D18 (containers). D11
  partially survives: Angular remains as the frontend.

**Discovery relevant to Round 5**

The examples given by the user ("how many pages were read in a period", "most-read publisher") **are
not covered by the current data model**: they require reading progress (start/end or pages) and
book-specific metadata (publisher, pages). That reopens the "only consumed / no status" decision of
Round 3 (Q3) and widens the model.

**Deferred**

- Q2 becomes the central question of Round 5, because it decides whether the app justifies itself.

---

## Round 5 — Statistics and data model

**Date:** 2026-11-10

**User clarification (changes the scope)**

> "Syncthing was just an example; how the user shares that vault is their problem."

Consequence: **synchronisation leaves the product scope**. The app reads and writes a local folder;
distributing/sharing that folder is the user's responsibility. That removes the need for UI to
resolve `.sync-conflict-*`, for merge logic and for any cross-device sync design.

**Questions**

1. Q: Are statistics central or accessory?
   A: **Central.** *"Ignore Obsidian, we are going to build Consumed."*
2. Q: How to measure "pages read in a period" — (a) only `finished_on`, (b) `started_on`+`finished_on`
   with apportioning, (c) reading sessions.
   A: **Deferred** — "decision for later".
3. Q: Metadata per media type — (a) optional fields in the same file, (b) free-form bag, (c) file per
   type.
   A: **(a) optional fields per type in the same file.**
4. Q: Reconsumption — (a) one file per event, (b) one file per work, (c) forbid duplicates.
   A: **Deferred** — "we will still discuss this kind of thing later".

**Decisions**

- **D20 — Statistics are a central requirement, not an accessory.** The app justifies itself through
  the UX and the statistics; the "use Obsidian" alternative is discarded by user decision. Rationale:
  without it, the file-vault architecture would not pay for the cost of building.
- **D21 — Type-specific metadata, optional, in the same file.** Book: `pages`, `publisher`, `author`,
  `started_on`, `finished_on`. Film: `director`, `runtime`, `year`, `watched_on`. Only the relevant
  fields exist in the file. Rationale: strong validation where the statistics depend on it (number
  and date), without blocking future media.
- **D22 — Synchronisation is OUT of scope.** The app does not synchronise, does not resolve conflicts
  and does not know about the cloud; it receives a folder path and operates there. Rationale:
  explicit user decision.

**Deferred with cost mitigation**

- **Page measurement (Q2):** the schema already includes `started_on` and `finished_on` as optional.
  So deciding later between "only the end date" or "apportioning over the interval" becomes a **query
  rule**, not a data migration.
- **Reconsumption (Q4):** the format default is to allow duplicates (one file per event). Deciding
  later only restricts or groups; it does not require changing the storage.

**New assumptions**

- The vault is a normal filesystem folder, opened by the app through a configured path. No service,
  port or background process.

---

## Round 6 — Storage, shell and screens

**Date:** 2026-11-10

**Questions**

1. Q: Format of each item — (a) Markdown+frontmatter, (b) JSON per item, (c) single file.
   A: **None.** The user corrected the premise: *"You are taking the Obsidian part too seriously, the
   only comparison was with the vault format. We can use a database normally for the records."*
2. Q: Native shell — Tauri, Electron, PWA.
   A: **(b) Electron.** The user asked what E2E is (answered in the conversation).
3. Q: Layout and file names in the vault.
   A: **Answered in Q1** — without files per item, there is no naming convention to define. Only
   where the database file lives remains.
4. Q: MVP screens.
   A: **Defined in Figma**: `https://www.figma.com/design/9DQhGphfeBrbPN3KTEPP71/Consumed`

**Decisions**

- **D23 — Storage in a local database (SQLite), not in files per item.** *Supersedes the "one file per
  item" premise of D19.* Rationale: the comparison with Obsidian was about the *vault format* (a
  folder the user can move/share), not about Markdown files. With sync out of scope (D22), the
  synchronisation-safety argument disappears and a local database is simpler, typed and queryable.
- **D24 — Shell: Electron 45.2.3 + Angular 22.** Rationale: a single language (TypeScript), file I/O
  through Node without a new layer, E2E with Playwright and a consistent Chromium webview across
  systems.

**Consequences of D23**

- Out of the stack: Markdown, frontmatter, `gray-matter`, `js-yaml`, and the discussion of YAML type
  ambiguity.
- D21 (optional fields per type) **survives**, now as nullable columns in the same table — even better
  for statistics (direct SQL).
- The "vault" becomes a folder holding the database file (`consumed.db`), which the user can move,
  copy and version on their own.

**Figma inventory (6 screens)**

| Screen | Content |
| --- | --- |
| **Home** | Header with profile/avatar, navbar (HOME · FILMS · BOOKS · STATISTICS), "LAST 5 MOVIES WATCHED" (5 cards), "LAST 5 BOOKS READ" (5 cards), a 264×571 side panel (content not identified) |
| **Films** | Grid of 9 posters (5 columns) + search bar |
| **Books** | Grid of 10 covers + search bar |
| **Film Selected** | Poster, title with year, numeric rating ("10"), "Watched on", free-text note, and metadata: Directed by, Running time, Screenplay by, Produced by, Distributed by, Language |
| **Book Selected** | Cover, title with year, rating ("10"), "Read on", free-text note, and metadata: Author, Publisher, Pages, Language, ISBN |
| **Statistics** | **Empty** — only header, navbar and footer |

**Gaps the Figma creates**

- **Rating scale:** the design shows `10`, not `1–5`. It needs to be confirmed.
- **Images:** every screen depends on a poster/cover, and the Figma does not define the origin (URL,
  local file or none).
- **Statistics is empty** precisely on the screen that corresponds to the central requirement (D20).
- **Search field** appears in Films and Books, but there is no defined behaviour (title? author?
  instant?).

---

## Round 7 — Model, metrics and search

**Date:** 2026-11-10

**Questions**

1. Q: Rating scale — 0–10, 1–5 stars, 0–10 with half points.
   A: **(a) integer from 0 to 10.**
2. Q: Origin of the images — local file, URL, none.
   A: **(a) local file copied into the vault.**
3. Q: Content of the Statistics screen.
   A: **(a) four numbers + one chart:** items per month, pages per month, average rating, most-read
   publisher.
4. Q: Where the database file lives.
   A: **(a) folder chosen by the user on first run.**
5. Q: Search behaviour.
   A: **(b) title + author/publisher/director**, insensitive to accents and case.
6. Q: The Home side panel (264×571).
   A: **Not decided by the user** — "I haven't decided yet, that's why it is blank".

**Decisions**

- **D25 — Integer rating from 0 to 10.** Rationale: it is the scale the Figma draws; an integer keeps
  the average simple.
- **D26 — Images copied into the vault.** Rationale: the vault stays self-contained and does not
  depend on URLs that rot.
- **D27 — Statistics metrics: items per month, pages per month, average rating, most-read publisher,
  with a chart.** Rationale: all of them derive from already modelled fields.
- **D28 — Database in a folder chosen by the user (`consumed.db`).** Rationale: preserves the vault
  concept and makes backup and migration trivial.
- **D29 — Search by title, author, publisher or director, without accents and without case, instant.**
  Rationale: covers most cases without extra indexing.

**Verified facts (npm registry)**

- Angular 22.2.5 requires Node `^22.22.3 || ^24.15.0 || >=26` → use **Node 24 LTS**.
- Angular 22 (`@angular/build` 22.2.6) requires TypeScript `>=6.0 <6.1` → **TypeScript 7.0.2 is
  incompatible**. Pin TS 6.0.x.
- Compatible Vitest: `^4.0.8 || ^5.0.0`.

**Deferred**

- **Home side panel:** no decision; the MVP must not reserve space nor invent content.

---

## Round 8 — Creating, quality and distribution

**Date:** 2026-11-10

**Questions**

1. Q: How to create/edit, since the Figma has no such screen — modal, dedicated route, fixed panel.
   A: **(a) modal dialog** opened by a "+" button.
2. Q: Testing strategy — Vitest+Playwright with a gate, unit only, no gate.
   A: **(a) Vitest + Playwright (Electron) + 80% gate.**
3. Q: Lint/format — ESLint Angular + Prettier, Biome, none.
   A: **(a) ESLint (Angular) + Prettier.**
4. Q: Packaging — electron-builder, electron-forge, none.
   A: **(a) electron-builder.**
5. Q: CI — GitHub Actions, GitLab, none.
   A: **(a) GitHub Actions.** The user created the repository on GitHub and linked it.
6. Q: Distribution target — Linux, Linux+Windows, all three.
   A: **(a) Linux (AppImage + deb).**

**Decisions**

- **D30 — Creating and editing in a modal dialog.**
- **D31 — Vitest + Playwright (Electron) + 80% line and branch gate.**
- **D32 — ESLint (Angular) + Prettier.**
- **D33 — `electron-builder` for installers.**
- **D34 — CI on GitHub Actions**; remote verified in `.git/config`:
  `git@github.com:georgejrdev/Consumed.git`.
- **D35 — Linux distribution only** (AppImage + `.deb`) in the MVP.

**Verified facts**

- `remote.origin.url = git@github.com:georgejrdev/Consumed.git` (read from `.git/config`).

**Closing the frontier**

With D30–D35, no product decision remains open. Only items explicitly deferred by the user remain as
open questions (Home side panel, page measurement, reconsumption, mobile app) and one technical choice
that does not change behaviour (SQLite driver).

---

## Round 9 — Confirmation

**Date:** 2026-11-10

**Question**

1. Q: Is the SPEC approved as it stands?
   A: **(a) Yes, approved.**

**Decision**

- **SPEC approval.** `docs/spec/SPEC.md` marked as `Status: approved`. It is the source of truth for
  scope and acceptance; this log explains the why of each decision.

**Caveats recorded at approval**

- Playwright + Electron E2E is supported, but Playwright itself marks the support as experimental.
  Declared fallback: test the renderer in the browser with a mocked IPC and cover the database with an
  integration test, should the Electron E2E prove unstable.
- Four items stayed out of the MVP by conscious decision: Home side panel, page measurement by
  apportioning, reconsumption policy and mobile app.

**Closure**

- Decision frontier: empty, except for the items deferred above.
- Nothing outside `docs/spec/` was created or modified.

---
## Round 10 — corrections observed in use (2026-11-10)

**Context**

Five problems were observed after the first working version: redundancy between "Lido em" and the
reading start/end; names repeating without suggestions; a book cover that did not load; notes outside
the block planned in the design; and the absence of a reading state with visual feedback on the cover.

**Decisions**

- **D36 — The book consumption date is derived.** `ItemInput.consumed_on` becomes optional for a book;
  the main process uses `finished_on`, else `started_on`, else the current date. On edit, the date
  already stored is preserved when the form does not send another. The column stays NOT NULL. The book
  detail shows only start and end; the film detail shows "Assistido em". That removes the redundancy
  without losing the date used for ordering and statistics.
- **D37 — Repeatable names become lists with suggestions.** `author`, `screenplay_by`, `produced_by`
  and `distributed_by` are `string[]` (JSON in TEXT, with legacy reading of plain text/`;`).
  `publisher`, `director` and `language` stay single-valued. The UI suggests values already used,
  filtered by type, and accepts a new value. Lists only where repetition is real.
- **D38 — Book state and consumption rule.** `reading_status` (`nao_lido`, `lendo`, `lido`) with
  default `lido`; old databases get the column and a `lido` backfill. The cover reflects the state
  (grayscale, reduced saturation, full colour) in the card and in the detail. Only `lido` counts as
  consumed: Home and Statistics use `onlyConsumed`. "Lendo" and "não lido" remain visible in the Books
  grid.
- **D39 — Notes in their own block.** Cover and information stay side by side in a `.main` wrapper;
  `notes` occupies a full-width block below that row, with `--surface` and a 2px border, as in the
  design.
- **D40 — Cover through a fixed host.** `media:///file` was normalised by Chromium to host = file name,
  returning 404. The URL becomes `media://vault/<file>`; the handler requires `hostname === 'vault'`,
  confines the path to `<vault>/imagens/` and revalidates with `realpath` so as not to follow symlinks
  outwards. The scheme is registered with `standard`, `secure`, `supportFetchAPI` and `stream`;
  `corsEnabled` was not needed, because the renderer uses `<img>` and not `fetch`.

**Resulting adjustments**

- `.deb` left the packaging scope (the target is AppImage); `npm run make` becomes an alias of
  `npm run package`.
- Boot now propagates the read-only vault error through `vault:current` (AC-4).
- CSP added in `apps/web/src/index.html`.

## Round 11 — saved vault missing (2026-11-10)

**Context**

The AppImage opened on Home even after the vault folder was deleted. At boot, `isUsableVault` called
`ensureVault`, which recreated the folder and an empty `consumed.db`; the saved path then looked valid
again and the welcome screen never appeared.

**Decision**

- **D41 — Boot does not create a vault.** `isUsableVault` no longer has a side effect. Boot requires an
  existing folder with `consumed.db` (`vaultExists`) and, if the validation fails, keeps `vault.json`,
  recreates nothing and returns an error through `vault:current`, leading to the welcome screen with
  the message "A pasta do cofre salva não existe mais". Creation remains only on the explicit folder
  choice (`vault:choose`) and on the `CONSUMED_VAULT_DIR` override.

## Round 12 — version, migrations and BC years (2026-11-11)

**Context**

Real use of the app revealed three needs: recording works published before Christ (the `year` field
only accepted a positive integer), evolving the SQLite schema without risk of data loss, and warning
when a vault is opened by a different version of the application. In the same round, the detail rating
gained colour by band and the scrollbar was adjusted to the dark theme.

**Decisions**

- **D42 — BC year as a negative integer.** `year` accepts any integer other than zero; `-44`
  represents 44 BC and `0` is invalid. The UI formats the value as `44 a.C.` in the card and in the
  detail and shows the hint `-44 = 44 a.C.` in the form. The negative sign preserves numeric ordering
  and avoids an extra field (such as `year_era`), keeping the current model and queries.
- **D43 — Rating coloured by band.** The rating block classifies `0–2` as red, `3–5` orange, `6–8`
  yellow (dark text) and `9–10` green. With no rating, the block uses `--surface` and `--text-muted`.
  The colour is derived only from `rating`, with no new persisted data.
- **D44 — App version in the vault.** The file `<vault>/.consumed-meta.json` stores `last_app_version`
  and `last_opened_at`. The comparison is semver (numeric, with pre-release), not lexicographic. Boot
  writes the current version and returns `appVersion`, `previousAppVersion` and `versionChange`; the UI
  shows a dismissible banner recommending a backup on upgrade and an update on downgrade. The write
  also happens after creating, editing, deleting and importing an image, to reflect the last version
  that touched the vault.
- **D45 — Versioned migrations with backup.** The schema uses `PRAGMA user_version` and an append-only
  list in `apps/desktop/src/db/migrations.ts`. Before migrating, the app checkpoints the WAL and copies
  the database to `<vault>/backups/`, keeping the 3 most recent files. The migrations run in a
  transaction, followed by `quick_check`; a `user_version` higher than supported throws
  `SchemaTooNewError` and blocks opening. Migration 1 adds `reading_status` and backfills `lido` only
  when the column does not exist, which makes it idempotent for old vaults without versioning.

**Resulting adjustments**

- The `--rating` token was replaced by the band variables (`--rating-low`, `--rating-medium`,
  `--rating-high`, `--rating-top`) and `--scrollbar-thumb`; the scrollbar uses a transparent track and a
  6px thumb.
- The year left the detail `h1` and became a metadata line.
- The app version was raised to `0.1.0` in `package.json`, `apps/desktop/package.json` and the
  lockfile.
- The suite now covers negative years in the contract, in formatting, in the form, in the card, in the
  detail and in E2E, plus upgrade/downgrade, backup and future-schema blocking.

**Verification**

- `npm run build`, `npm test` (205 tests), `npm run lint`, `npm run format:check` and `npm run e2e` (5
  tests) green.
- Pending: manual validation of the `0.1.0` AppImage after `npm run package`.

## Round 13 — language, detail actions, profile images and README (2026-11-11)

**Context**

Four adjustments requested after real use: residual English in the interface, detail buttons that
interrupt the reading, decorative banner and profile photo without upload, and a README only in
Portuguese. Before asking, the code was verified.

**Inventory verified in the code**

- `apps/web/src/app/app.html`: navbar with `HOME`, `FILMS`, `BOOKS`, `STATISTICS`; `.profile` with a
  250px banner and a 120px circle marked as `aria-hidden` and without persistence. The rest of the
  screens is already in pt-BR.
- `apps/web/src/app/app.spec.ts`: two tests pin the English navbar labels.
- `apps/web/src/app/pages/detail/detail.html`: `.actions` (`Voltar`, `Editar`, `Excluir`) inside
  `.info`, right after the rating, before the `.notes` block (AC-33/D39).
- `apps/desktop/src/main.ts`: `items:importImage` copies supported files to `<vault>/imagens/` with a
  UUID name; `media://vault/` already confines reading to `<vault>/imagens/` and rejects symlinks
  pointing outwards.
- `apps/desktop/src/db/migrations.ts`: append-only list with `PRAGMA user_version`, backup before
  migrating and `quick_check`; `LATEST_SCHEMA_VERSION` is derived from the list.
- `apps/web/src/index.html`: `lang="pt-BR"` already correct.
- `docs/design/UI.md`: describes the banner as decorative and the navbar in English — it has to be
  updated in the implementation.

**Questions**

1. Q: How far does "everything in pt-BR" go — navbar + full sweep, navbar only, or a mixed box?
   A: **Navbar + full sweep.** Translate to `INÍCIO / FILMES / LIVROS / ESTATÍSTICAS` and review every
   visible string, keeping uppercase where the design requires it. Updating the navbar test is
   intentional.
2. Q: Which detail buttons move below the notes?
   A: **Voltar, Editar and Excluir together.** The whole line moves; with no notes, it appears right
   after the cover+information row.
3. Q: Where to store the banner and profile photo — vault + settings table, vault with fixed names, or
   `userData`?
   A: **In the vault + settings table.** Files in `<vault>/imagens/`, paths in a new `setting` table
   created by migration 2.
4. Q: How to replace and remove the images?
   A: **Click opens the picker + remove on the hover/focus overlay.** No cropping; display with
   `object-fit: cover`.
5. Q: Formats and size limit?
   A: **The same as the cover (png, jpg, jpeg, webp, gif), 10 MB limit.**
6. Q: Which README is the main one?
   A: **`README.md` in pt-BR + `README.en.md`**, with `Português | English` links at the top of both.

**Decisions**

- **D46 — Navbar and every visible text in pt-BR.** Labels `INÍCIO`, `FILMES`, `LIVROS`,
  `ESTATÍSTICAS`, keeping uppercase (design) and English routes (`/home`, `/films`, `/books`,
  `/statistics`). Rationale: navigation was the last English residue; the product language was already
  pt-BR since D10.
- **D47 — Detail actions below the notes, including `Voltar`.** The `.actions` line moves to after the
  `.notes` block. Rationale: metadata and rating form a reading block; buttons in the middle of it
  interrupt the reading and create two action lines.
- **D48 — Banner and photo in the vault, with paths in the `setting` table (migration 2).** Files in
  `<vault>/imagens/`; keys `profile_banner_image` and `profile_avatar_image` with a relative path;
  reading through `media://vault/`. Rationale: preserves the self-contained vault (D26), enters the
  backup by copy and reuses the existing path confinement (D40). Discarded alternatives: fixed names in
  `<vault>/perfil/` (rigid for future settings) and `userData` (does not travel in the backup nor in a
  machine change).
- **D49 — Clicking the area opens the picker; remove reachable on the overlay; same formats as the
  cover and a 10 MB limit; no cropping.** Rationale: less visual noise than fixed buttons and
  keyboard-accessible; the limit avoids inflating the vault and the backup. Manual cropping stays
  deferred.
- **D50 — README in pt-BR as the entry point and in English as the secondary version.** `README.md` in
  pt-BR and `README.en.md` in English, with cross links and the same topics. Rationale: user and
  product are pt-BR; English serves those who arrive through GitHub.

**Resulting adjustments**

- Migration 2 enters the append-only migration list; existing vaults go through an automatic backup
  first (D45). New vaults are born with `user_version = 2`.
- The API exposed by the preload gains the `profile` namespace (`get`, `importImage(kind)`,
  `remove(kind)`), with `kind` restricted to `banner` and `avatar`; format and size validation in the
  main process.
- When replacing or removing, the previous file is deleted from the vault, as already happens with item
  covers.
- `docs/design/UI.md` no longer describes the banner as decorative nor the navbar in English.
- The E2E now verifies the navbar in pt-BR; the order test in the detail verifies `.notes` before
  `.actions`.
- `app.spec.ts` is updated due to an intentional behaviour change, not to "make a legacy test pass".

**Deferred**

- Manual crop/reframe of banner and photo — the MVP uses `object-fit: cover`.
- Multiple profiles or users — out of scope (D3).

**Assumptions**

- Banner and photo belong to the vault, not to items: changing vaults changes the images. Validate in
  the implementation and in the vault-switching tests.

## Round 14 — image optimisation (resizing and WebP) (2026-11-11)

**Context**

After closing Round 13, the user raised the accumulation of images in the vault: the import copies the
file byte by byte, so a 6 MB 4K poster is stored whole to be displayed at 350×518. User proposal:
resize every incoming image to a standard size and convert it automatically to WebP. Before answering,
the image path was verified in the code.

**Inventory verified in the code**

- `apps/desktop/src/main.ts`, `items:importImage`: validates the extension and copies with
  `${randomUUID()}${extname(source)}` — no transformation, the original size is preserved.
- `apps/desktop/src/profile-images.ts`: same behaviour for banner and avatar, with format validation
  and a 10 MB limit.
- `apps/desktop/src/main.ts`, `handleMediaRequest`: `MEDIA_MIME_TYPES` already maps `.webp` to
  `image/webp`, serving through `media://vault/`; nothing needs to change to serve WebP.
- `apps/web/src/app/pages/detail/detail.scss`: cover displayed at 350×518;
  `apps/web/src/app/app.scss`: banner 250 px tall in a 1140 px column and a 120×120 avatar.
- `apps/web/src/app/core/format.ts`: `mediaUrl` strips the `imagens/` prefix and is extension-agnostic,
  so changing the output extension does not affect the renderer.
- `apps/desktop/package.json`: runtime dependencies are `@consumed/contract` and `better-sqlite3`;
  `build.asarUnpack` already unpacks `**/node_modules/better-sqlite3/**`.
- npm (queried in Nov/2026): `sharp` 0.35.5 (N-API, Node ≥20.9, `@img/sharp-linux-*` binaries),
  `@napi-rs/image` 1.16.0, `jimp` 1.6.1 — `jimp` 1.x has no WebP output plugin.

**Questions**

1. Q: Which images does the optimisation apply to?
   A: **Profile and covers.** All three go through the same pipeline; covers are the biggest offender.
2. Q: How to convert to WebP?
   A: **`sharp` 0.35.5.** A native dependency with a prebuilt binary and decode of the five accepted
   formats.
3. Q: What to do with the images already stored?
   A: **Do not touch them now.** Only new imports are optimised.

**Decisions**

- **D51 — Optimise profile and covers with a single pipeline.** Rationale: the cover is the biggest
  offender (a 4K poster stored to display 350×518) and both write points in `<vault>/imagens/` are
  already unique, so widening the scope costs little. Discarded alternative: limiting the optimisation
  to the profile, which would leave the main volume untreated.
- **D52 — Maximum box of 2× the displayed size (cover 700×1036, banner 2280×500, photo 240×240),
  without upscaling, without cropping, preserving the aspect ratio.** Rationale: 2× keeps sharpness on
  retina screens; "fit inside" avoids automatic cropping and keeps coherence with D49 (no cropping);
  the numbers derive from the already approved UI, not from an invented standard.
- **D53 — Output always WebP (quality 80), EXIF orientation applied and other metadata discarded; GIF
  becomes the first frame.** Rationale: WebP is 30% to 50% smaller than JPEG/PNG at the same size;
  discarding metadata shrinks the file and avoids carrying GPS into the vault. Losing animation is
  acceptable for cover and profile. Discarded alternative: keeping the original extension and only
  resizing, which would preserve GIF animation but leave the vault larger.
- **D54 — `sharp` 0.35.5 as a runtime dependency of the desktop app, with the native binary outside
  the `asar`.** Rationale: N-API is stable across Electron versions, a prebuilt binary exists for
  linux-x64/arm64 and the decode covers PNG, JPEG, WebP and GIF. Discarded alternatives: `jimp` 1.x
  does not write WebP; a canvas in a hidden window needs no dependency, but creates a window, extra IPC
  and more custom code; `@napi-rs/image` is less mature on GIF and EXIF.
- **D55 — Images already stored are not migrated in this round.** Rationale: re-encoding on open is a
  destructive operation on user data, with only retrospective gain and risk of partial failure. New
  imports are born optimised; re-optimisation can become an explicit command later.

**Resulting adjustments**

- The 10 MB guard and the input format list stay the same: the conversion happens after validation and
  before writing (D49 remains valid for what enters).
- Writing becomes always `.webp`; `MEDIA_MIME_TYPES` already covers the extension, `mediaUrl` is
  agnostic and `setting` stores the relative path as before.
- Conversion happens in memory/a temporary file before writing: if decoding fails, nothing enters
  `<vault>/imagens/` and no key is written.
- `apps/desktop/package.json` gains `sharp` in `dependencies` and it enters `asarUnpack` alongside
  `better-sqlite3`; `npm run package` needs to be revalidated (new AC-59).
- `README.md` and `README.en.md` now say that images are optimised and stored as WebP, with the maximum
  boxes; `docs/design/UI.md` does not change in these numbers.
- New tests need to read the dimensions of the generated file, not only its existence.

**Deferred**

- Re-encoding images already in the vault — D55; it stays as a future explicit command.
- Manual image cropping — still deferred since Round 13.
- Formats beyond PNG/JPEG/WebP/GIF on input (HEIC, AVIF) — not requested; `sharp` would make it cheap,
  but it widens the promise without demand.

**Assumptions**

- `sharp` distributes a prebuilt binary for the published target (linux-x64 in the AppImage) and does
  not require `electron-rebuild`, being N-API; validate with `npm run package` and a manual test in the
  installed app.
- The loss of animation in GIF does not affect any current use case (covers and profile are static).

---

## Round 15 — Compliance with the `.ai-instructions` pack (v2.0.0)

**Date:** 2026-12-01

The user replaced `.ia-instructions/` (old name, referenced in Rounds 0–14) with the
`.ai-instructions/` v2.0.0 pack and asked for a full sweep of the repository so that every rule is
met. Files prefixed with `old_` are the old material: the content must be reused and the file deleted
at the end of the process.

**Scope of this round:** the pack rules that are not yet reflected in the repository. It is not a
product review; no product requirement changes.

### Verified inventory (before any question)

| Pack document | Requirement | State found |
| --- | --- | --- |
| `core/licensing.md` | `LICENSE` at the root, a literal copy of `core/LICENSE.md`; License section in the README and in both `human_guide`; SPDX in the manifest | **Missing.** There is no `LICENSE`; no `package.json` declares a license |
| `core/documentation.md` | One `README.md` at the root, in English, switcher on line 1; `docs/human_guide/{en,pt-BR}/` mirrored; `docs/design/DESIGN.md` with `## Figma` + `## Decisions`; `docs/spec` in English | `old_README.md` (pt-BR) + `old_README.en.md`; no `human_guide`; `docs/design/UI.md` (pt-BR, without a decisions section); `docs/spec` in pt-BR |
| `core/environment.md` | `.env` in `.gitignore`; `.env.example` in sync with the keys read | `.gitignore` without `.env`/`.env.*`; no `.env.example`; the code reads `CONSUMED_VAULT_DIR` and `CONSUMED_RENDERER_DIR` |
| `core/ci-cd.md` | `ci.yml` (PR + push on `main`) and `release.yml` (`v*` tags); gate with lint, format check, type check, tests with coverage and build | `.github/workflows/` **empty**; no pipeline |
| `core/design.md` | Early return, mandatory DI, `ComplexType` instead of primitives | Code mostly compliant on early return; `main.ts` uses global mutable state (`currentVaultPath`, `currentRepository`); no TypeScript language module installed (`Installed modules: none`) |
| `core/written-tests.md` | Triple coverage, ≥80% on new code, local suite | Already compliant: 80% thresholds on `statements`, `branches`, `functions` and `lines` in both `vitest.config.mts` |
| `core/commits-and-branches.md` | Conventional Commits in English, branch per type | Already compliant; no change needed |
| `core/change-control.md` | Explicit approval to edit an existing test and to change the contract | This round changes no existing test |

**Additional findings outside the pack documents**

- `apps/web/README.md` is the Angular CLI boilerplate README and documents commands the project does
  not have (`ng serve`, `ng e2e`). It contradicts `core/documentation.md` ("document the command that
  exists").
- `docs/spec/SPEC.md` §9 and the text of Rounds 0–14 cite `.ia-instructions/`, the retired name.
- `docs/design/UI.md` keeps the Figma link in running text, outside the required table format (`Name`,
  `Link`, `Scope`, `Status`).
- The root `package.json` and the three workspaces do not declare `license`.

### Questions

1. Q: The rule requires a single README at the root, in English, starting with the switcher. That
   replaces D50/R15/AC-50 (today `README.md` in pt-BR as the entry point + `README.en.md`). Do you
   approve the contract change?
   A: **Approved** — `README.md` in English with the switcher; the full content migrates to
   `docs/human_guide/{en,pt-BR}/`; `old_README.md` and `old_README.en.md` deleted at the end.
2. Q: The language policy requires `docs/spec` in English. Translate `SPEC.md` and `Kickoff.md`?
   A: **Translate both**, keeping D-IDs, AC-IDs and the history intact.
3. Q: The pack defines AGPL-3.0-or-later as the default license. Add `LICENSE` and the `license` field
   in the manifests?
   A: **Approved** — `LICENSE` at the root (literal copy of the template), `"license":
   "AGPL-3.0-or-later"` in the root manifest and in the three workspaces, License section in the README
   and in both `human_guide`.
4. Q: There is no workflow at all. Create `ci.yml` + `release.yml`? The job names become required checks
   in the branch protection.
   A: **Approved** — jobs `Lint`, `Format`, `Type check`, `Test`, `Build` and `E2E` in `ci.yml`;
   `release.yml` with tag validation against the manifest and AppImage publication.
5. Q: The `ComplexType` and DI rules require a TypeScript language module that is not installed. The
   code violates DI in `main.ts`. How to handle it?
   A: **Document the deviations in `DESIGN.md`** as `D-xx` decisions, without refactoring code and
   without touching an existing test.

### Decisions

- **D56 — D50 is superseded: a single `README.md` at the root, in English, with the switcher on line 1;
  the full content lives in `docs/human_guide/{en,pt-BR}/`.** Rationale: the pack makes the root
  monolingual in English and localisation the guide's responsibility; keeping two READMEs at the root
  violates the rule and creates two sources of truth. Discarded alternative: keeping `README.md` in
  pt-BR + `README.en.md` and recording the violation, which would perpetuate the divergence between the
  two copies.
- **D57 — `docs/spec` is now written in English.** Rationale: `core/documentation.md` lists `docs/spec`
  among the developer-facing documents, which are in English; `pt-BR` is restricted to the `pt-BR` side
  of `human_guide`. `SPEC.md` and `Kickoff.md` are translated preserving D-IDs, AC-IDs and the history
  of Rounds 0–15. Discarded alternative: translating only `SPEC.md`, which would leave the log in
  another language and break cross reading.
- **D58 — `docs/design/UI.md` is absorbed by `docs/design/DESIGN.md`.** The file now has exactly two
  top-level sections, `## Figma` (table `Name`, `Link`, `Scope`, `Status` with the project link) and
  `## Decisions` (`D-01`…), and the visual reference (tokens, grid, screens, form) becomes a subsection
  of `## Figma`. Rationale: the pack requires `DESIGN.md` as the single design log and forbids another
  subdirectory in `docs/` without an explicit request; `UI.md` ceases to exist. Discarded alternative:
  keeping `UI.md` next to `DESIGN.md`, which would duplicate the visual source of truth.
- **D59 — Project license: AGPL-3.0-or-later.** `LICENSE` at the root is a byte-for-byte copy of
  `.ai-instructions/core/LICENSE.md`; the `license` field is declared in the root `package.json` and in
  the three workspaces; the License section appears in the English README and in both `human_guide`,
  with the link to `LICENSE` unchanged. Rationale: it is the pack's default license and the project is
  personal and distributed as a binary; declaring it in the manifest avoids divergence between file and
  metadata. Discarded alternative: staying without a license, which leaves the AppImage without terms
  of use.
- **D60 — Pipeline: `ci.yml` and `release.yml`.** `ci.yml` runs on `pull_request` and on `push` to
  `main`, with `permissions: contents: read`, `concurrency` with `cancel-in-progress: true`,
  `timeout-minutes` per job, `npm ci` with a frozen lockfile and, in this order, `Lint`, `Format`,
  `Type check`, `Test` (with coverage), `Build` and `E2E` (Electron under `xvfb-run`). `release.yml`
  runs only on `v*` tags, validates the tag against the root `package.json` version, receives
  `contents: write` only in the publish job and uploads the AppImage with `if-no-files-found: error`.
  Rationale: `core/ci-cd.md` requires the PR gate, release only from a tag and minimal permissions;
  today there is no pipeline at all. Discarded alternative: a single workflow that validates and
  publishes, which mixes triggers and permissions.
- **D61 — Design deviations recorded, not refactored in this round.** `main.ts` keeps the vault state in
  module scope (`currentVaultPath`, `currentVaultInfo`, `currentRepository`, `bootVaultError`) instead
  of injecting a service through the constructor, and `ItemInput` carries `title`, `year`, `rating` and
  `consumed_on` as primitives validated in `validateItemInput` instead of complex types. Both enter
  `DESIGN.md` as decisions with context, rationale and alternatives. Rationale: the `ComplexType`
  contract is defined by the language module, which is not installed (`Installed modules: none`), so
  implementing it now would mean inventing the interface; extracting a vault service changes the `main`
  process boundary and would require editing existing tests, which `core/change-control.md` requires
  approving separately. Discarded alternative: refactoring `main.ts` together with the documentation
  compliance, which would mix a risky `refactor:` with a low-risk `docs:`/`ci:`.
- **D62 — `.env.example` declares only the keys the code reads, without real values.**
  `CONSUMED_VAULT_DIR` and `CONSUMED_RENDERER_DIR` enter with a placeholder; `.gitignore` now covers
  `.env` and `.env.*`, except `.env.example`. Rationale: `core/environment.md` requires the example and
  the code to stay in sync and `.env` to never be versioned. Discarded alternative: not documenting the
  variables, which would leave the example empty and the key hidden.

### Resulting adjustments

- `R15` and `AC-50` no longer require `README.md` + `README.en.md` and now require the single English
  README plus the `docs/human_guide/{en,pt-BR}/` pair with file parity.
- `SPEC.md` §9 swaps `.ia-instructions/` for `.ai-instructions/` and now cites the license, the `docs/`
  structure and the pipeline as process constraints.
- `apps/web/README.md` is removed: it is Angular CLI boilerplate and documents commands that do not
  exist.
- The root `package.json` gains the `typecheck` script, so that CI calls the project script instead of
  repeating the `tsc` command inside the workflow (`core/ci-cd.md`).
- No existing test is edited in this round.

### Deferred

- Translation of `SPEC.md` and `Kickoff.md` to English (D57): approved, executed in the same change set
  as the compliance so as not to leave the repository with half the documents in each language.
- `ComplexType` and dependency injection in the `main` process (D61): resumed when the TypeScript
  language module is installed, with separate approval for the affected tests.
- `docs/human_guide/assets/` folder: only created when a shared image or diagram exists; creating it
  empty would violate "nothing empty" in `core/documentation.md`.

### Assumptions

- The remote is `georgejrdev/Consumed` and the integration branch is `main`; the D60 job names become
  required checks in the branch protection, configured outside the repository.
- `xvfb-run` exists in the GitHub Actions `ubuntu-latest` images for the Electron E2E; validate on the
  first workflow run.
- The `LICENSE` copy is byte for byte; any divergence from `.ai-instructions/core/LICENSE.md` is a
  defect, not a choice.

### Execution pending (block found)

The `spec` agent session had write permission **only** in `docs/spec/`. Every attempt to write
`LICENSE`, `README.md`, `.gitignore`, `.github/workflows/*`, `docs/human_guide/*`,
`docs/design/DESIGN.md` or any `package.json` was refused by the environment. The decisions above are
approved and recorded, but the execution had to be done by an agent with write access to the
repository (`build`), starting from this section and from §14 of `SPEC.md`.

**Resolved:** the execution was carried out in this same change set by an agent with repository write
access; this note is kept as a record of the block found during the spec round.

---

## Round 16A — Header layout and detail metadata (2026-12-01)

**Context**

Post-use review raised five points: (1) profile photo position/size, (2) banner/photo covering the
navbar, (3) statistics mixing films and books as "items", (4) film type/genre missing at creation,
(5) direction accepting only one name. During the round the user added a sixth point: move the
consumption/reading dates away from the rating block and into the metadata block. This sub-round
covers points 1, 2 and 6; points 3–5 are Round 16B/16C.

**Verified inventory (before questions)**

- Figma `Header` frame (`1:21`, 1440×386): topbar `1:22` at y=0 h=72; banner `1:32` at y=72 h=250;
  navbar `1:25` at y=322 h=64; photo `1:34` ellipse x=222 y=228 150×150; `HOME` text x=404.
  Therefore: photo left = 72px from the banner left (150), photo bottom = 378, navbar bottom = 386
  (8px gap), first nav item = 32px right of the photo (404 − 372), label gaps = 64px.
- `apps/web/src/app/app.scss`: `.navbar { margin: -32px auto 0; }`; `.avatar-slot` 120×120 at
  `top: 50%; left: 48px` with `translateY(-50%)`; `.banner-target` and `.avatar-slot` have z-index
  1 and 2, above the non-positioned navbar. The negative margin makes the banner overlap the
  navbar and the z-index makes the banner/photo cover it.
- `apps/web/src/app/app.html`: the avatar is inside `.profile-banner`; the navbar is a separate
  sibling after `.profile`.
- `apps/web/src/app/pages/detail/detail.html`: `.dates` is inside `.rating-row`, next to the
  rating; `detail.ts` `metaRows` excludes the dates.
- `apps/web/src/app/app.spec.ts` pins the navigation labels but has no geometry assertion;
  `detail.spec.ts` checks the metadata text and order.

**Questions and answers**

1. Q: Header structure: stack topbar 72 + banner 250 + navbar 64 without overlap, or keep the
   navbar over the banner and only fix the z-index?
   A: **Accepted recommendation** — stack without overlap, as in the Figma.
2. Q: Photo size: 150×150 (Figma) or keep 120×120?
   A: **Accepted recommendation** — 150×150.
3. Q: Photo horizontal position: 72px from the banner left (Figma) or keep 48px?
   A: **Accepted recommendation** — 72px.
4. Q: Photo vertical anchor: bottom 8px above the navbar bottom (Figma) or 16px?
   A: **Accepted recommendation** — 8px.
5. Q: Stacking: photo above banner and navbar, banner target confined to the banner?
   A: **Accepted recommendation** — yes.
6. Q: Nav offset: Figma puts the first item 32px right of the photo; the message said "32px to the
   left of the photo". Which one?
   A: **Accepted recommendation** — follow the Figma: 32px to the right of the photo.
7. Q: Nav spacing: 64px between labels (Figma) or keep 48px?
   A: **Accepted recommendation** — 64px.
8. Q: Avatar remove button: keep `bottom: -12px` (would cover the navbar) or move inside the photo?
   A: **Accepted recommendation** — inside the photo, top-right, same hover/focus behaviour.
9. Q: Responsive below 1140px: reduce photo/gap/font or keep fixed and allow scroll/wrap?
   A: **Accepted recommendation** — reduce to photo 120×120, gap 24px, font 20px; no horizontal
   scroll.
10. Q: Where do the dates go: metadata block, or stay next to the rating?
    A: **Accepted recommendation** — metadata block, with the same labels and omitted when empty;
    the rating row keeps only the rating.
11. Q: Order of the date rows: after `Ano:` or at the end of the metadata list?
    A: **At the end** — "No fim mesmo, não precisa ficar perto do ano não, foi só exemplo."

**Decisions**

- **D63 — Header layout follows the Figma geometry.** Topbar 72px, banner 250px and navbar 64px
  stacked without overlap; profile photo 150×150 at 72px from the content left, bottom 8px above the
  navbar bottom, rendered above banner and navbar; first nav item 32px right of the photo; 64px
  between labels. Below 1140px: photo 120×120, gap 24px, font 20px, no horizontal scroll.
  Rationale: the Figma `Header` frame is the visual source; its coordinates (navbar at 322, photo
  at 222/228, `HOME` at 404) explain every requested number. The current `margin-top: -32px`,
  120px photo and `top: 50%` are the cause of the photo being entirely inside the banner and of the
  banner/photo covering the navbar. Discarded alternatives: keeping the overlap and only raising
  the navbar's z-index (the photo would still not straddle both), and 16px for the photo bottom
  (deviates from the Figma's 8px).
- **D64 — Detail dates move to the end of the metadata block.** `Assistido em:` (film) and
  `Início da leitura:` / `Fim da leitura:` (book) become the last rows of the metadata block, after
  `Idioma:` / `ISBN:`. The rating row contains only the rating. Empty dates are omitted.
  Rationale: the rating block is about quality; dates are metadata like year, duration and
  publisher. The user asked to move them next to the other metadata and explicitly chose the end of
  the list, not next to `Ano:`. Discarded alternative: placing them right after `Ano:`, which was
  the initial recommendation but not what the user wanted.

**Resulting adjustments**

- `apps/web/src/app/app.html` / `app.scss`: header structure and geometry; remove the negative
  navbar margin, resize the photo to 150×150, anchor it to the banner/navbar boundary, and offset
  the nav items by the photo width + 32px. The banner click target stays inside the banner.
- `apps/web/src/app/pages/detail/detail.ts` / `detail.html`: dates become `MetaRow` entries at the
  end of `metaRows`; remove `.dates` from `.rating-row`; keep the existing labels and date format.
- `docs/design/DESIGN.md` (layout grid and detail sections) and
  `docs/human_guide/{en,pt-BR}/usage.md` must be updated in the same change set as the code.
- New tests: header geometry and click-through (AC-70 to AC-74) and detail date order (AC-75).
  Existing tests are updated intentionally where the layout/order changes; this Round 16 approval
  satisfies the change-control rule.

**Deferred**

- Nothing from 16A. Points 3–5 are scheduled as Round 16B (genre and multiple directors) and
  Round 16C (statistics split).

**Assumptions**

- The Figma `Header` frame remains the visual source of truth for the 1440px layout; the responsive
  reduction below 1140px is a project rule, not a Figma measurement.
- The 8px gap is exact; geometry assertions use a 1px tolerance for CSS subpixel rounding.

---

## Round 16B — Film genre and multiple directors (2026-12-01)

**Context**

Points 4 and 5 of the post-use review: film type/genre was missing from the creation form, and the
direction field accepted only one name. The user asked for a selectable film type (musical,
documentary, etc.) and for direction to accept more than one selection.

**Verified inventory (before questions)**

- `packages/contract/src/index.ts`: `Item` and `ItemInput` have `director?: string`; there is no
  `genre` field. `validateItemInput` reads `director` with `readOptionalString`.
- `apps/desktop/src/db/schema.ts`: `director TEXT`; no `genre` column. `migrations.ts` has versions
  1 and 2; `LATEST_SCHEMA_VERSION` is derived from the list.
- `apps/desktop/src/db/repository.ts`: `director` is a single column, read with `toItem` as a
  string, and offered by `suggestions()` via `single((row) => row.director)`.
- `apps/web/src/app/components/item-form-dialog/item-form-dialog.html`: `Direção` is an `<input>`
  with a datalist; `Autor`, `Roteiro`, `Produção` and `Distribuição` already use `app-tag-field`.
- `apps/web/src/app/pages/detail/detail.ts`: `pushText('Direção:', item.director)`; the list fields
  use `pushList(...).join(', ')`.
- `apps/web/src/app/core/statistics.ts` and `statistics.html`: no genre/director metric yet.
- Existing tests assert `director` as a string (`repository.test.ts`, `detail.spec.ts`,
  `item-form-dialog.spec.ts`), so the contract change is an intentional test update.

**Questions and answers**

1. Q: Field name and label: `genre` / `Gênero`, or `film_type` / `Tipo de filme`?
   A: **Accepted recommendation** — `genre` / `Gênero`; `type` already means film/book.
2. Q: Selection model: fixed `<select>` + `Outro` free text, free text with suggestions, or fixed
   list without `Outro`?
   A: **Accepted recommendation** — fixed `<select>` + `Outro` free text.
3. Q: Initial list: the 20 genres proposed (Ação…Faroeste)?
   A: **Accepted recommendation** — the 20-item list plus `Outro`.
4. Q: Required or optional?
   A: **Accepted recommendation** — optional.
5. Q: Single or multiple genres per film?
   A: **Accepted recommendation** — single.
6. Q: Placement: form before `Direção`; detail after `Ano:`?
   A: **Accepted recommendation** — yes.
7. Q: Migration: schema v3 with nullable `genre`, backup, new vaults at v3?
   A: **Accepted recommendation** — yes.
8. Q: Search: include genre in the haystack?
   A: **Accepted recommendation** — yes.
9. Q: Director contract/database: `string[]`, JSON in the existing TEXT column, legacy plain text as
   a one-item list, no destructive rewrite, existing tests updated intentionally?
   A: **Accepted recommendation** — yes.
10. Q: Director UI: use the existing `app-tag-field` with suggestions and label `Direção`?
    A: **Accepted recommendation** — yes.
11. Q: Detail/search: `Direção: A, B` and search matching any director?
    A: **Accepted recommendation** — yes.

**Decisions**

- **D65 — Film genre is an optional single value in `genre`, chosen from a fixed list plus
  `Outro`.** List: Ação, Animação, Aventura, Biografia, Comédia, Crime, Documentário, Drama,
  Família, Fantasia, Ficção científica, Guerra, História, Musical, Mistério, Policial, Romance,
  Suspense, Terror, Faroeste. Form before `Direção`; detail after `Ano:`; search includes the value.
  Rationale: the user asked for a selectable film type; a single optional value keeps the data clean
  for statistics and does not block existing films. `genre` avoids collision with `type`.
  Discarded alternatives: free text only (weak data for statistics), multiple genres (more UI and
  ambiguous "most watched" metric), required field (would force a value on existing films).
- **D66 — `director` becomes `string[]`.** JSON in the existing TEXT column; legacy plain text is
  read as a one-item list; the form uses `app-tag-field`; the detail joins with `, `; search
  matches any name. Rationale: multiple directors are real; the same list model already used by
  `author`, `screenplay_by`, `produced_by` and `distributed_by` keeps contract, UI and tests
  consistent. No destructive rewrite. Discarded alternatives: a second `co_director` column (rigid
  and incomplete), a separate join table (overkill for a personal app and a local SQLite database).
- **D67 — Schema v3 adds `genre`.** Migration 3 is append-only; existing vaults get an automatic
  backup and `quick_check`; new vaults are born at version 3. `director` keeps the TEXT column.
  Rationale: follows D45 and preserves every existing film; the director format change needs no
  column change. Discarded alternative: rewriting `director` values during migration (destructive,
  unnecessary because the parser handles legacy text).

**Resulting adjustments**

- `packages/contract`: `Item.genre?: string`, `ItemInput.genre?: string`,
  `Item.director?: string[]`, `ItemInput.director?: string[]`; `validateItemInput` validates
  `genre` as optional text and `director` with `readOptionalNameList`.
- `apps/desktop/src/db`: schema v3 with `genre`; migration 3; `repository.ts` serializes/parses
  `director` as a list, exposes `genre`, and includes both in search and suggestions.
- `apps/web`: form gains the `Gênero` select (with `Outro` text input) and the `Direção` tag field;
  detail shows `Gênero:` after `Ano:` and `Direção: A, B`; statistics may use genre/director in
  Round 16C.
- `docs/design/DESIGN.md` and `docs/human_guide/{en,pt-BR}/usage.md` must be updated in the same
  change set.
- Tests: new genre/migration/search/director-list tests (AC-76 to AC-82); existing tests that
  assert `director` as a string are updated intentionally (contract change approved in D66).

**Deferred**

- Statistics using genre/director ("Gênero mais assistido", "Direção mais frequente") — decided in
  Round 16C.
- A genre management screen or user-editable genre list — not requested; `Outro` covers the gap.

**Assumptions**

- The 20-item genre list is a starting point, not a closed enum; `Outro` is the escape hatch.
- Existing single-director values are plain text or already JSON; the parser handles both without a
  migration.
- The v2→v3 migration runs with the same backup/`quick_check` guarantees as migrations 1 and 2.

---

## Round 16C — Statistics split by type (2026-12-01)

**Context**

Point 3 of the post-use review: statistics mixed films and books under a single "Itens" count, a
mixed average rating and one chart. The user asked for the two media types to be "totally separate".
This round closes the statistics frontier; it also decides whether the new genre/director fields feed
a metric.

**Verified inventory (before questions)**

- `apps/web/src/app/core/statistics.ts`: `computeStatistics` returns `items` (all records grouped by
  month), `pages` (books only), `averageRating` (films **and** books together) and
  `mostReadPublisher` (books only). `availableYears` is derived from `consumed_on`.
- `apps/web/src/app/pages/statistics/statistics.html` / `statistics.ts`: one card row with
  "Itens", "Páginas", "Nota média", "Editora"; one monthly bar chart; one year selector;
  `api.list({ onlyConsumed: true })` already filters to all films and `lido` books.
- `apps/web/src/app/pages/statistics/statistics.spec.ts` and `core/statistics.spec.ts` assert the
  combined behaviour (one "Itens" card and a mixed average), so they are intentionally updated.
- `docs/human_guide/{en,pt-BR}/usage.md` describe the combined statistics screen.
- No genre/director metric exists; Round 16B added both fields and made `director` a list.

**Questions and answers**

1. Q: Screen structure: two independent sections, `FILMES` and `LIVROS`, each with its own cards and
   chart, sharing one year filter; no combined "Itens" card or chart?
   A: **Accepted recommendation** — yes.
2. Q: Film cards: (a) Filmes assistidos, Nota média, Gênero mais assistido, Direção mais frequente;
   (b) same with Tempo assistido instead of Direção; (c) only Filmes assistidos and Nota média?
   A: **Accepted recommendation** — (a).
3. Q: Book cards: keep the current four, renaming the first to "Livros lidos"?
   A: **Accepted recommendation** — yes: Livros lidos, Páginas lidas, Nota média, Editora mais lida.
4. Q: Charts: one bar chart per section instead of a single chart?
   A: **Accepted recommendation** — yes, two charts, each with its own `aria-label`.
5. Q: Period filter: one year selector applied to both sections, or one per section?
   A: **Accepted recommendation** — one selector for both.
6. Q: What counts as consumed: films = every film in the year; books = only `reading_status =
   'lido'` in the year?
   A: **Accepted recommendation** — yes.
7. Q: Average rating: two independent averages (films only and books only), 1 decimal, `—` when
   there is no rating?
   A: **Accepted recommendation** — yes.
8. Q: Chart metric: count per month in both charts, keeping "Páginas lidas" as a book card only?
   A: **Accepted recommendation** — yes.
9. Q: Empty states: per section ("Nenhum filme neste período." / "Nenhum livro neste período.") and
   the global "Nenhum dado registrado ainda." only when neither type has data?
   A: **Accepted recommendation** — yes.
10. Q: Labels: remove "Itens"; section titles `FILMES` and `LIVROS`; cards "Filmes assistidos" and
    "Livros lidos"?
    A: **Accepted recommendation** — yes.
11. Q: Where to compute: keep it in the renderer over `api.list({ onlyConsumed: true })`, or add a
    new SQL/IPC aggregate?
    A: **Accepted recommendation** — keep it in the renderer.

**Decisions**

- **D68 — Statistics split into two independent sections, `FILMES` and `LIVROS`.** Both share one
  year filter; each has its own cards, monthly chart and empty state; no combined "Itens" card or
  chart. Rationale: a combined count and a mixed average are exactly what conflates the two media
  types; a single filter keeps comparisons in the same period without extra UI. Discarded
  alternatives: one section per year filter (two periods to manage), and keeping a combined total as
  a summary card (reintroduces the confusion).
- **D69 — Per-type cards and charts.** Film: Filmes assistidos, Nota média, Gênero mais assistido,
  Direção mais frequente. Book: Livros lidos, Páginas lidas, Nota média, Editora mais lida. Films
  count every film; books count only `lido`. Ties resolve alphabetically; `—` when there is no data.
  Monthly charts count items per month (films/month and books/month). Computation stays in the
  renderer. Rationale: uses the genre/director fields added in Round 16B, keeps four cards per
  section and the existing book metrics; the renderer keeps the contract stable and the 5,000-item
  target. Discarded alternatives: "Tempo assistido" (runtime sum) as a film card (can be added
  later), pages per month for books (would break the visual comparison between sections), and a new
  IPC aggregate (premature for the current volume).

**Resulting adjustments**

- `apps/web/src/app/core/statistics.ts`: compute two independent result sets (films and books),
  each with count, average rating, monthly series and its own most-frequent value(s); remove the
  combined `items` and mixed `averageRating`.
- `apps/web/src/app/pages/statistics/statistics.html` / `statistics.ts`: two sections with their own
  cards, chart and empty state; one year selector; remove every "Itens" label.
- `apps/web/src/app/pages/statistics/statistics.spec.ts` and `core/statistics.spec.ts`: updated
  intentionally to assert the split, the per-type averages and the alphabetical tie-break.
- `docs/design/DESIGN.md` (statistics section) and `docs/human_guide/{en,pt-BR}/usage.md` must be
  updated in the same change set as the code.
- New acceptance criteria AC-83 to AC-89; R21–R22; R9 and AC-17–AC-21 marked superseded.

**Deferred**

- "Tempo assistido" (sum of `runtime_min`) as a film card — can be added later.
- Pages per month as a book chart — the chart stays count-based in both sections.
- A new SQL/IPC statistics aggregate — only if the volume outgrows the renderer target.

**Assumptions**

- `api.list({ onlyConsumed: true })` keeps returning every film and only `lido` books, so the split
  needs no contract change.
- "Gênero mais assistido" and "Direção mais frequente" read the Round 16B fields; films without
  genre/director simply do not contribute and the card shows `—` when no value exists.
- Ties are broken alphabetically (deterministic), as already done for "Editora mais lida".

---

## Round 16D — Final confirmation (2026-12-01)

**Context**

Closing round of the post-use review. The decision frontier was empty after 16A–16C; this round
checked the consolidated SPEC and asked for explicit approval.

**What was checked**

- Every requested change is covered: header geometry and stacking (D63), detail dates at the end of
  the metadata block (D64), film genre (D65), multiple directors (D66), schema v3 (D67) and the
  statistics split (D68/D69).
- Supersessions are explicit: D27, R9 and AC-17–AC-21 are marked superseded and replaced by D68/D69,
  R21–R22 and AC-83–AC-89.
- New acceptance criteria are testable: AC-70 to AC-89, each with a stated verification method.
- Scope boundary: only `docs/spec/SPEC.md` and `docs/spec/Kickoff.md` were written; no code, config
  or other documentation was touched.
- Residual inconsistencies were corrected in the same pass: R2 now lists genre and directors; AC-30
  moved `director` from the single-value group to the list group.

**Question and answer**

- Q: Is the consolidated Round 16 SPEC approved for execution?
  A: **Approved** — "Aprovo o SPEC como está".

**Decision**

- **D70 — Round 16 approved as consolidated.** `SPEC.md` moves to `Status: approved`; `Kickoff.md`
  closes as complete. Execution is handed to the build agent, which must follow §15 and the ACs
  AC-70–AC-89, updating `docs/design/DESIGN.md` and `docs/human_guide/{en,pt-BR}/usage.md` in the
  same change set as the code. Rationale: the decision frontier is empty and the user gave explicit
  approval.

**Deferred**

- "Tempo assistido" (runtime sum) as a film card — not in this round.
- Pages per month as a book chart — the chart stays count-based.
- A new SQL/IPC statistics aggregate — only if the volume outgrows the renderer target.
- The already declared open questions in SPEC §12 remain open (SQLite driver choice, re-optimising
  old images, `main.ts` refactor, required CI checks, and the pack's TypeScript language module).

**Assumptions**

- Approval covers the intentional updates to existing tests listed in §15.7.
- The Figma `Header` frame remains the visual source of truth for the 1440px layout.

---

## Round 17 — `.ai-instructions` v3.0.0 audit action plan (2026-12-30)

**Context**

After the v3.0.0 pack installation was left in the working tree (uncommitted), a read-only audit of
the installed pack against this repository was run: 46 checks, 5 must violations (AII-DOC-02,
AII-DOC-07, AII-DEP-02, AII-COMMIT-01, AII-FIG-01), 0 risks, 33 pass, 8 n/a, plus the 9 closed
manual items. `aii check` passes, the 12 lock hashes match the local `v3.0.0` tag, and there is no
tag delta (`v3.0.0` installed = newest local tag). This round only registers the audit's action plan
in the spec; it does not execute it.

**Questions**

1. Q: Register the audit action plan in `SPEC.md`?
   A: Yes — "Registre o plano de ação na spec".
2. Q: README preview: convert `docs/human_guide/assets/preview.jpg` to the pack's fixed
   `preview.png` path, or keep the existing JPEG?
   A: Keep JPEG — "Mantenha em jpg mesmo". The asset exists at
   `docs/human_guide/assets/preview.jpg` (JPEG, 1418×850, untracked) and is part of the README
   model driven by the pack.

**Decisions**

- **D71 — Audit action plan registered as SPEC §16.** Seven actions in correction order: the
  `## Installation` section (AII-DOC-02), the `docs/dependencies.md` inventory (AII-DOC-07 /
  AII-DEP-01 / AII-DEP-03), pinning or approved `allow-floating` for the floating workspace
  resolutions (AII-DEP-02), `docs/design/TOKENS.md` for the active Figma link (AII-FIG-01), no
  retroactive rewrite of `8f314ef` (AII-COMMIT-01), the README preview (D72), and committing the
  v3.0.0 installation with the fixes. Rationale: the audit findings are recorded as approved work
  in the spec, in the same place as the Round 15 compliance plan.
- **D72 — README preview stays JPEG.** The preview line uses
  `<img src="docs/human_guide/assets/preview.jpg" alt="Consumed preview">` after the tagline and
  before `## Installation`; the asset is tracked as-is. This deviates from the fixed
  `docs/human_guide/assets/preview.png` path in `.ai-instructions/core/documentation.md` by
  explicit user decision on 2026-12-30; the deviation is recorded here and in SPEC §16.

**Deferred**

- Execution of SPEC §16 items 1–7 (code and documentation changes, plus the commit) — handed to
  the lead/build agent.
- The 9 manual audit items (AII-MANUAL-01..09) — unchanged; in particular the suite was not run by
  this registration (no `--verify`), so AII-MANUAL-09 still needs `npm test` evidence.
- The dependency approvals behind AII-DEP-02 and AII-MANUAL-06 — needed before pinning ranges or
  adding inventory rows.

**Assumptions**

- The preview occupies the pack's preview slot (after the tagline, before `## Installation`) with
  the asset path and alt text adjusted per D72.
- The already declared open questions in SPEC §12 remain open and are not changed by this round.
