# Ferramentas do MCP do Marketing Para Todos

Servidor: `https://marketingparatodos.com.br/api/mcp` (Streamable HTTP). Autenticação: OAuth 2.1 com registro dinâmico de cliente (PKCE S256) ou chave de agente em `Authorization: Bearer`. Uma empresa por conexão. As ferramentas que aparecem dependem dos escopos da conexão.

## Escopos

`workspace:read` (sempre), `plan:create`, `news:create`, `post:create`, `post:generate`, `post:schedule`, `post:publish`, `post:manage_scheduled`, `article:generate`, `article:edit`, `article:schedule`, `article:publish`, `article:publish_direct`, `post:publish_direct`, `brand:propose`, `idea:create`, `approval:chat`, `article:delete`, `post:delete`, `video:read`, `video:create`.

Recomendado para as receitas: `workspace:read`, `post:create`, `post:generate`, `idea:create`, `news:create`, `brand:propose`, `article:edit` (opcional, para criar artigo em rascunho), `post:delete` e `article:delete` (só para limpeza). Evite `post:publish_direct`, `article:publish_direct` e `approval:chat`.

## Leitura (usadas pelas receitas)

| Ferramenta | Para quê |
|---|---|
| `marketing_workspace_summary` | Marca, canais, fila de atenção e posts recentes |
| `marketing_list_channels` | Redes e saúde da conexão: `ok`, `expiring`, `needs_reconnect` |
| `marketing_brand_profile` | DNA da marca: tom, público, palavras-chave, palavras a evitar, CTAs, estilo visual, cores |
| `marketing_list_brand_voc` | Voz do cliente: dores, objeções e frases reais |
| `marketing_list_brand_learnings` | Aprendizados da marca (ativos ou aposentados) |
| `marketing_calendar` | Posts agendados ou aprovados nos próximos N dias (`days`, `platform`) |
| `marketing_queue_next_slots` | Fila de horários fixos e próximos horários livres |
| `marketing_best_times` | Melhores dias e horários por rede, com dados reais |
| `marketing_seasonal_dates` | Datas sazonais e locais (`days`, `segment`) |
| `marketing_list_ideas` | Banco de ideias de conteúdo |
| `marketing_list_posts` | Posts por `status`, `platform`, `query`, `page`, `limit` (até 50) |
| `marketing_get_post` | Um post inteiro |
| `marketing_post_metrics` | Métricas dos posts publicados nos últimos N dias |
| `marketing_carousel_analytics` | Desempenho de carrosséis (`period`, `platform`, `sort`, `limit`) |
| `marketing_news_shortlist` | Pauta do dia de notícias RSS |
| `marketing_attention_queue` | O que aguarda aprovação ou falhou (somente leitura aqui) |
| `marketing_list_articles` | Artigos do blog (`status`, `query`, `page`, `limit`) |
| `marketing_get_article` | Um artigo inteiro |
| `marketing_proactive_status` | Estado do Modo Proativo |
| `marketing_pending_action_requests` | Pedidos que aguardam uma pessoa (só leitura aqui) |
| `marketing_list_video_projects`, `marketing_get_video_project` | Projetos de vídeo (exigem `video:read` e módulo de vídeos liberado) |

## Escrita permitida nas receitas (sempre rascunho)

| Ferramenta | Para quê | Escopo |
|---|---|---|
| `marketing_create_draft_post` | Rascunho de post com legenda, hashtags sem `#`, imagens (até 10; 2 ou mais viram carrossel), vídeo, `externalId` | post:create |
| `marketing_generate_post` | Gera legenda, hashtags e imagem com o DNA da marca; gasta créditos de IA | post:generate |
| `marketing_update_draft_post` | Corrige post ainda não aprovado | post:create |
| `marketing_request_post_media_upload` | URL de envio para imagem em arquivo | post:create |
| `marketing_create_daily_news` | Notícia do dia como rascunho editorial | news:create |
| `marketing_save_idea`, `marketing_update_idea` | Banco de ideias | idea:create |
| `marketing_add_local_date` | Data local no calendário sazonal | idea:create |
| `marketing_start_content_plan` | Proposta de plano semanal, aguarda aprovação humana | plan:create |
| `marketing_content_plan_status` | Andamento do plano | plan:create |
| `marketing_create_article` | Artigo em rascunho a partir de texto pronto | article:edit |
| `marketing_add_brand_voc` | Registra fala real de cliente | idea:create |
| `marketing_add_brand_learning` | Registra aprendizado confirmado | idea:create |
| `marketing_propose_brand_update` | Propõe mudança no DNA; vale só após aprovação no app | brand:propose |
| `marketing_delete_posts`, `marketing_restore_posts` | Lixeira de posts (só rascunhos e falhas, até 100) | post:delete |
| `marketing_delete_articles`, `marketing_restore_article` | Lixeira de artigos (só rascunhos e falhas) | article:delete |
| `marketing_create_video_project` | Projeto de vídeo em rascunho; não gera vídeo nem gasta nada | video:create |

Se uma ferramenta não aparece, a conexão não tem o escopo dela.

## Proibidas em todas as receitas

`marketing_publish_post`, `marketing_schedule_post`, `marketing_request_publish_post`, `marketing_request_schedule_post`, `marketing_request_retry_post`, `marketing_request_update_scheduled_post`, `marketing_request_cancel_scheduled_post`, `marketing_request_replace_scheduled_post`, `marketing_publish_article`, `marketing_schedule_article`, `marketing_request_publish_article`, `marketing_request_schedule_article`, `marketing_decide_action_request`, `marketing_decide_plan_task`.

## Regras de rede úteis

- Instagram e TikTok exigem imagem ou vídeo.
- No Instagram e no TikTok o link na legenda não é clicável: use "link na bio".
- Threads aceita até 500 caracteres.
- Em Reels, informe `instagramReelThumbOffsetMs` para a capa não ficar preta.
- `marketing_create_draft_post` aceita `externalId` para idempotência (repetir devolve o mesmo post).
