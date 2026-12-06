# Onde paramos (06/12/2026) — ramo `visual-novo`, NÃO publicado

- Novo visual chique da vitrine (referência: vídeo estilo loja on-line), rosa claro + champanhe, logo e borboleta oficiais, 2 fontes (Poppins + Lora itálico, em assets/fonts).
- Catálogo do Quero Comprar dentro da vitrine: lê produtos/cores/categorias/lojas do Supabase "Quero Comprar" (yijwqrrrelkairtibrtt, reativado em 06/12) e grava o pedido pela função qc_place_order.
- Ao finalizar, o pedido vai para o WhatsApp central do Bella Atendimento (5521971471281, campo opcional `contato.atendimento` no config).
- Se mudar o <script>, recalcular o sha256 na meta CSP.

## Falta
1. Revisar prints no celular (borboleta no pedestal, barra de navegação) e mostrar a prévia à dona.
2. Com aprovação: no banco Quero Comprar, preencher o WhatsApp das lojas (sem isso a loja não aparece para pedir), ligar "entrega" nas lojas e desativar Jardim Maravilha.
3. Cadastrar produtos com foto na área da loja do Quero Comprar (hoje só 1 produto).
4. Publicar no bellamix10.com.br só depois do ok (merge do `visual-novo` no `main`).

## Retorno da dona (06/12, 03:48) — REFAZER o visual
- Achou o visual atual brega, com "cara de IA", pouco profissional e com pouco contraste.
- Quer o layout parecido com o do Bella Anjo (e o do app da ORLA): seguir `docs/design-system/00-valores.md` do Bella Anjo
  (fundo #FBF7F8, cartões brancos, texto #26191F, ação #C2346F, título #8F1F55, fonte do aparelho, vidro só nas barras, contraste mínimo 4,5:1).
- Tirar: texto 3D, pedestal, pérolas, faixa correndo, letra itálica decorativa, excesso de dourado.
- Manter: logo e borboleta oficiais, catálogo, sacola, retirada/entrega e pedido para o Bella Atendimento (a lógica do script pode ser reaproveitada).
- Pedir à dona um print do app da ORLA (não está no GitHub).
