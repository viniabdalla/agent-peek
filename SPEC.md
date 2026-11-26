# agent-peek: especificação v1

Status: rascunho aceito em 2026-11-26. O vocabulário está em [GLOSSARY.md](GLOSSARY.md) e as decisões difíceis de reverter em [docs/adr/](docs/adr/).

## 1. Problema

Quem programa com agentes de CLI (Claude Code, Codex, Hermes…) via terminal ou SSH não tem onde ver o que o agente produz: um HTML, um gráfico, um modelo 3D, um PDF, um dev server em `localhost:5173`. O Operador precisa copiar arquivos ou abrir túneis na mão. Alguns harnesses têm previews na nuvem, mas são presos a um fornecedor, e o Codex não tem nenhum.

## 2. Objetivo

Um binário único, `agent-peek`, que roda como daemon na máquina onde os agentes trabalham. Qualquer agente com shell ou MCP **publica** algo e o Operador vê no navegador, ao vivo, pela tailnet, com senha.

### Não-objetivos da v1

- Nuvem, Vercel, relay público ou Tailscale Funnel.
- Escrever, mover ou apagar arquivos: o agent-peek é somente leitura.
- Publicar pela rede. Só processos locais do mesmo usuário publicam.
- Um hub com várias máquinas. Cada máquina tem o seu daemon e o seu link.
- Proteger contra um agente malicioso rodando no mesmo usuário ([ADR 0005](docs/adr/0005-agentes-do-mesmo-usuario-sao-confiaveis.md)).
- Frontend em Rust/WASM.

## 3. Atores

- **Operador**: a pessoa que abre o Painel no navegador. Define a senha e instala o daemon.
- **Agente**: um processo de LLM (ou script) que publica Itens pelo comando de terminal ou pelo MCP.
- **Daemon**: o processo `agent-peek serve` da máquina.

## 4. Arquitetura

```
 Agente (shell)   ── agent-peek show ─┐
 Agente (MCP)     ── agent-peek mcp ──┤  unix socket de controle (0600)
                                      ▼
                              ┌──────────────┐   unix socket web
                              │    Daemon    │◀── tailscale serve (HTTPS) ◀── navegador do Operador
                              │ (axum/tokio) │                                  (tailnet)
                              └──────┬───────┘
                       leitura via fd │ proxy loopback (Pontes)
                                      ▼
                         repo da Sessão · dev servers anunciados
```

- O daemon **não abre porta TCP**. Ele escuta em dois unix sockets ([ADR 0003](docs/adr/0003-daemon-so-em-unix-sockets.md)):
  - **controle**: `$XDG_RUNTIME_DIR/agent-peek/ctl.sock` (pasta `0700`, socket `0600`), HTTP/JSON, usado pelo CLI e pelo MCP;
  - **web**: um ou mais sockets por origem, expostos na tailnet pelo `tailscale serve unix:<socket>`.
- **Origens** ([ADR 0002](docs/adr/0002-conteudo-nao-confiavel-em-csp-sandbox.md)):
  - **Painel**: a interface do agent-peek (explorador, lista de Itens, login);
  - **Conteúdo**: onde é renderizado tudo o que vem de bytes não confiáveis;
  - **Ponte**: uma origem por porta ligada, tirada de um conjunto reservado na instalação.
- Front em HTML/JS vanilla embutido no binário (`rust-embed`). three.js e pdf.js vêm empacotados e carregados sob demanda, sem CDN em tempo de execução ([ADR 0006](docs/adr/0006-rust-no-backend-js-vanilla-no-front.md)).
- Atualização ao vivo por WebSocket (ou SSE) do Painel, com conferência de `Origin`.

## 5. Fluxos

### 5.1 Instalação (uma vez por máquina)

1. `cargo install agent-peek` (ou o binário pronto).
2. O Operador roda `agent-peek passwd`. A senha é lida do TTY ou do askpass, e **nunca** por um agente.
3. `agent-peek install-service` cria o serviço `systemd --user`.
4. `agent-peek install-serve` imprime os comandos `tailscale serve` para o Painel, o Conteúdo e o conjunto de Pontes. Se o Tailscale exigir root, o Operador roda `sudo tailscale set --operator=$USER` uma vez.
5. `agent-peek install-agent claude|codex|hermes [--hooks] [--mcp]` instala a skill e um bloco marcado no arquivo de instruções do harness. É idempotente, mostra o diff antes de aplicar, faz backup e tem `uninstall-agent`.

### 5.2 Primeiro acesso

1. O Agente roda `agent-peek show <alvo>` (ou `agent-peek link`), que devolve `{url, session_id, item_id}`.
2. O Agente entrega a URL **uma vez** ao Operador. A URL é estável por Sessão: `https://<máquina>.<tailnet>.ts.net/s/<sessão>`.
3. O Operador abre a URL e digita a senha. O cookie da Sessão de login vale 7 dias.
4. A partir daí, cada `show` troca o Item exibido ao vivo, a menos que o Operador tenha **fixado** um Item.

### 5.3 Publicar

`agent-peek show <alvo> [--title T] [--pin] [--allow-net] [--session ID] [--json]`, onde `<alvo>` pode ser:

- **caminho de arquivo** dentro da Raiz da Sessão;
- **caminho fora da Raiz**: vira uma Raiz temporária só daquele caminho (ou da pasta do HTML), que expira com a Sessão e continua sujeita à Lista de bloqueio;
- **`port:5173`** ou **`http://localhost:5173`**: anuncia uma Ponte ([§7.4](#74-pontes-de-porta));
- **URL externa**: abre como link, sem passar pelo proxy.

### 5.4 Navegar e baixar

- O explorador mostra a árvore da Raiz da Sessão, com o caminho relativo ao repo.
- O download de arquivo usa `Content-Disposition: attachment`.
- O download de pasta gera um zip em streaming. Por padrão exclui `node_modules`, `.git` e `target`, com a opção "incluir tudo".

## 6. Interfaces

### 6.1 CLI

| Comando | Faz |
|---|---|
| `agent-peek serve` | Roda o daemon (normalmente via systemd). |
| `agent-peek show <alvo> …` | Publica um Item. |
| `agent-peek link` | Imprime a URL da Sessão atual. |
| `agent-peek ls` | Lista os Itens da Sessão. |
| `agent-peek close <item>` | Remove um Item ou derruba uma Ponte. |
| `agent-peek status` | Diz se o daemon está vivo, a URL e a versão. |
| `agent-peek passwd` | Define a senha (só no TTY do Operador). |
| `agent-peek mcp` | Servidor MCP stdio ([§6.2](#62-mcp)). |
| `agent-peek install-agent … / uninstall-agent …` | Integração com harnesses. |

A saída com `--json` é um contrato estável e versionado (`"v": 1`).

### 6.2 MCP

`agent-peek mcp` fala MCP por stdio e repassa ao socket de controle. Ele serve harnesses sem shell e, sobretudo, harnesses cujo sandbox bloqueia sockets ([ADR 0004](docs/adr/0004-mcp-stdio-como-caminho-sob-sandbox.md)).

| Tool | Entrada | Saída |
|---|---|---|
| `peek_show` | `target`, `title?`, `pin?`, `allow_net?` | `{url, item_id}` |
| `peek_bridge_port` | `port`, `ttl_min?` | `{url}` |
| `peek_list` | – | Itens da Sessão |
| `peek_close` | `item_id` | – |
| `peek_status` | – | `{url, alive, version}` |

MCP por HTTP fica fora da v1.

### 6.3 Sessão

- Uma Sessão é um canal por Agente, com Raiz, Itens e Pontes próprios.
- O daemon deriva a Sessão do chamador: `SO_PEERCRED` → pid → cwd → raiz git. `--session ID` (ou a variável `AGENT_PEEK_SESSION`) força um ID explícito, para que dois Agentes no mesmo repo não disputem a tela.
- Fixar um Item congela **a revisão exibida**: se o arquivo for sobrescrito, o Item fixado continua mostrando o conteúdo de antes.
- A Sessão expira por inatividade (padrão de 12 h) ou quando o processo dono termina, levando junto as Pontes e as Raízes temporárias.

## 7. Segurança

### 7.1 Modelo de ameaça

O agent-peek protege contra:

- outros aparelhos e usuários da tailnet sem a senha;
- conteúdo gerado por LLM rodando no navegador do Operador (HTML, SVG, dev servers), que não pode ler o Painel nem os arquivos, nem roubar ou sobrescrever o cookie;
- outros usuários Linux da mesma máquina;
- caminhos maliciosos (`../`, links simbólicos, corridas).

O agent-peek **não** protege contra um Agente malicioso rodando no mesmo usuário Linux. Esse Agente consegue ler o hash da senha e a chave HMAC e forjar links. Risco aceito: esse Agente já lê os arquivos diretamente ([ADR 0005](docs/adr/0005-agentes-do-mesmo-usuario-sao-confiaveis.md)).

### 7.2 Autenticação

- Senha com Argon2id. A Sessão de login é opaca e fica no servidor, revogável. O cookie `__Host-agent-peek` é HttpOnly, Secure, SameSite=Strict e Path=/, com 7 dias (configurável).
- Atraso progressivo após 5 falhas, contado globalmente, porque atrás do `serve` todos os clientes chegam como o mesmo peer.
- Todo POST e todo upgrade de WebSocket exige `Origin` exatamente igual ao do Painel e token CSRF.
- Os cabeçalhos `Tailscale-User-*` **não autenticam**: vão só para a auditoria. Podem ser forjados localmente e não existem em dispositivos com tag.

### 7.3 Conteúdo não confiável

- Tudo o que vira DOM a partir de bytes não confiáveis (HTML, SVG, Markdown com HTML cru) é servido pela origem Conteúdo com:
  - `Content-Security-Policy: sandbox allow-scripts`, sem `allow-same-origin`. A origem fica opaca mesmo se o link for aberto numa aba solta;
  - `connect-src 'none'` e sem recursos externos, **a não ser** que o Item tenha sido publicado com `--allow-net`;
  - `Referrer-Policy: no-referrer` e `X-Content-Type-Options: nosniff`.
- O acesso ao Conteúdo usa Links assinados `/c/<token>/<caminho relativo>`: HMAC sobre (item, pasta-base, expiração), com TTL de 1 h renovado pelo Painel enquanto estiver aberto. Assim caminhos relativos (`./style.css`, texturas do glTF) funcionam.
- No Painel, tudo entra por iframe sandbox. O Painel só recebe bytes por fetch (pdf.js, three.js) ou como `attachment`.

### 7.4 Pontes de porta

- A Ponte só existe se for anunciada por um Agente da Sessão, e a porta que escuta precisa pertencer ao mesmo uid (conferido em `/proc`).
- Lista de negação fixa e configurável, que inclui pelo menos `22` e `9222` (Chrome DevTools). Ela vale mesmo para portas anunciadas.
- Cada Ponte usa uma origem própria, tirada do conjunto reservado na instalação. Dev servers usam caminhos absolutos e WebSocket de HMR, então prefixo de caminho não serve.
- O proxy:
  - fixa o destino em loopback e não segue redirects para outro host ou porta;
  - **remove o cookie do agent-peek** antes de repassar e **remove todo `Set-Cookie` com esse nome** na resposta, para que o dev server não roube nem sobrescreva o cookie;
  - repassa WebSocket.
- A Ponte expira com a Sessão, com o TTL ou quando o processo dono da porta morre (a porta pode ser reutilizada por outro serviço).
- Aviso: o app servido pela Ponte pode **escrever** pelo próprio backend. O "somente leitura" vale para o agent-peek, não para o app.

### 7.5 Acesso a arquivos

- **Raiz** é o repo da Sessão. Raízes temporárias só nascem de `show` de um caminho explícito. Não existe raiz ampla.
- Toda abertura usa `openat2` com `RESOLVE_BENEATH | RESOLVE_NO_MAGICLINKS` a partir do fd da Raiz (crate `cap-std`), nunca comparação de strings. Um link simbólico que sai da Raiz aparece como quebrado.
- A **Lista de bloqueio** confere nome e caminho canônico e vale para o explorador, para o `show`, para o download e para o zip. Padrão: `.ssh`, `.gnupg`, `.aws`, `.kube`, `.docker/config.json`, `.netrc`, `.git-credentials`, `.npmrc`, `.pypirc`, `.env*`, `*.pem`, `*.key`, `id_*`, `*.p12`, `*.kdbx`, `.git/config`, arquivos de credenciais de harnesses (`auth.json`, `.credentials*`) e keyrings. Ela é configurável, mas só para **acrescentar** itens.
- Limites do zip: 500 MB descompactados e 50 mil entradas, sem seguir links e conferindo cada entrada.

### 7.6 Publicação

- Só pelo socket de controle (`0600`). O `SO_PEERCRED` recusa uid diferente e registra pid e cwd.
- Plano B sob sandbox: `agent-peek mcp` ([ADR 0004](docs/adr/0004-mcp-stdio-como-caminho-sob-sandbox.md)). Uma caixa de entrada em arquivo (`.peek/inbox/`) **não** existe na v1.

### 7.7 Auditoria

`~/.local/state/agent-peek/audit.jsonl`, com rotação. Registra:

- login, com sucesso ou erro;
- download;
- Ponte anunciada ou derrubada;
- `show` fora da Raiz.

Cada registro leva pid, cwd e `Tailscale-User-Login` (quando presente). Nunca registra senha, cookie ou token.

## 8. Tipos de conteúdo (v1)

| Tipo | Renderização | Origem |
|---|---|---|
| HTML | iframe | Conteúdo |
| SVG | iframe | Conteúdo |
| Markdown | HTML sanitizado; HTML cru vai para Conteúdo | Painel / Conteúdo |
| Código e texto | destaque de sintaxe | Painel |
| Imagem (png, jpg, webp, gif, avif) | `<img>` | Painel |
| PDF | pdf.js | Painel (bytes por fetch) |
| 3D (glb, gltf, stl, obj) | three.js | Painel (bytes por fetch) |
| Vídeo e áudio | `<video>`/`<audio>` com Range | Painel |
| Dev server | proxy | Ponte |
| Outros | metadados e download | Painel |

## 9. Configuração

`~/.config/agent-peek/config.toml`:

- conjunto de portas da Ponte;
- itens extras da lista de negação e da Lista de bloqueio;
- validade do cookie, TTL da Sessão e da Ponte;
- limites do zip;
- exclusões padrão do zip.

Os segredos (hash da senha, chave HMAC, sessões de login) ficam em `~/.local/share/agent-peek/`, com permissão `0600`.

## 10. Marcos

Cada marco termina com testes passando. **🦀 Vini** indica um exercício de Rust para o Operador, e o resto fica com o Agente.

| Marco | Entrega |
|---|---|
| **M0 · Esqueleto** | Workspace cargo, `serve` com axum num unix socket, `status`, CI (fmt, clippy, test). **🦀 Vini:** o CLI com `clap` (`status`, `link`). |
| **M1 · Teste do sandbox** | `agent-peek mcp` mínimo (`peek_status`). Provar que o MCP iniciado pelo Codex **com sandbox** alcança o socket de controle. Se falhar, reabrir o [ADR 0004](docs/adr/0004-mcp-stdio-como-caminho-sob-sandbox.md) antes de seguir. |
| **M2 · Núcleo de segurança** | Senha, login, cookie, CSRF/`Origin`; acesso a arquivos com `cap-std`; Lista de bloqueio; testes de path traversal e links simbólicos. |
| **M3 · Show e Painel** | Sessões, `show`, Painel com lista de Itens, atualização ao vivo e fixar. **🦀 Vini:** visualizador de imagem e de Markdown. |
| **M4 · Conteúdo isolado** | Origem Conteúdo, CSP sandbox, Links assinados, HTML/SVG, `--allow-net`. |
| **M5 · Visualizadores ricos** | PDF, 3D e vídeo/áudio, todos sob demanda. |
| **M6 · Pontes** | Proxy por origem, remoção de cookies, WebSocket, lista de negação, expiração. |
| **M7 · Explorador e download** | Árvore e download. **🦀 Vini:** zip em streaming com limites e exclusões. |
| **M8 · Instaladores** | `install-service`, `install-serve`, `install-agent` para Claude, Codex e Hermes, e auditoria. |

## 11. Testes de aceitação de segurança

Todos são obrigatórios antes de chamar a v1 de pronta:

- [ ] `../`, link simbólico para fora da Raiz e corrida de troca de link (TOCTOU) não vazam arquivos.
- [ ] Itens da Lista de bloqueio somem do explorador, do show, do download e do zip.
- [ ] Um HTML publicado não lê o Painel, não chama a API e não lê nem escreve o cookie, nem aberto numa aba solta.
- [ ] Um dev server na Ponte não recebe o cookie e não consegue sobrescrevê-lo (*cookie tossing*).
- [ ] POST e WebSocket com `Origin` errado ou sem CSRF são recusados (incluindo CSWSH).
- [ ] O redirect de uma Ponte para outra porta ou host não é seguido.
- [ ] Porta não anunciada, porta da lista de negação e porta de outro uid são recusadas.
- [ ] Um cabeçalho `Tailscale-User-Login` forjado não autentica.
- [ ] Sessão expirada e Link assinado vencido são recusados, e o Painel aberto renova o link.
- [ ] O zip respeita os limites e não segue links.
- [ ] Um processo de outro uid não publica pelo socket de controle.

## 12. Em aberto

- Se o `tailscale serve` remove cabeçalhos `Tailscale-User-*` enviados pelo próprio cliente. Verificar no M2. Não bloqueia nada, porque esses cabeçalhos não autenticam.
- Estratégia de nomes de origem: porta do `serve` por origem (padrão) ou hostnames separados, se a tailnet permitir. Decidir no M4.
- Hook `PostToolUse` opcional para o Claude Code mostrar automaticamente arquivos gravados: comportamento exato no M8.
