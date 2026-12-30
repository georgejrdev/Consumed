[README](../../../README.md) | Português | [English](../en/installation.md)

# Instalação

## Requisitos

- Node 24 LTS. A versão está fixada em `.tool-versions`; com asdf, rode `asdf install`.
- Linux. É o alvo de distribuição do MVP; o AppImage é o artefato publicado.
- `python3`, `make` e `g++` para compilar as dependências nativas.

## Dependências nativas

Duas dependências de runtime trazem binário nativo e são recompiladas para a ABI do Electron:

- `better-sqlite3` — o driver do SQLite.
- `sharp` — o pipeline de imagens.

As duas são liberadas do `asar` no empacotamento, para que o app instalado consiga carregá-las. Uma
máquina sem o toolchain de build falha no `npm install`, não em runtime.

## Dependências

Todas as dependências diretas, com escopo, licença e aprovação, estão listadas no
[inventário de dependências](../../dependencies.md). As duas dependências nativas de runtime acima
são `better-sqlite3` e `sharp`.

## Instalar as dependências

```bash
npm install
```

## Rodar em desenvolvimento

```bash
npm run dev
```

O script sobe o servidor de desenvolvimento do Angular em `http://localhost:4200`, consulta até ele
responder e então abre o Electron. Fechar o Electron encerra os dois processos.

## O cofre

O cofre é uma pasta escolhida pelo usuário na primeira execução. É o único lugar onde o app grava.

```text
<cofre>/
├── consumed.db          # banco SQLite (WAL)
├── .consumed-meta.json  # última versão do app e último horário de abertura
├── backups/             # backups automáticos feitos antes de uma migração (3 mais recentes)
└── imagens/             # capas, banner e foto de perfil, sempre WebP
```

- Copie a pasta do cofre para fazer backup. Nada fora dela é tocado.
- Se o cofre salvo não existir mais, o app mantém o `vault.json`, mostra um erro claro e permite
  escolher outra pasta. Ele nunca recria uma pasta apagada.
- Abrir um cofre gravado por uma versão mais nova do app mostra aviso de downgrade; um cofre mais
  antigo mostra aviso de upgrade com recomendação de backup. Nenhum dos avisos bloqueia o uso.

## Variáveis de ambiente

O processo desktop lê estas chaves de `process.env`. Elas estão listadas com placeholders em
[`.env.example`](../../../.env.example); o app não carrega `.env` sozinho, então exporte as variáveis
no shell (ou use `set -a && . ./.env && set +a`) antes de iniciá-lo.

| Variável | Para que serve |
| --- | --- |
| `CONSUMED_VAULT_DIR` | Abre o cofre informado sem passar pelo diálogo de pasta. Usado pela suíte E2E. |
| `CONSUMED_RENDERER_DIR` | Carrega o renderer de um diretório compilado em vez do servidor de desenvolvimento. |

O ambiente do processo tem precedência sobre qualquer arquivo local. Uma chave obrigatória ausente ou
inválida interrompe a inicialização com uma mensagem que a nomeia.

## Build

```bash
npm run build
```

Compila o contrato compartilhado, o renderer Angular e o processo main do Electron, nessa ordem.

## Empacotar o AppImage

```bash
npm run package
```

Gera o AppImage em `release/`. `npm run make` é um alias.

## Solução de problemas

- **`npm install` falha num módulo nativo.** Instale `python3`, `make` e `g++` e rode `npm install`
  de novo.
- **A pasta do cofre é somente leitura.** O app avisa e não grava nada. Escolha uma pasta com
  permissão de escrita.
- **O renderer fica em branco em desenvolvimento.** Verifique se nada mais está ouvindo na porta
  4200; o script de desenvolvimento espera até 90 segundos pelo servidor.
- **Um build empacotado não encontra um módulo nativo.** Confirme que `asarUnpack` ainda lista
  `better-sqlite3` e `sharp`.

## Licença

Este projeto é licenciado sob a GNU Affero General Public License v3.0 ou posterior. Veja
[LICENSE](../../../LICENSE).
