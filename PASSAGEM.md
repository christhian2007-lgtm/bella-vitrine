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
