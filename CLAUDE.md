# Contexto do projeto — Diana Blum

> **Leitura obrigatória:** antes de qualquer tarefa, leia [`docs/CONTEXTO-IA.md`](docs/CONTEXTO-IA.md), contexto operacional central compartilhado entre as IAs, com responsabilidades, regras de negócio, metas, arquitetura, estado dos PRs, automações e checklist. Este arquivo é um ponto de entrada compacto.

Este arquivo é a memória de contexto do projeto para assistentes de IA, incluindo Claude. Leia-o antes de propor ou executar mudanças relacionadas à carreira, planejamento, metas ou gestão da Diana Blum.

## Objetivo atual: metas de janeiro de 2027

As metas abaixo foram definidas para o período de **01/01/2027 a 31/01/2027**. Use estes números e prazos como referência; não os altere sem orientação explícita.

### Metas de resultado

| Indicador | Meta | Prazo |
|---|---:|---|
| Shows realizados | 2 | Até 31/01/2027 |
| Lives realizadas | 2 | 1ª até 15/01; 2ª até 31/01 |
| Reels publicados | 2 | 1º até 15/01; 2º até 25/01 |

Detalhamento dos conteúdos:
- Reel 1: Diana cantando, destacando voz e talento.
- Reel 2: apresentação artística — quem é Diana Blum, seu estilo e sua proposta.

### Metas comerciais de Ronan

Metas por semana:
- 10 novos contatos com casas de shows/contratantes.
- 10 follow-ups com contatos anteriores.
- 2 propostas comerciais enviadas.

Meta mensal (4 semanas):
- 40 novos contatos.
- 40 follow-ups.
- 8 propostas enviadas.

Follow-up significa retomar contato com uma casa ou contratante já abordado. Proposta enviada não significa show fechado. Não contabilize contato repetido como novo contato.

### Responsabilidades

**Ronan**
- Empresariamento, prospecção de casas e contratantes.
- Contatos, follow-ups, negociações e envio de propostas.
- Acompanhamento até o fechamento.

**Diana**
- Realizar lives, gravar/publicar Reels.
- Preparar repertório e apresentações.

**Ambos**
- Revisar os indicadores semanalmente.
- Registrar entregas realizadas, pendências e próximos passos.

## Contexto do sistema de gestão

- Repositório: `adegacitta-ux/Diana-Blum`.
- O projeto possui um EPK público e um painel privado de gestão em `/gestao/`.
- O painel usa HTML/JavaScript em `gestao/index.html`, Firebase Authentication (Google) e Firestore.
- Módulos: Evolução, Prospecção, Agenda, Financeiro, Produção, Repertório e Metas.
- Coleções utilizadas: `casas`, `shows`, `despesas`, `producao`, `musicas` e `metas`.
- Preserve o histórico de 12 shows informado no contexto do projeto.
- Dados de metas de janeiro são persistidos no documento `metas/2027-01`.
- Firebase em uso: projeto `diana-blum-carreira`, na conta `ronancitta`. O projeto antigo `diana-blum-gestao` foi excluído.
- Conforme configuração informada por Ronan em 14/12/2026, as regras do Firestore permitem leitura e escrita em todas as coleções, inclusive `metas/2027-01`, somente para quatro contas Google autorizadas com e-mail verificado. Não listar e-mails neste repositório público.
- As regras atuais do Firestore não estão versionadas neste repositório. Esta tarefa é apenas documental: não alterar regras, autenticação nem código de acesso. Antes de qualquer mudança futura de permissões, confirmar no Firebase Console.

## Campanha dos 1.000 seguidores (dez/2026)

- Em 14/12/2026, o perfil `@a.diana.blum` tinha 886 seguidores. A meta mínima para Live própria é 1.000 seguidores com conta pública; meta de segurança: 1.020.
- Plano enviado à Diana por DM de `@ronancitta` e por e-mail em 14/12/2026. Prazo de duas semanas, até 28/12/2026, para responder e publicar o Reel de lançamento (“eu preciso de 114 pessoas”).
- O painel acompanha `instagram_seguidores` no documento `metas/2027-01`; o PR #12, já mesclado, consolidou a leitura de `data/instagram-seguidores.json` pelo painel. A medição é automática semanal; se a leitura falhar, o campo manual `instagram_seguidores` em `metas/2027-01` funciona como reserva.
- O trabalho de empresário é responsabilidade de Ronan. Não envolver Città Boteco nem contas do boteco, que também é da esposa; a alavanca pessoal definida é `@ronancitta`.

## Estado dos PRs — conferido na listagem completa do GitHub em 14/12/2026

- PR #22 — aberto: correção da consistência dos registros de 14/12/2026 (esta branch).
- PR #21 — aberto: direção estratégica da parceria profissional.
- PR #20 — aberto: acompanhamento objetivo da parceria e evolução.
- PR #19 — aberto: análise crítica e correção de contexto.
- PR #18 — mesclado: prévia do site em modelo de artista; substituiu o PR #16, fechado sem merge.
- PR #17 — mesclado: registro de prospecção de Rafa Stuart.
- PRs #15, #14, #13 e #12 — mesclados; o PR #12 consolidou evidências das metas e leitura de `data/instagram-seguidores.json`.
- PRs #11, #10 e #9 — mesclados.
- PR #7 — **mesclado**: conversão do EPK, sem depoimentos fictícios, orçamento por formato no WhatsApp e links reais do Instagram.
- PRs #6 e #5 — fechados sem merge; conteúdo de metas foi consolidado no PR #12.
- PR #4 — mesclado: metas de janeiro.
- PR #3 — aberto em rascunho: integração com Instagram Graph API, depende de token da Diana como secret e validação.
- PRs #1 e #2 — mesclados.

Os estados acima são o retrato da consulta de 14/12/2026. Sempre conferir novamente no GitHub antes de agir. Não mesclar PRs sem validação funcional e revisão do diff.

## Orientações para trabalhar neste repositório

- Preserve o EPK público, dados históricos e módulos existentes.
- Antes de editar, inspecione o estado atual da branch, arquivos e PRs relacionados.
- Faça mudanças incrementais em branches e PRs; não publique diretamente em produção sem validação.
- Não invente resultados, contatos, propostas ou shows. Diferencie dados registrados de metas planejadas.
- Não exponha dados pessoais ou financeiros sensíveis em páginas públicas, logs ou documentação.
- Se uma decisão importante não estiver documentada, houver conflito entre documentação e código, ou faltar confirmação de regra de negócio, pergunte antes de assumir.
- Ao concluir tarefas, atualize [docs/CONTEXTO-IA.md](docs/CONTEXTO-IA.md) e este arquivo com decisões, commits, testes e pendências.
