# Dependency inventory — Consumed

English, outside the `en`/`pt-BR` parity. One row per direct dependency declared in the workspace
manifests (`package.json`, `apps/desktop/package.json`, `apps/web/package.json`,
`packages/contract/package.json`), ordered by class and then by name. The canonical version lives in
the native declaration named by `Declared in`; this file never repeats a version. A package declared
in more than one manifest lists each `path:key` separated by a comma. `Approved: pre-existing`
records the initial audit. The rule is owned by
[`.ai-instructions/core/dependencies.md`](../.ai-instructions/core/dependencies.md).

| Name | Class | Scope | Declared in | Purpose | License | Network | Approved |
| --- | --- | --- | --- | --- | --- | --- | --- |
| @angular/build | 1. Library or package | build | apps/web/package.json:@angular/build | Angular application and unit-test builders (`ng build`, `ng test`). | MIT | install | pre-existing |
| @angular/cli | 1. Library or package | build | apps/web/package.json:@angular/cli | Angular CLI for serve, build, lint and test. | MIT | install | pre-existing |
| @angular/common | 1. Library or package | runtime | apps/web/package.json:@angular/common | Angular common directives and pipes. | MIT | install | pre-existing |
| @angular/compiler | 1. Library or package | runtime | apps/web/package.json:@angular/compiler | Angular template compiler used by the framework. | MIT | install | pre-existing |
| @angular/compiler-cli | 1. Library or package | build | apps/web/package.json:@angular/compiler-cli | Ahead-of-time template type checking during the build. | MIT | install | pre-existing |
| @angular/core | 1. Library or package | runtime | apps/web/package.json:@angular/core | Angular runtime: standalone components, signals and dependency injection. | MIT | install | pre-existing |
| @angular/forms | 1. Library or package | runtime | apps/web/package.json:@angular/forms | Angular form directives declared with the framework. | MIT | install | pre-existing |
| @angular/platform-browser | 1. Library or package | runtime | apps/web/package.json:@angular/platform-browser | Browser bootstrap and DOM renderer. | MIT | install | pre-existing |
| @angular/router | 1. Library or package | runtime | apps/web/package.json:@angular/router | Angular router for the Home, Films, Books and Statistics routes. | MIT | install | pre-existing |
| @consumed/contract | 1. Library or package | runtime | apps/desktop/package.json:@consumed/contract, apps/web/package.json:@consumed/contract | Shared validation and IPC contract workspace package. | AGPL-3.0-or-later | none | pre-existing |
| @eslint/js | 1. Library or package | build | package.json:@eslint/js | ESLint recommended JavaScript configuration. | MIT | install | pre-existing |
| @playwright/test | 1. Library or package | test | package.json:@playwright/test | End-to-end runner for the Electron app (`npm run e2e`). | Apache-2.0 | install | pre-existing |
| @types/better-sqlite3 | 1. Library or package | build | apps/desktop/package.json:@types/better-sqlite3 | TypeScript types for the SQLite driver. | MIT | install | pre-existing |
| @types/node | 1. Library or package | build | apps/desktop/package.json:@types/node | TypeScript types for the Node.js main process. | MIT | install | pre-existing |
| @vitest/coverage-v8 | 1. Library or package | test | package.json:@vitest/coverage-v8 | Vitest v8 coverage provider behind the coverage runs. | MIT | install | pre-existing |
| angular-eslint | 1. Library or package | build | package.json:angular-eslint | Angular ESLint rules for the renderer. | MIT | install | pre-existing |
| better-sqlite3 | 1. Library or package | runtime | apps/desktop/package.json:better-sqlite3 | Local SQLite database stored in the vault. | MIT | install | pre-existing |
| electron | 1. Library or package | runtime | apps/desktop/package.json:electron | Desktop shell hosting the Angular renderer. | MIT | install | pre-existing |
| electron-builder | 1. Library or package | build | apps/desktop/package.json:electron-builder | Builds the Linux AppImage in `release/`. | MIT | install | pre-existing |
| eslint | 1. Library or package | build | package.json:eslint | Linter engine (`npm run lint`). | MIT | install | pre-existing |
| eslint-config-prettier | 1. Library or package | build | package.json:eslint-config-prettier | Disables ESLint rules that conflict with Prettier. | MIT | install | pre-existing |
| jsdom | 1. Library or package | test | apps/web/package.json:jsdom | DOM implementation for the renderer unit tests. | MIT | install | pre-existing |
| prettier | 1. Library or package | build | package.json:prettier, apps/web/package.json:prettier | Code formatter and `format:check`. | MIT | install | pre-existing |
| rxjs | 1. Library or package | runtime | apps/web/package.json:rxjs | Reactive primitives required by Angular. | Apache-2.0 | install | pre-existing |
| sharp | 1. Library or package | runtime | apps/desktop/package.json:sharp | Image pipeline for covers, banner and profile photo. | Apache-2.0 | install | pre-existing |
| tslib | 1. Library or package | runtime | apps/web/package.json:tslib | TypeScript runtime helpers. | 0BSD | install | pre-existing |
| typescript | 1. Library or package | build | package.json:typescript, apps/desktop/package.json:typescript, apps/web/package.json:typescript | TypeScript compiler and type checking. | Apache-2.0 | install | pre-existing |
| typescript-eslint | 1. Library or package | build | package.json:typescript-eslint | TypeScript parser and rules for ESLint. | MIT | install | pre-existing |
| vitest | 1. Library or package | test | apps/desktop/package.json:vitest, apps/web/package.json:vitest, packages/contract/package.json:vitest | Unit-test runner for the contract, main process and renderer. | MIT | install | pre-existing |
