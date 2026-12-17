---
name: analisar-cliente
description: 'Análise profunda da presença digital de um cliente/prospect do CRM da Barn Swallow e salvamento no Postgres do CRM. Específica do projeto CRM; use quando pedirem analisar cliente, site e redes sociais no CRM.'
---
# Skill: analisar-cliente

Análise profunda da presença digital de um cliente/prospect do CRM da Barn Swallow, salva no Postgres do CRM.

> **Específica do projeto CRM.** Não use esta skill fora do repositório do CRM.

## Configuração (leia antes do passo 1)

Os caminhos abaixo são relativos à raiz do CRM. Defina antes de rodar qualquer script:

```bash
export CRM_DIR="${CRM_DIR:-$PWD}"                       # ajuste para a raiz do CRM (Next.js)
export SKILL_SCRIPTS="${SKILL_SCRIPTS:-$CRM_DIR/.claude/skills/analisar-cliente/scripts}"
export NODE_BIN="${NODE_BIN:-node}"                      # precisa de Node >= 20 (top-level await)
export CRM_BASE_URL="${CRM_BASE_URL:-https://crm.barnswallow.com.br}"
```

- Se os scripts não existirem em `$SKILL_SCRIPTS`, copie-os de `scripts/` desta skill (leia com `ler_arquivo`) para um diretório local da sessão e aponte `SKILL_SCRIPTS` para ele.
- O `AUTOMACOES_API_SECRET` vive na tabela `Configuracao` do Postgres do CRM, não em `.env`. Exporte uma vez por sessão:

```bash
export AUTOMACOES_API_SECRET="${AUTOMACOES_API_SECRET:-$(<comando do Postgres do projeto> -tAc \
  "SELECT valor FROM \"Configuracao\" WHERE chave='AUTOMACOES_API_SECRET'")}"
```

Descubra o comando do Postgres pelo próprio projeto (variáveis `DATABASE_URL`/`.env`, `docker compose`, serviço do banco). Se não for possível obter o segredo, pare e peça ao usuário. O script também aceita `AUTOMACOES_API_SECRET` em `CRM/.env` ou `CRM/.env.local`.

## O que essa skill faz

O CRM tem uma análise automática no botão "Analisar cliente" (`src/lib/analiseProfundaIA.ts` + `src/lib/cnpj.ts`), via OpenRouter. Esta skill faz o mesmo tipo de análise **com você** (busca/fetch na web) abrindo site e perfis sociais de verdade — útil quando a versão automática não acha nada ou quando se quer investigação mais a fundo.

Os dois caminhos salvam no mesmo lugar e formato (`AnaliseProfundaResultado`).

Fluxo: buscar cliente no CRM (ou tratar como prospect novo) -> descobrir/confirmar canais -> consultar CNPJ (se houver) -> analisar cada canal -> cruzar cadastro com o observado -> montar relatório em PT-BR -> salvar pela API via `scripts/salvar-analise.mjs` -> confirmar `CONFIRMADO_NO_CRM`.

> **Fonte única: o banco.** A análise é salva só no Postgres do CRM. O espelho em arquivo (`CLIENTES/<slug>/AUDITORIA.md`) está desligado por padrão — não gere nem procure esse arquivo. Só volta a ser escrito se `AUDITORIA_MD_ATIVA=true` na Configuracao do CRM.

## Passo 1 — identifique o cliente (sempre primeiro)

A partir de `$CRM_DIR`:

```bash
"$NODE_BIN" "$SKILL_SCRIPTS/buscar-cliente.mjs" "<nome ou empresa>"
```

Chama `GET /api/automacoes/clientes/buscar` e retorna clientes/leads que combinam (nome ou empresa, case-insensitive).

- **Match claro e usuário confirma que é o mesmo cliente**: use o `id` como `clienteId` no passo 4. Reaproveite campos sociais já cadastrados (`website`, `instagram`, etc.).
- **Sem match, ou prospect novo**: **não case só pelo nome** (já houve perda de dados mesclando clientes pelo nome; ver `CRM/CLAUDE.md`, "Filesystem integration"). Prossiga como prospect novo: no passo 4 envie `nome`/`empresa`/`cidade` em vez de `clienteId`; o CRM cria um Cliente (`status: LEAD`). Só marque como existente com confirmação explícita.

## Passo 1.5 — consulte o CNPJ (se houver)

Se houver `documento` (CNPJ, 14 dígitos) ou você descobrir o CNPJ na pesquisa (rodapé do site, busca "<empresa> CNPJ"), consulte via BrasilAPI (gratuito, sem chave):

```bash
curl -s "https://brasilapi.com.br/api/cnpj/v1/<14 digitos, so numeros>"
```

Retorna razão social, nome fantasia, situação cadastral, data de abertura, natureza jurídica, capital social, porte, CNAE, Simples Nacional, sócios (QSA), endereço e telefones. Guarde para o passo 4 (`resultado.cadastro`) e insights. Se só houver CPF ou nenhum documento, pule — não há cadastro público equivalente para CPF.

## Passo 2 — descubra os canais (se ainda não souber as URLs)

Se o cliente já tem `website`/`instagram`/`facebook`/`tiktok`, comece por eles. Senão, busque na web pelo nome da empresa (+ cidade) para achar: site oficial, Instagram, Facebook, TikTok.

Se um canal genuinamente não existir, registre isso explicitamente — não invente URL nem deixe em branco sem explicação.

## Passo 3 — analise cada canal

**Isso é o cerne da skill. Seja honesto sobre o que dá para observar de verdade.**

### Site
Acesse a home (e 1-2 páginas internas relevantes: contato, sobre, produtos/serviços). Avalie:
- HTTPS ativo?
- Título e meta description descritivos?
- Informação de contato visível (telefone, e-mail, WhatsApp, endereço)?
- CTA claro (comprar, agendar, pedir orçamento)?
- Páginas essenciais existem (sobre, contato, produtos/serviços)? Alguma quebrada (404)?
- Responsivo/mobile-friendly (meta viewport, layout não só desktop)?

### Instagram / Facebook / TikTok
Tente abrir o perfil público. **Essas plataformas frequentemente bloqueiam acesso automatizado** (login wall, captcha, render só via JS). Quando acontecer:
- Marque o canal como inacessível — não invente seguidores, frequência ou qualidade de conteúdo que não viu.
- Registre a limitação explicitamente ("Perfil público existe, mas o conteúdo não pôde ser carregado automaticamente — recomenda-se revisão manual").
- Dado vindo de snippet de busca pode ser usado, citando que veio de snippet, não de visita direta.

Quando o fetch funcionar de verdade (bio, posts, links), avalie: bio completa com contato/link, consistência visual, atividade recente aparente, uso de CTA.

### Canal que não existe
Diga claramente e recomende criar — é um ponto de melhoria válido.

### Cruzando cadastro com o observado (insights)
Se consultou CNPJ no passo 1.5, compare com o observado (nome, e-mail, telefone) e liste achados de negócio reais, não genéricos. Exemplos:
- E-mail cadastrado é de contador/terceiro (domínio de escritório de contabilidade) em vez da empresa.
- Capital social muito baixo para o porte aparente (loja física, equipe, catálogo, B2B).
- Sócio com entrada recente pode indicar sucessão/reestruturação — mencione, não afirme.
- CNAE não bate com a atividade real observada.
- História no site ("30 anos") vs. data de abertura do CNPJ atual — registre a diferença, sem afirmar.
- Simples Nacional e coerência com porte/faturamento aparente.

Só inclua insight quando houver os dois lados (cadastro E observação online).

## Passo 4 — monte o resultado e salve no CRM

> **REGRA OBRIGATÓRIA:** nunca escreva arquivo de auditoria à mão e nunca considere a tarefa concluída sem confirmação do banco. A tela web lê o Postgres. A única forma válida de concluir é executar `scripts/salvar-analise.mjs` e receber `CONFIRMADO_NO_CRM` com `clienteId` e `analiseId`. Sem isso, informe erro e não diga que a análise apareceu no CRM.

### Destino obrigatório
Uma execução só está completa quando o resultado está no Postgres do CRM como novo registro `ClienteAnalise` com `resultado.tipo = "profunda"`. Não escreva Markdown em lugar nenhum. A API é a fonte única do salvamento.

Monte um objeto `AnaliseProfundaResultado` (definido em `CRM/src/lib/analiseProfunda.ts`):

```json
{
  "tipo": "profunda",
  "termoBusca": "Empresa X Sao Paulo",
  "geradoEm": "2026-07-10T18:00:00.000Z",
  "cadastro": {
    "cnpj": "01507704000118",
    "razaoSocial": "EMPRESA X LTDA",
    "nomeFantasia": "Empresa X",
    "situacaoCadastral": "ATIVA",
    "dataInicioAtividade": "1996-10-22",
    "naturezaJuridica": "Sociedade Empresaria Limitada",
    "capitalSocial": 10000,
    "porte": "MICRO EMPRESA",
    "cnaePrincipal": "Comercio varejista (4722902)",
    "cnaesSecundarios": [],
    "simplesNacional": { "optante": false, "dataOpcao": "2010-01-01", "dataExclusao": "2012-12-31" },
    "socios": [{ "nome": "FULANA DE TAL", "qualificacao": "Socio-Administrador", "dataEntrada": "2025-05-06" }],
    "endereco": "Av. Exemplo 123, Sao Paulo - SP, 01000-000",
    "telefones": ["1133334444"]
  },
  "canais": [
    {
      "canal": "website",
      "status": "encontrado",
      "url": "https://exemplo.com.br",
      "resumo": "Site simples, sem HTTPS, sem informacao de contato visivel na home.",
      "pontosFortes": ["Design limpo"],
      "pontosDeMelhoria": ["Ativar HTTPS", "Adicionar telefone/WhatsApp visivel no topo"]
    },
    {
      "canal": "instagram",
      "status": "inacessivel",
      "url": "https://instagram.com/exemplo",
      "resumo": "Perfil publico existe mas o conteudo nao pode ser carregado automaticamente.",
      "pontosDeMelhoria": ["Revisar manualmente frequencia de posts e bio"],
      "limitacaoAnalise": "Instagram bloqueou o fetch automatizado (login wall)."
    },
    {
      "canal": "tiktok",
      "status": "nao_encontrado",
      "resumo": "Nenhum perfil de TikTok encontrado.",
      "pontosDeMelhoria": ["Criar perfil no TikTok, publico jovem da regiao e ativo la"]
    }
  ],
  "pontosDeMelhoria": [
    "Ativar HTTPS no site",
    "Adicionar contato visivel no site",
    "Criar perfil no TikTok"
  ],
  "insights": [
    "Socia entrou na sociedade em 06/05/2025 - pode indicar sucessao/reestruturacao recente.",
    "Capital social (R$ 10.000) destoa da operacao aparente (loja fisica + presenca B2B)."
  ],
  "resumoGeral": "Empresa tradicional, ativa, com presenca digital basica mas com falhas tecnicas simples de corrigir; sinais de transicao de gestao recente valem acompanhamento."
}
```

`status` de cada canal: `"encontrado"` | `"nao_encontrado"` | `"inacessivel"`. `cadastro` é opcional (omita se não consultou/achou CNPJ). `insights` é opcional (`[]`). `pontosDeMelhoria` no nível raiz é a lista priorizada (top 5-8) que aparece em destaque — derive das listas por canal.

Salve rodando (a partir de `$CRM_DIR`):

```bash
echo '<json acima>' | "$NODE_BIN" "$SKILL_SCRIPTS/salvar-analise.mjs"
```

ou com arquivo: `"$NODE_BIN" "$SKILL_SCRIPTS/salvar-analise.mjs" --file /tmp/analise.json`.

Payload completo esperado pelo script (`resultado` é o JSON acima; o resto são irmãos no mesmo objeto):
- **Cliente existente**: `{ "clienteId": "<id do passo 1>", "resultado": {...}, "resumo": "<1-2 frases>" }`
- **Prospect novo**: `{ "nome": "Empresa X", "empresa": "Empresa X Ltda", "cidade": "Sao Paulo", "resultado": {...}, "resumo": "<1-2 frases>" }` — cria Cliente com `status: LEAD`.

O script chama `POST /api/automacoes/analise-profunda`, que cria o `ClienteAnalise` (ou o Cliente antes, se prospect novo), preenche campos sociais vazios e emite o evento `cliente.analise_profunda` para o n8n (se configurado). Resposta: `{ clienteId, analiseId, resumo }`.

O resultado fica em `/dashboard/clientes/<id>` ou `/dashboard/leads/<id>`, no card "Analise profunda de presenca digital".

Antes de responder ao usuário, confira no output do script:

```text
CONFIRMADO_NO_CRM clienteId=... analiseId=...
```

Essa linha só sai depois que a API devolve os IDs. Ausência = falha; informe o usuário e não diga que apareceu no CRM.

## Apresente o relatório ao usuário

Depois de salvar e confirmar, resuma em PT-BR: o que foi encontrado por canal, principais pontos de melhoria e limitações. Informe `clienteId`, `analiseId` e o link da página do cliente no CRM.

## Troubleshooting

- **"AUTOMACOES_API_SECRET nao encontrado"**: o segredo fica na tabela `Configuracao` do Postgres (Configuracoes -> Automacoes), não em arquivo. Exporte no shell (seção Configuração) ou coloque em `CRM/.env.local`/`CRM/.env`.
- **401 "Nao autorizado"**: o token não bate com o configurado no CRM (produção vs `.env.local` são independentes).
- **`SyntaxError: Unexpected reserved word` ou `MODULE_NOT_FOUND`**: Node antigo (<20) ou caminho de script errado. Use Node >= 20 (`$NODE_BIN`) e `$SKILL_SCRIPTS`.
- **Teste local**: `CRM_BASE_URL=http://localhost:3000` antes dos scripts, com `npm run dev` ativo. Só grava `AUDITORIA.md` se `AUDITORIA_MD_ATIVA=true` e `LEGADO_CLIENTES_DIR` estiver configurado.

## Arquivos auxiliares (leia com `ler_arquivo`)
- scripts/buscar-cliente.mjs
- scripts/lib/api.mjs
- scripts/salvar-analise.mjs
