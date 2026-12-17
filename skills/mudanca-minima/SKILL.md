---
name: mudanca-minima
description: 'Entregar a menor mudança completa: reutilizar o que existe, não ampliar escopo, mudar só o necessário. Use antes de implementar qualquer mudança.'
---
# mudanca-minima

- Reutilize o que já existe (componentes, tokens, utilidades, padrões vizinhos). Não recrie.
- A menor mudança que resolve o problema por inteiro; nada de refatoração oportunista.
- Não amplie escopo, não troque biblioteca, ORM ou arquitetura sem pedido.
- Um escritor por arquivo; lockfiles e config compartilhada com responsável único.
- Leia o arquivo antes de editar; siga as convenções ao redor.
- Mudança em contrato, schema ou config exige atualizar doc e teste relacionado.
- Se algo maior for necessário, avise e proponha antes de fazer.
