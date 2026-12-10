# Landing page — Juliana Coelho Salles

Site estático (HTML + CSS + JS puro, sem build). Abra `index.html` no navegador.

## Estrutura
- `index.html` — landing page
- `questionario.html` — questionário inicial
- `assets/` — fotos e logo (versão azul e branca)

## Pendências
- **Envio do questionário:** hoje o `submit` só mostra a tela de confirmação e monta o link do WhatsApp com a mensagem pronta. Falta mandar os dados para onde forem guardados (ver o `TODO` no fim de `questionario.html`). São dados de saúde: LGPD (dado sensível) e sigilo profissional.
- **Logo:** recortada de um print; trocar pelo arquivo original (SVG ou PNG grande) quando houver.
- **Efeitos de scroll** (palavras da frase, menu que aparece, linha do tempo, cards) usam CSS scroll-driven animations: funcionam em navegadores Chromium; no Firefox/Safari o conteúdo aparece sem animação.

## SEO
Já configurado: title e description com palavras-chave, Open Graph/Twitter (`assets/og-image.jpg`, 1200×630), favicons, `site.webmanifest`, dados estruturados JSON-LD (Person, MedicalBusiness com endereço, FAQPage), `robots.txt` e `sitemap.xml`. O questionário está com `noindex`.

**Antes de publicar:** troque `https://SEU-DOMINIO.com.br` pelo domínio real em `index.html`, `questionario.html`, `robots.txt` e `sitemap.xml`. O Open Graph e o canonical precisam de URL absoluta.

**Depois de publicar:**
1. Google Search Console: adicionar o domínio, enviar o `sitemap.xml` e pedir indexação da home.
2. Testar os dados estruturados em https://search.google.com/test/rich-results e a prévia de link em https://www.opengraph.xyz/.
3. Perfil da Empresa no Google (Google Meu Negócio) com o mesmo nome, endereço e telefone do site: é o que mais pesa para "psicóloga em Caxias do Sul".
4. Colocar o link do site na bio do Instagram, no LinkedIn e no perfil da Terappia.
