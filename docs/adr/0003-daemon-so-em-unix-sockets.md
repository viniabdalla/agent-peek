# O daemon só escuta em unix sockets

O daemon não abre porta TCP, nem em `127.0.0.1`. O controle (publicação) usa um socket `0600` numa pasta `0700`, e a web usa sockets entregues ao `tailscale serve unix:<caminho>`. Um listener em loopback seria alcançável por outros usuários da máquina e por páginas abertas no navegador local (CSRF contra localhost). Nele, cabeçalhos como `Tailscale-User-Login` também podem ser forjados.

## Consequências

- `SO_PEERCRED` dá uid e pid de quem publica: outros usuários são recusados e a Sessão é derivada do chamador.
- Sandboxes que bloqueiam sockets impedem o CLI de publicar. Ver o ADR 0004.
