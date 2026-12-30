[README](../../../README.md) | English | [Português](../pt-BR/installation.md)

# Installation

## Requirements

- Node 24 LTS. The version is pinned in `.tool-versions`; with asdf, run `asdf install`.
- Linux. It is the MVP distribution target; the AppImage is the shipped artifact.
- `python3`, `make` and `g++` to compile the native dependencies.

## Native dependencies

Two runtime dependencies ship a native binary and are rebuilt for the Electron ABI:

- `better-sqlite3` — the SQLite driver.
- `sharp` — the image pipeline.

Both are unpacked from the `asar` at package time, so the installed app can load them. A machine
without the build toolchain fails at `npm install`, not at runtime.

## Dependencies

All direct dependencies, with their scope, license and approval, are listed in the
[dependency inventory](../../dependencies.md). The two native runtime dependencies above are
`better-sqlite3` and `sharp`.

## Install the dependencies

```bash
npm install
```

## Run in development

```bash
npm run dev
```

The script starts the Angular dev server on `http://localhost:4200`, polls it until it answers, and
then opens Electron. Closing Electron stops both processes.

## The vault

The vault is a folder the user picks on first run. It is the only place the app writes to.

```text
<vault>/
├── consumed.db          # SQLite database (WAL)
├── .consumed-meta.json  # last app version and last open time
├── backups/             # automatic backups taken before a migration (3 most recent)
└── imagens/             # covers, banner and profile photo, always WebP
```

- Copy the vault folder to back it up. Nothing outside it is touched.
- If the saved vault no longer exists, the app keeps `vault.json`, shows a clear error and lets you
  pick another folder. It never recreates a deleted folder.
- Opening a vault written by a newer app version shows a downgrade warning; an older one shows an
  upgrade warning with a backup recommendation. Neither warning blocks usage.

## Environment variables

The desktop process reads these keys from `process.env`. They are listed with placeholders in
[`.env.example`](../../../.env.example); the app does not load `.env` by itself, so export them in
the shell (or `set -a && . ./.env && set +a`) before starting it.

| Variable | Purpose |
| --- | --- |
| `CONSUMED_VAULT_DIR` | Opens the given vault without going through the folder dialog. Used by the E2E suite. |
| `CONSUMED_RENDERER_DIR` | Loads the renderer from a built directory instead of the dev server. |

The process environment wins over any local file. A required key that is missing or invalid stops
startup with a message naming it.

## Build

```bash
npm run build
```

Builds the shared contract, the Angular renderer and the Electron main process, in that order.

## Package the AppImage

```bash
npm run package
```

Produces the AppImage in `release/`. `npm run make` is an alias.

## Troubleshooting

- **`npm install` fails on a native module.** Install `python3`, `make` and `g++`, then run
  `npm install` again.
- **The vault folder is read-only.** The app reports it and writes nothing. Pick a writable folder.
- **The renderer is blank in development.** Check that nothing else is listening on port 4200; the
  dev script waits up to 90 seconds for the server.
- **A packaged build cannot find a native module.** Confirm that `asarUnpack` still lists
  `better-sqlite3` and `sharp`.

## License

This project is licensed under the GNU Affero General Public License v3.0 or later. See
[LICENSE](../../../LICENSE).
