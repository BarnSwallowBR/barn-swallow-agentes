---
name: bootstrap-projeto
description: 'Iniciar ou organizar um projeto com documentação de harness: PRODUCT, AGENTS, CLAUDE e docs (architecture, design, onboarding, quality, setup). Use no início de projeto ou ao adotar projeto existente.'
---
# bootstrap-projeto

Cria ou atualiza a base de documentação do projeto. Preserva o que já existir e não inventa contrato.

## Documentos
- `README.md`: como entrar, rodar e testar.
- `PRODUCT.md`: problema, público, MVP, restrições, hipóteses e critérios de aceitação.
- `AGENTS.md`: comandos canônicos, regras e acordos curtos, apontando para os detalhes.
- `CLAUDE.md`: ponte curta para `AGENTS.md` (mesmas regras, sem duplicar).
- `docs/architecture.md`: estrutura, fronteiras e decisões.
- `docs/design.md`: direção visual, tokens e acessibilidade (WCAG AA).
- `docs/onboarding.md`: preparação local e primeiro fluxo.
- `docs/quality.md`: lint, tipos, testes, build, limites e evidências.
- `docs/setup.md`: versões, fontes, decisões e pendências.

## Regras
- `AGENTS.md` curto; detalhe mora no documento responsável.
- Preserve documentos canônicos existentes; registre o mapeamento.
- Mudança de comportamento, comando ou schema atualiza o documento responsável.
- Todo check precisa de comando reproduzível e resultado real.
- Não copie segredo nem configuração pessoal.

## Fluxo
1. Inspecione o que existe (produto, stack, instruções, checks).
2. Preencha lacunas sem sobrescrever contratos existentes.
3. Aponte pendências e limites.
