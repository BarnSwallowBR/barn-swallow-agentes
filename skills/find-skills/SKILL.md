---
name: find-skills
description: 'Encontrar e escolher skills do hub Barn para uma tarefa: índice das skills e como descobrir e carregar. Use quando precisar saber que skill existe ou qual usar.'
---
# find-skills

Como descobrir e carregar skills do hub.

## Ferramentas
- `buscar` (MCP barn): busca em agentes, skills e documentos.
- `ler_skill` (nome): carrega a SKILL.md completa de uma skill.
- `ler_arquivo` (skill, caminho): lê arquivos auxiliares.
- `ler_documento` (nome): carrega documentos de contexto (`cultura`, `marca`).

## Índice do hub
- Processo/superpowers: `using-superpowers`, `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `receiving-code-review`, `finishing-a-development-branch`, `using-git-worktrees`, `writing-skills`, `diagnosing-superpowers`.
- Dev/qualidade: `bootstrap-projeto`, `mudanca-minima`, `context7-docs`, `graphify-codigo`, `rtk-tokens`, `verificar-ui-navegador`, `politica-capacidade`.
- Design: `ui-ux-pro-max`.
- Engenharia reversa: `reverse-engineer-anything`, `rea-analysis-optimization`, `rea-changelog-update`, `rea-ci-tests-audit`, `rea-tool-design`.
- Segurança: `revisao-seguranca`.
- Conteúdo/marketing: `copywriting-barn`, `instagram-carrossel`, `linkedin-b2b`, `google-business`, `metricool-publicar`, `google-drive-salvar`, `analise-de-resultados`, `conteudo-pessoal`.
- CRM: `analisar-cliente` (específica do projeto CRM).
- Comunicação: `caveman`.
- Manutenção: `atualizar-hub`.

## Quando usar
- Carregue a skill pelo nome com `ler_skill` antes de executar.
- Se nenhuma skill servir, siga as instruções do agente e de `using-superpowers`.
- Skills globais do ambiente podem coexistir; priorize a do hub quando houver.
