[README](../../../README.md) | English | [Português](../pt-BR/README.md)

# Consumed

Personal desktop app to track the movies and books you have already consumed, with a rating from 0
to 10, metadata per type, a local cover/poster and statistics by period. The header shows an optional
banner and profile photo, stored in the vault itself.

## Installation

Consumed is distributed as a Linux AppImage. Download the latest AppImage from the
[latest release](https://github.com/georgejrdev/Consumed/releases/latest), make it executable and run
it:

```bash
chmod +x Consumed-*.AppImage
./Consumed-*.AppImage
```

To build from source, follow the [installation guide](installation.md).

## Stack

- Electron 45.2.3 with an Angular 22 renderer, in one npm workspace
- SQLite (`better-sqlite3`) inside a vault folder chosen by the user
- `sharp` for the image pipeline
- Vitest and Playwright for tests, ESLint and Prettier for quality

Single user, pt-BR interface, no server and no telemetry.

## Requirements (from source)

- Node 24 LTS (pinned in `.tool-versions`; run `asdf install`)
- Linux (MVP distribution target)
- `python3`, `make` and `g++` to build `better-sqlite3`

## Quickstart

```bash
npm run dev
```

Starts the Angular server on `http://localhost:4200`, waits for it to respond and opens Electron. On
first run the app asks for the **vault** folder, which holds the database (`consumed.db`) and the
`imagens/` folder.

## Guide

- [Installation](installation.md) — requirements, dependencies, vault, environment variables,
  build and packaging.
- [Usage](usage.md) — screens, data, images, scripts and tests.

## License

This project is licensed under the GNU Affero General Public License v3.0 or later. See
[LICENSE](../../../LICENSE).
