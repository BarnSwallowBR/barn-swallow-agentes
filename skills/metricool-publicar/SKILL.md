---
name: metricool-publicar
description: 'Publicar post aprovado no Metricool: escolher a marca certa, agendar, imagens em ordem, createScheduledPost, draft/review e tratamento de erro. Use ao publicar no Metricool após aprovação.'
---
# metricool-publicar

Use as ferramentas do Metricool conectadas no ambiente (o hub não publica nada sozinho).

## Regras
1. `getBrandSettings` para achar a marca certa (blogId) e o fuso:
   - davinci: marca Barn Swallow (@barn_swallowbr).
   - gutenberg: marca do Instagram **@rochajunior.dev**. Nunca publicar na marca da Barn Swallow; se não aparecer, pare e avise que é preciso conectar o perfil.
2. Data: se o usuário disser dia e horário, use. Senão, publique agora: 5 minutos a partir do horário atual, no fuso da marca (Metricool não aceita horário no passado).
3. Imagens, em ordem de preferência:
   - no ChatGPT: imagens da conversa pelo campo `mediaFiles` do `createScheduledPost`, na ordem dos slides;
   - senão: links do Google Drive no campo `media`, na ordem dos slides;
   - senão: peça as imagens. Nunca publique sem imagem.
4. `createScheduledPost` com: providers `[{"network":"instagram"}]`, `instagramData.type` = "POST" (carrossel = várias imagens na ordem), `isAiGenerated` = true quando as imagens forem geradas por IA, `autoPublish` = true, legenda aprovada em `text`.
5. "rascunho" → `draft` = true. Revisão de alguém → `createScheduledPostForReview`.
6. Erro: mostre a mensagem do Metricool sem alterar o texto do post e diga o que falta.
7. Retorne o link `plannerUrl`, a data e a hora da publicação.
