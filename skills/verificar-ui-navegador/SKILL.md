---
name: verificar-ui-navegador
description: 'Verificar interface de verdade no navegador (agent-browser/Chrome DevTools MCP ou equivalente): teclado, foco, console, rede, responsivo. Use em mudanças de UI.'
---
# verificar-ui-navegador

- Verifique a UI rodando de verdade: navegação por teclado, foco visível, contraste, estados (vazio, erro, loading), console e rede sem erros, layout em 360px e desktop.
- Use o navegador/DevTools MCP disponível (agent-browser, Chrome DevTools) ou o servidor local.
- Abra a página, interaja com o fluxo principal e capture erros de console/rede. Não confie só em leitura de código.
- Não envie segredos; não mexa em produção.
- Reporte o que foi verificado e o que não deu para verificar.
