# Sob sandbox, publicar via `agent-peek mcp` (stdio), não via caixa de entrada em arquivo

Testado em 2026-11-26: o sandbox de workspace do Codex 0.167 bloqueia unix socket e `127.0.0.1` (`EPERM`), então o CLI não alcança o daemon. O caminho alternativo é o `agent-peek mcp` por stdio. O harness o inicia fora do sandbox do shell, e ele repassa as chamadas ao socket de controle.

## Considered Options

- **Caixa de entrada em arquivo** (`.peek/inbox/` no workspace, vigiada pelo daemon): rejeitada. Qualquer coisa que escreva arquivos pode forjar pedidos, incluindo um repo clonado que já venha com a pasta. Ela também suja os repos e obriga a vigiar árvores grandes.
- **MCP por HTTP**: rejeitado na v1, porque criaria uma segunda superfície de rede com autenticação própria.

## Consequências

- A premissa "o MCP iniciado pelo Codex com sandbox alcança o socket" é verificada no M1. Se for falsa, este ADR é reaberto antes de qualquer outro marco.
