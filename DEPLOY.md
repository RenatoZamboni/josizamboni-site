# Publicar o site da Josi

Resumo: o GitHub guarda os arquivos, a Netlify publica de graça a cada commit e o domínio aponta para a Netlify. Custo total: só o domínio, cerca de R$ 40 por ano.

## 1. Repositório no GitHub (2 minutos)

1. Abra https://github.com/new
2. Nome sugerido: `josizamboni-site`. Pode ser privado; a Netlify publica a partir de repositório privado sem problema.
3. Não marque README, .gitignore nem licença. O repositório precisa nascer vazio.
4. Clique em "Create repository" e avise o nome. O Claude sobe os arquivos desta pasta e faz os commits seguintes.

## 2. Netlify (5 minutos)

1. Entre em https://app.netlify.com usando a conta do GitHub.
2. "Add new site" > "Import an existing project" > GitHub. Autorize e escolha o repositório `josizamboni-site`.
3. Configuração: branch `main`; "Build command" vazio; "Publish directory" `public`. O arquivo `netlify.toml` já diz isso, então basta conferir.
4. "Deploy". Em cerca de um minuto o site aparece num endereço do tipo `nome-aleatorio.netlify.app`.
5. Em "Site configuration" > "Change site name", troque para `josizamboni`. O endereço vira `josizamboni.netlify.app` e já serve para mostrar para a Josi antes do domínio.

## 3. Domínio (depois que a Josi aprovar o site)

1. Veja se está livre em https://registro.br/busca-dominio/?fqdn=josizamboni.com.br. Se estiver ocupado, avise para escolhermos outro (por exemplo `josizamboni.com`).
2. Registre no registro.br, em nome da Josi. O registro pede CPF ou CNPJ do titular [CONFIRMAR COM A JOSI, pendência 15].
3. Na Netlify, em "Domain management" > "Add a domain", informe `josizamboni.com.br`. A Netlify mostra quatro servidores DNS (nomes como `dns1.p0X.nsone.net`).
4. No painel do registro.br, abra o domínio, clique em "Alterar servidores DNS" > "Utilizar outros servidores DNS" e cole os quatro servidores da Netlify. Salve.
5. A propagação costuma levar de alguns minutos a algumas horas. Quando terminar, a Netlify emite o certificado HTTPS sozinha. Confira em "Domain management" > "HTTPS".

Alternativa, se preferir manter o DNS no registro.br: em "Editar zona" (modo avançado), crie um registro `A` para `@` apontando para o IP do balanceador da Netlify e um `CNAME` para `www` apontando para `josizamboni.netlify.app`. Os valores exatos aparecem na Netlify no momento de adicionar o domínio; confira lá antes de preencher.

## 4. Checklist antes de ir ao ar

A lista completa do que ficou de fora da página e como voltar a colocar cada item está no arquivo de pendências do projeto (`pendencias/2026-11-04-site-v2.md`).

- [ ] Foto: hoje é o recorte da foto do casaco vermelho (`public/josi.jpg`). Confirmar com a Josi que pode usar e trocar pelo ensaio quando houver.
- [ ] Os dados que dependem da Josi (preços, data da Roda, bairro do presencial, formas de pagamento, nome da formação sistêmica) ficam fora da página até ela confirmar. Depois entram.
- [ ] Número do WhatsApp confirmado (hoje: (11) 97338-2563) nos botões e em `public/_redirects`.
- [ ] Título, descrição e imagem de compartilhamento (Open Graph) preenchidos; favicon no lugar.
- [ ] Recomendações do LinkedIn só com autorização por escrito de cada pessoa. Para esconder os cards ainda pendentes: em `public/index.html`, no começo do CSS, na linha marcada "DEPOIMENTOS", troque `display:flex` por `display:none`. Quando alguém autorizar, troque no card dela `data-autorizacao="pendente"` por `data-autorizacao="ok"` e guarde o print do "sim".
- [ ] Testar no celular: botões do WhatsApp, menu, acordeão de perguntas.
- [ ] HTTPS ativo e `https://www.josizamboni.com.br` redirecionando para o endereço principal (a Netlify faz isso em "Domain management").
- [ ] Depois do domínio: adicionar `Sitemap: https://josizamboni.com.br/sitemap.xml` ao `robots.txt` e publicar o `sitemap.xml`.

## 5. Atualizações

Qualquer commit na branch `main` publica em cerca de um minuto. O Claude faz as alterações e os commits; o Renato só precisa aprovar o que vai mudar.

## 6. Atalhos do site (já configurados em `public/_redirects`)

| Endereço | Vai para | Onde usar |
|---|---|---|
| `/conversa` | WhatsApp com "quero agendar a conversa inicial" | botão principal do site; depois pode apontar para a agenda (Cal.com) |
| `/programa` | WhatsApp com "quero saber do Programa Novo Ciclo" | botão do Programa |
| `/whatsapp` | WhatsApp com "vim pelo seu site" | rodapé |
| `/instagram`, `/linkedin`, `/recomendacoes` | os perfis e a página de recomendações | rodapé e materiais impressos |

Para saber de onde vem cada cliente, a bio do Instagram e o LinkedIn usam links do WhatsApp com mensagens diferentes (estão no kit de textos).

## 7. Se preferir a Cloudflare Pages

Mesmo repositório. Em https://pages.cloudflare.com: "Create a project" > conectar o GitHub > "Build command" vazio e "Build output directory" `public`. Os arquivos `_redirects` e `_headers` funcionam igual. A diferença é que o domínio precisa ter o DNS na Cloudflare.

## 8. Medição

A Netlify Analytics é paga (US$ 9 por mês por site). Começar sem. Os atalhos acima e as mensagens diferentes do WhatsApp já dizem de onde cada pessoa veio. Se mais tarde fizer falta, escolhemos uma ferramenta leve e sem cookies.
