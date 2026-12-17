---
name: rtk-tokens
description: 'Economizar tokens em comandos mantendo acesso à saída original (estilo RTK): saída curta, filtros e recuperação do original. Use em comandos com muita saída.'
---
# rtk-tokens

- Prefira comandos com saída curta e útil: `--summary`, filtros, `head`/`tail` quando fizer sentido, contadores.
- Nunca perca o original: se filtrar, guarde a saída completa em arquivo temporário e diga onde está.
- Testes: use resumo (`test-summary`/tail) e, se falhar, leia só o trecho relevante.
- Não reduza saída que é payload (código, diff completo pedido, erro decisivo) — mostre literal.
- Combine com `caveman` no chat; código e log decisivo continuam literais.
