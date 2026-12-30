English | [Português](docs/human_guide/pt-BR/README.md)

# Consumed

Personal desktop app to track the movies and books you have already consumed, with a rating from 0
to 10, metadata per type, a local cover/poster and statistics by period. The header shows an optional
banner and profile photo, stored in the vault itself.

<img src="docs/human_guide/assets/preview.jpg" alt="Consumed preview">

## Installation

```bash
npm install
```

## Stack

- Electron 45.2.3 with an Angular 22 renderer, in one npm workspace
- SQLite (`better-sqlite3`) inside a vault folder chosen by the user
- `sharp` for the image pipeline
- Vitest and Playwright for tests, ESLint and Prettier for quality

Single user, pt-BR interface, no server and no telemetry.

## Requirements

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

## Documentation

- [Full guide](docs/human_guide/en/README.md)
- [Installation](docs/human_guide/en/installation.md)
- [Usage](docs/human_guide/en/usage.md)

## License

This project is licensed under the GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
