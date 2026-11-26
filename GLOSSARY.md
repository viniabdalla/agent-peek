# agent-peek

Previewer local que deixa Agentes de CLI mostrarem ao Operador, no navegador e pela tailnet, o que estão produzindo.

## Pessoas e processos

**Operador**:
A pessoa que abre o Painel no navegador, define a senha e instala o agent-peek.
_Evite_: usuário, cliente

**Agente**:
Um processo (LLM num harness, ou script) que publica Itens para o Operador ver.
_Evite_: bot, IA, harness (o harness é o programa que hospeda o Agente)

**Daemon**:
O processo único do agent-peek em uma máquina, que guarda Sessões e serve o Painel.
_Evite_: servidor, backend

## Conteúdo

**Sessão**:
O canal de um Agente: tem uma Raiz, uma lista de Itens, Pontes e uma URL estável.
_Evite_: canal, aba, workspace

**Sessão de login**:
A autorização de um navegador do Operador, criada pela senha e guardada num cookie.
_Evite_: sessão (sem qualificar), login

**Item**:
Uma coisa publicada numa Sessão: um arquivo, uma Ponte ou uma URL.
_Evite_: preview, artefato, publicação

**Publicar**:
O ato de um Agente pôr um Item numa Sessão (`show`).
_Evite_: enviar, compartilhar, subir

**Fixar**:
Congelar o Item exibido, e a revisão dele, para que novas publicações não troquem a tela.
_Evite_: travar, pin (no texto em português)

## Acesso

**Raiz**:
A pasta que uma Sessão pode ler: o repo da Sessão.
_Evite_: workspace, diretório base

**Raiz temporária**:
Um caminho exato fora da Raiz, liberado só porque um Agente o publicou, e que expira com a Sessão.

**Lista de bloqueio**:
Nomes e caminhos que nunca são exibidos nem baixados, mesmo dentro da Raiz.
_Evite_: denylist, blacklist, filtro

**Ponte**:
O acesso do Operador a um servidor local (por exemplo, um dev server) anunciado por um Agente.
_Evite_: túnel, proxy, port forward

**Lista de negação de portas**:
Portas locais que nunca viram Ponte, mesmo se anunciadas.

## Origens

**Painel**:
A interface confiável do agent-peek: login, explorador e lista de Itens.
_Evite_: dashboard, app, UI

**Conteúdo**:
A origem isolada onde é renderizado tudo o que vem de bytes não confiáveis.
_Evite_: sandbox (sozinho), viewer

**Link assinado**:
Uma autorização curta e limitada a um Item, que dá acesso ao Conteúdo sem cookie.
_Evite_: token, URL temporária
