English | [Português](docs/human_guide/pt-BR/README.md)

# Consumed

Personal desktop app to track the movies and books you have already consumed, with a rating from 0
to 10, metadata per type, a local cover/poster and statistics by period. The header shows an optional
banner and profile photo, stored in the vault itself.

<img src="docs/human_guide/assets/preview.jpg" alt="Consumed preview">

## Installation

Consumed is distributed as a Linux AppImage. Download the latest AppImage from the
[latest release](https://github.com/georgejrdev/Consumed/releases/latest), make it executable and run
it:

```bash
chmod +x Consumed-*.AppImage
./Consumed-*.AppImage
```

To build from source, follow the
[installation guide](docs/human_guide/en/installation.md).

## Stack

- Electron 45.2.3 with an Angular 22 renderer, in one npm workspace
- SQLite (`better-sqlite3`) inside a vault folder chosen by the user
- `sharp` for the image pipeline
- Vitest and Playwright for tests, ESLint and Prettier for quality

Single user, pt-BR interface, no server and no telemetry.

## Documentation

- [Full guide](docs/human_guide/en/README.md)
- [Installation](docs/human_guide/en/installation.md)
- [Usage](docs/human_guide/en/usage.md)

## License

This project is licensed under the GNU Affero General Public License v3.0 or later. See [LICENSE](LICENSE).
