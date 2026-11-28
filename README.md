# Mini site – Dra. Alessandra Oliveira (link da bio)

Site estático (HTML + CSS, sem JavaScript). A página inteira é o flyer, com áreas clicáveis invisíveis por cima.

```
alessandra-oliveira/
  index.html
  css/style.css
  assets/img/flyer.jpg   (flyer 941 x 1671, formato story 9:16)
  assets/img/logo.png    (favicon, gerado do logo)
  README.md
```

## WhatsApp
Configurado: `5521971900340` (55 + DDD 21 + número). Para trocar, procure esse número em `index.html` (2 lugares).

## Links configurados
| Área | Destino |
|---|---|
| Logo / nome | https://www.instagram.com/esteticadraalessandraoliveira/ |
| Siga no Instagram | https://www.instagram.com/esteticadraalessandraoliveira/ |
| Agende sua Avaliação | WhatsApp (wa.me) com mensagem pronta |
| Fale pelo WhatsApp | WhatsApp (wa.me) com mensagem pronta |
| Padre Miguel | RJ | Busca no Google Maps |

Mensagem pronta: "Olá! Vim pelo seu Instagram e gostaria de agendar um horário."

## Ver no computador
Dê dois cliques em `index.html` (abre no navegador). Ou, na pasta do projeto, rode `python3 -m http.server 8000` e acesse http://localhost:8000.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `linkbio`) e envie todos os arquivos desta pasta para a raiz (`index.html` na raiz).
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
4. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/linkbio/`. Use esse link na bio do Instagram.

## Publicar na Vercel
1. Crie conta em vercel.com e clique em **Add New → Project**.
2. Importe o repositório do GitHub (ou use `npx vercel` dentro da pasta).
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios. Clique em **Deploy**.
4. Você recebe um link `https://nome.vercel.app`. Pode conectar um domínio próprio em **Settings → Domains**.

## Editar links
Em `index.html`, cada área é uma tag `<a class="hit hit--...">`. Troque o `href`:
- `hit--logo` e `hit--insta` → Instagram
- `hit--agendar` e `hit--whatsapp` → WhatsApp
- `hit--local` → localização (pode colocar o link do seu endereço no Google Maps)

Para mudar a mensagem do WhatsApp, edite o trecho depois de `?text=` (precisa estar codificado em URL; use um codificador como urlencoder.org).

## Editar a posição das áreas
Em `css/style.css`, bloco "Posições em % da imagem". Cada linha tem `left`, `top`, `width`, `height` em % do flyer (941 x 1671 px):

- `left = x / 941 × 100`
- `top = y / 1671 × 100`
- `width = largura / 941 × 100`
- `height = altura / 1671 × 100`

Para visualizar as áreas enquanto ajusta, acrescente temporariamente no CSS:
`.hit{background:rgba(0,200,255,.4)}`

## Trocar o flyer
Substitua `assets/img/flyer.jpg` mantendo o formato 9:16. Se mudar as dimensões, atualize `width` e `height` da `<img>` em `index.html` e refaça as porcentagens.
