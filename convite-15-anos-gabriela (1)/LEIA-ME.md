# Convite 15 anos - Gabriela

Site estático (HTML + CSS + 1 imagem). Não precisa de servidor, banco de dados nem build.

## Estrutura
- index.html  → o convite completo
- assets/fundo-aquarela.jpg  → fundo aquarelado (troque por outra imagem de mesmo nome se quiser)
- assets/tailwind.css  → estilos já compilados (não depende de CDN)
- vercel.json  → configuração opcional

## Publicar grátis
**Vercel:** vercel.com → Add New → Project → arraste esta pasta (ou envie ao GitHub e importe). Framework: "Other". Sem build command.
**Netlify:** app.netlify.com/drop → arraste a pasta.
**GitHub Pages:** suba os arquivos num repositório → Settings → Pages → Deploy from branch (main / root).
**Cloudflare Pages:** Create project → Direct upload.

## Onde editar
No final do index.html, bloco <script>:
- PIX_KEY, WHATSAPP_NUMBER (somente números, com 55 + DDD), EVENT_DATE
O link do Google Maps está no botão "Localização" (procure por maps.app.goo.gl).
