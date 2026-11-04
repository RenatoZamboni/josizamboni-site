# Site da Josi Zamboni

Página única e estática da mentoria de vida e carreira da Josi Zamboni. Não há etapa de build: o que está em `public/` vai ao ar exatamente como está.

## Estrutura

| Caminho | O que é |
|---|---|
| `public/index.html` | A página |
| `public/josi.jpg` | Foto da Josi (recorte da foto do casaco vermelho) |
| `public/assets/` | Símbolo da árvore (`arvore.svg`) e outras imagens |
| `public/_redirects` | Atalhos curtos: `/conversa`, `/programa`, `/whatsapp`, `/instagram`, `/linkedin`, `/recomendacoes` |
| `public/_headers` | Cabeçalhos de segurança e cache |
| `public/404.html` | Página de "não encontrado" |
| `public/robots.txt` | Permite indexação |
| `netlify.toml` | Diz à Netlify que a pasta publicada é `public` |
| `DEPLOY.md` | Passo a passo de publicação e de domínio |

## Como atualizar

Qualquer commit na branch `main` é publicado automaticamente em cerca de um minuto. Os arquivos `_redirects` e `_headers` funcionam tanto na Netlify quanto na Cloudflare Pages, então o repositório serve para as duas.
