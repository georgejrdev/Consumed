[README](../../../README.md) | Português | [English](../en/README.md)

# Consumed

Aplicativo desktop pessoal para registrar filmes e livros já consumidos, com nota de 0 a 10,
metadados por tipo, capa/pôster local e estatísticas por período. O cabeçalho exibe um banner e uma
foto de perfil opcionais, guardados no próprio cofre.

## Instalação

O Consumed é distribuído como um AppImage para Linux. Baixe o AppImage mais recente da
[última versão](https://github.com/georgejrdev/Consumed/releases/latest), torne-o executável e
execute-o:

```bash
chmod +x Consumed-*.AppImage
./Consumed-*.AppImage
```

Para compilar a partir do código-fonte, siga o [guia de instalação](installation.md).

## Stack

- Electron 45.2.3 com renderer Angular 22, num único workspace npm
- SQLite (`better-sqlite3`) dentro de uma pasta de cofre escolhida pelo usuário
- `sharp` para o pipeline de imagens
- Vitest e Playwright para testes, ESLint e Prettier para qualidade

Um usuário, interface em pt-BR, sem servidor e sem telemetria.

## Requisitos (compilação)

- Node 24 LTS (fixado em `.tool-versions`; use `asdf install`)
- Linux (alvo de distribuição do MVP)
- `python3`, `make` e `g++` para compilar o `better-sqlite3`

## Início rápido

```bash
npm run dev
```

Sobe o servidor do Angular em `http://localhost:4200`, espera ele responder e abre o Electron. Na
primeira execução o app pede a pasta do **cofre**. É nela que ficam o banco (`consumed.db`) e a pasta
`imagens/`.

## Guia

- [Instalação](installation.md) — requisitos, dependências, cofre, variáveis de ambiente, build e
  empacotamento.
- [Uso](usage.md) — telas, dados, imagens, scripts e testes.

## Licença

Este projeto é licenciado sob a GNU Affero General Public License v3.0 ou posterior. Veja
[LICENSE](../../../LICENSE).
