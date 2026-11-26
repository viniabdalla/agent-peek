# Local, ponto a ponto via Tailscale, sem nuvem

O agent-peek roda como daemon na própria máquina dos Agentes e é exposto só na tailnet por `tailscale serve`. Um deploy na Vercel (ou em qualquer nuvem) não enxerga os arquivos locais nem os dev servers. Seria preciso enviar cada byte para fora e criar uma superfície pública. O Tailscale já dá HTTPS, identidade de rede e alcance de qualquer aparelho do Operador.

## Consequências

- Cada máquina tem o seu daemon e o seu link. Um hub com várias máquinas fica para depois.
- O `tailscale serve` pode exigir `sudo tailscale set --operator=$USER` uma vez por máquina.
- Funnel (acesso público) está fora da v1.
