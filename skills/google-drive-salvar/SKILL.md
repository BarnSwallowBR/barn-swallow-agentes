---
name: google-drive-salvar
description: 'Salvar imagens aprovadas e legenda no Google Drive: pasta por data/tema, numeração, compartilhamento e fallback. Use ao salvar post aprovado no Drive.'
---
# google-drive-salvar

Use a ferramenta do Google Drive conectada no ambiente que consiga criar arquivos.

## Regras
1. Crie a pasta do post:
   - davinci: `Barn Swallow/Posts/AAAA-MM-DD - <tema curto>`
   - gutenberg: `Rocha Junior/Posts/AAAA-MM-DD - <tema curto>`
2. Salve as imagens aprovadas como `01.png`, `02.png`... na ordem dos slides e um `legenda.txt` com legenda e hashtags.
3. Deixe as imagens com compartilhamento "qualquer pessoa com o link pode ver" (o Metricool precisa desse acesso).
4. Se a ferramenta do Drive só permitir ler/buscar (sem criar), avise em uma linha "Não consegui salvar no Drive daqui: salve as imagens manualmente." e siga para a publicação usando as imagens da conversa.
