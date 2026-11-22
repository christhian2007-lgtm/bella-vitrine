# Vitrine Bella Mix

Site público da Bella Mix (sem login). O conteúdo fica em `config.json` e é atualizado pelo botão **Publicar**
da tela Marketing › Vitrine Bella Mix do Bella Anjo (só ADM Master). Este site não acessa o Bella Anjo.

## Segurança
`index.html` tem uma política de segurança (CSP) que só deixa rodar o script desta página (pela "impressão digital" sha256)
e só fala com o próprio site e o Supabase do Bella Anjo. **Se mudar o script, recalcule o sha256 na meta CSP**,
senão a página para de funcionar.
