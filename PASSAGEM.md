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

## Referências enviadas pela dona (06/12, 03:51)
1. **Layout igual ao app da ORLA** (cardápio da Orla Pizzaria): barra de cima com logo + nome da seção + botão de busca;
   fileira de filtros (Tudo, Promoção, categorias, Favoritos); barra de abas embaixo em vidro (Início, Buscar, Favoritos, Sacola, Perfil);
   folha da sacola subindo de baixo; "Perfil" com capa, logo redonda, números (sabores, favoritos), texto e informações.
   Na Bella: cores do Bella Anjo (claro, rosa e vinho, alto contraste), não o azul da Orla.
2. **Produtos sempre 2 por linha** (grade de 2 colunas, cartões maiores com foto), em qualquer tela.
3. **Menu de vídeos** (referência: shopluanamontenegro.com, "Descubra cada detalhe em vídeo"):
   carrossel horizontal de vídeos em pé, cada um com etiqueta do produto (miniatura, nome, preço);
   ao tocar abre em tela cheia estilo Stories (tocar à direita = próximo, à esquerda = volta; aviso "Toque para navegar" na 1ª vez),
   botão de som, botões laterais (curtir, compartilhar, WhatsApp) e cartão do produto com "Adicionar à sacola".
   A dona vai mandar a ideia dos vídeos. Precisa decidir onde guardar os vídeos (Storage grátis do Supabase do Quero Comprar)
   e criar no Quero Comprar o cadastro de vídeo ligado ao produto (debater antes; migration só aditiva).

## Feito (06/12, manhã)
- index.html refeito no padrão Bella Anjo + estrutura da Orla: barra de cima com marca e busca, filtros (Tudo, Promoção, categorias, Favoritos),
  abas embaixo em vidro (Início, Buscar, Favoritos, Sacola, Perfil), produtos sempre 2 por linha, folha do produto com cores (igual ao Quero Comprar),
  sacola com retirada/entrega, Perfil com capa, números e lojas, vídeos estilo Stories (lidos de `videos` no config: url, capa, produto, titulo).
- Vidro dos botões no estilo enviado pela dona (linear-gradient #ffffff2e→#ffffff0d, borda #ffffff40, sombra interna + 0 8px 24px #00000040, blur 18px).
- Página de teste privada (dados de exemplo, pedido não gravado): https://claude.ai/artifact/TB5mX4JCWsAh5m1iViuThV

## Feito (06/12, 09h)
- "Favoritos" virou "Sobre nós" (filtro do topo e aba de baixo): página institucional com o texto da Bella Mix, Nossa história (vídeo mp4 toca na página; link do Instagram/YouTube abre fora), lojas, Instagram, WhatsApp e Clube.
- Perfil = área da cliente: Entrar / Criar conta; "Meu perfil" com nome, e-mail e telefone; "Meus favoritos" ficou dentro do Perfil.
  Usa o login (Supabase Auth) do Quero Comprar via fetch. Tabela `qc_customers` com RLS (cada cliente só o próprio cadastro):
  migration `quero-comprar/supabase/migrations/20261206_clientes_vitrine.sql` no ramo `vitrine-clientes` do Bella Anjo — AINDA NÃO APLICADA (aguarda ok).
  Também falta conferir no painel do Supabase se o cadastro por e-mail está liberado e com confirmação de e-mail.
- Vídeos promocionais e destaques de preço (banner R$ 10,00, faixa de vantagens e "Ofertas da semana") só aparecem nas páginas ligadas no painel:
  `qc_storefront.settings.pages` ('tudo' ou id da categoria → {videos, prices}). Sem registro: Tudo ligado, categorias desligadas.
  Painel do Quero Comprar → Vitrine → seção "3b Páginas do catálogo" (ramo `vitrine-clientes`, não publicado).
  Fora dessas páginas o cartão mostra o preço normal, sem selo de oferta.

## Publicado (06/12, 09h30)
- Nova vitrine no ar (main). Bella Anjo (Clientes com meio de cadastro) e Quero Comprar (opções por página) publicados.
- Quero Comprar: lojas ativas com WhatsApp central 5521971471281, retirada e entrega ligadas; Jardim Maravilha desativada.
- Sincronização de clientes: cron 'bella-vitrine-clientes' a cada 10 min no Bella Anjo (bella_private.vitrine_sync).
- Pendências no painel do Supabase (dona): confirmação de e-mail, proteção de senha vazada, CAPTCHA (Turnstile) no cadastro/login.
