# Rust no backend, JS vanilla embutido no front

O backend é Rust (axum + tokio), por escolha do Operador, que quer aprender Rust com este projeto, e porque é onde Rust rende mais: segurança de caminhos, sockets e um binário único. O front é HTML/JS vanilla embutido no binário. Os visualizadores que importam (three.js, pdf.js) já são JavaScript, e Leptos/WASM adicionaria complexidade de build sem ganho para eles. As bibliotecas vão empacotadas, sem CDN em tempo de execução, então funcionam offline na tailnet.
