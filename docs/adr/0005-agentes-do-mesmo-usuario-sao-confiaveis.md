# Agentes no mesmo usuário Linux são confiáveis (risco aceito)

O daemon roda no usuário do Operador e guarda o hash da senha, a chave HMAC e as Sessões de login em `~/.local/share/agent-peek/`. Um Agente malicioso nesse usuário consegue ler esses dados e forjar acesso. Aceitamos o risco na v1: esse mesmo Agente já lê os arquivos e as chaves do Operador diretamente, sem o agent-peek, e então o agent-peek não amplia o que ele alcança. A senha protege contra a tailnet e contra conteúdo no navegador, que são o risco real.

## Considered Options

- **Daemon num usuário de sistema separado**: isola os segredos, mas exige liberar cada repo por permissões e complica a instalação. Fica para uma versão futura, se o cenário mudar (máquina compartilhada, Agentes de terceiros).
