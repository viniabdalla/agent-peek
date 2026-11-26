# agent-peek

Previewer local e ponto a ponto para agentes de CLI (Claude Code, Codex, Hermes e qualquer harness com shell ou MCP).

O agente roda `agent-peek show <arquivo|url|porta>` e você vê o resultado no navegador, ao vivo, pela sua tailnet: HTML, imagens, PDF, Markdown, código, 3D (glb/gltf/stl/obj), vídeo e dev servers locais. Tem explorador de arquivos do repo, download e acesso protegido por senha.

- Escrito em Rust (axum + tokio), em um binário único.
- Servido só na tailnet via `tailscale serve`, sem nuvem e sem Vercel.
- Somente leitura, limitado ao repo da sessão.

**Estado:** spec em andamento. Ainda não há código.
