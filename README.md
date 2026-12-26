# Hortifruti Paraíso — App da loja

Catálogo instalável (PWA) do **Hortifruti Paraíso**, no Jardim Paraíso, São João de Meriti/RJ.
O cliente monta o pedido no app, envia pelo WhatsApp da loja e **retira na loja** (somente retirada).

- Endereço: Rua José Carlos Vieira, 183, Jardim Paraíso, São João de Meriti/RJ
- WhatsApp da loja: 21 99477-9176
- Horário: a confirmar
- CNPJ: 64.423.425/0001-96

> **Prévia para aprovação** — preços e dados conforme lista passada pela loja em 26/12/2026.

## Como funciona

- `index.html` — catálogo com busca, categorias (Frutas, Legumes, Verduras), carrinho e total
- Pedido enviado para o WhatsApp da loja com itens, quantidades e total pré-preenchidos
- QR Pix estático (sem valor fixo) + botão para copiar o código Pix
- Botão "Como chegar" abrindo a rota no Google Maps
- `manifest.webmanifest` + `sw.js` — instalação na tela inicial do celular (Android/iPhone)

## Publicação (GitHub Pages)

1. Repositório público com os arquivos na branch `main`, na raiz.
2. Em **Settings → Pages**, selecionar a branch `main` e a pasta raiz (`/ (root)`).
3. O app fica em `https://junfreitas9-a11y.github.io/hortifruti-paraiso-app/`.
