# Conteúdo não confiável isolado por CSP sandbox, e não só por outra porta

Servir o HTML gerado por LLM numa porta diferente muda a origem JavaScript, mas é o **mesmo site**: cookies ignoram a porta (RFC 6265 §8.5) e `SameSite` não barra requisições entre portas. Por isso, todo conteúdo que vira DOM a partir de bytes não confiáveis (HTML, SVG, Markdown com HTML cru) recebe `Content-Security-Policy: sandbox allow-scripts`, sem `allow-same-origin`. A origem fica opaca mesmo numa aba solta, e o acesso é feito por Links assinados, não por cookie.

## Considered Options

- **Só outra porta**: insuficiente, pelos motivos acima.
- **Hostname separado**: o mais forte, mas depende do que a tailnet permite. Fica como possibilidade no M4, além do CSP sandbox, não no lugar dele.

## Consequências

- O Painel precisa de conferência exata de `Origin` e token CSRF em todo POST e WebSocket.
- Pontes não podem usar CSP sandbox (quebraria os apps), então o proxy remove o cookie do agent-peek nos dois sentidos.
