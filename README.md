# MIA Inteligência — site

Landing page estática (HTML/CSS/JS, sem build) publicada em https://mia-inteligencia.github.io/

```
index.html            página completa (estilos e scripts inline)
assets/               logo, persona e avatar da Mia, fotos de produto usadas nas telas de WhatsApp, og.png, favicon
assinaturas/img/      logo usado nas assinaturas de e-mail da equipe
.nojekyll             faz o GitHub Pages servir os arquivos como estão
```

## Editar

- Número e mensagem do WhatsApp: constante `WA` no `<script>` no fim do `index.html`.
- Conversa animada do topo: array `script` no mesmo bloco.
- Cores e fontes: variáveis em `:root` no topo do CSS.

Para ver localmente: `python3 -m http.server 8000` e abra http://localhost:8000.

## Assinaturas de e-mail

As assinaturas carregam o logo de
`https://mia-inteligencia.github.io/assinaturas/img/mia-logo-barra-2x.png`.
Não mude esse caminho, ou as assinaturas já em uso quebram.
