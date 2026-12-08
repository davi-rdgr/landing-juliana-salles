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
