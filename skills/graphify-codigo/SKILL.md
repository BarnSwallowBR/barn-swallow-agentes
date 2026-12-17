---
name: graphify-codigo
description: 'Entender relações e impacto no código com grafo quando disponível (Graphify) e leitura direcionada. Use ao investigar chamadas, dependências e impacto de mudança.'
---
# graphify-codigo

- Se o Graphify/grafo do projeto existir, consulte-o para ver quem chama, quem depende e o que uma mudança afeta.
- Sem grafo: use busca direcionada (grep por símbolo, imports, rotas) e leia os arquivos vizinhos.
- Registre cobertura e limite do grafo quando estiver desatualizado.
- Antes de editar, identifique chamadores e contratos afetados.
