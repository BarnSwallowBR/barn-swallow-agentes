---
name: atualizar-hub
description: 'Auditar e manter as skills e agentes do hub: achar duplicação, skills órfãs, desatualizadas ou específicas de máquina. Use ao revisar ou manter o hub.'
---
# atualizar-hub

Manutenção periódica do hub de agentes.

## Checklist
1. Listar agentes e skills (instruções do MCP + `buscar`).
2. Skills órfãs: sem referência em agente/instrução → anexar ou documentar.
3. Duplicação: mesma regra em vários agentes/skills → mover para a skill/documento canônico e apontar.
4. Skills específicas de máquina: paths fixos, containers, credenciais → parametrizar ou marcar como específicas do projeto.
5. Desatualizadas vs. upstream (superpowers, rea etc.): comparar e atualizar sem perder customização.
6. Descrições: cada skill/agente deve dizer o que faz e quando usar.
7. Documentos: `marca`/`cultura` anexados aos agentes certos (empresa × pessoal).
8. Verificar após mudança com `usar_agente` e `ler_skill`.

Não apague conteúdo sem substituir por referência equivalente.
