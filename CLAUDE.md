# Contexto do projeto — Diana Blum

> **Leitura obrigatória:** consulte também [`docs/CONTEXTO-IA.md`](docs/CONTEXTO-IA.md), que é o contexto operacional central compartilhado entre as IAs e registra o estado atual dos PRs, a automação de seguidores e as regras de validação.

**Leitura obrigatória para assistentes de IA:** consulte primeiro [docs/CONTEXTO-IA.md](docs/CONTEXTO-IA.md), que contém o contexto central, responsabilidades, regras de negócio, metas, arquitetura, estado dos PRs e checklist de trabalho. Este arquivo é um ponto de entrada compacto.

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
- Coleções utilizadas: `casas`, `shows`, `despesas`, `producao` e `musicas`.
- Preserve o histórico de 12 shows informado no contexto do projeto.
- Dados de metas de janeiro são persistidos no documento `metas/2027-01`.
- Regras atuais do Firestore não estão versionadas neste repositório. Não as substitua às cegas. Verifique permissões no Firebase Console e valide leitura/gravação com as contas autorizadas.

## Campanha dos 1.000 seguidores (dez/2026)

- Em 14/12/2026, o perfil `@a.diana.blum` tinha 886 seguidores. A meta mínima para Live própria é 1.000 seguidores com conta pública; meta de segurança: 1.020.
- Plano enviado à Diana por DM de `@ronancitta` e por e-mail em 14/12/2026. Prazo de duas semanas, até 28/12/2026, para responder e publicar o Reel de lançamento (“eu preciso de 114 pessoas”).
- O painel acompanha `instagram_seguidores` no documento `metas/2027-01`; confirmar o estado do PR #6 antes de assumir que o campo está em produção. A medição é automática semanal: o Muse grava `data/instagram-seguidores.json` e o PR #6 faz o painel ler esse arquivo, com campo manual como reserva.
- O trabalho de empresário é responsabilidade de Ronan. Não envolver Città Boteco nem contas do boteco, que também é da esposa; a alavanca pessoal definida é `@ronancitta`.

## Estado dos PRs — referência de 14/12/2026

- PR #4 mesclado na `main`: [metas de janeiro](https://github.com/adegacitta-ux/Diana-Blum/pull/4), merge commit `8cd0a6b180e61f2e513f1a1ea5f553a03322d66d`.
- PR #5 aberto, não mesclado: [evidências de lives e Reels](https://github.com/adegacitta-ux/Diana-Blum/pull/5). Testar salvar links/datas, recarregar e abrir evidências.
- PR #6 aberto, não mesclado: [seguidores Instagram](https://github.com/adegacitta-ux/Diana-Blum/pull/6). Testar card 886/1000, salvar valor, recarregar e confirmar regras Firestore.
- PRs #5 e #6 partiram da mesma `main` e alteram os mesmos arquivos (`gestao/index.html` e `CLAUDE.md`). Verificar conflitos e integrar conscientemente; um não contém automaticamente as mudanças do outro.
- PR #7 aberto: conversão do EPK (sem depoimentos fictícios, orçamento por formato no WhatsApp, links reais do Instagram).
- PR #3 em rascunho: integração com Instagram Graph API, depende de token da Diana como secret.
- Não mesclar PRs sem validação funcional e revisão do diff. Sempre conferir o estado atual diretamente no GitHub antes de agir.

## Orientações para trabalhar neste repositório

- Preserve o EPK público, dados históricos e módulos existentes.
- Antes de editar, inspecione o estado atual da branch, arquivos e PRs relacionados.
- Faça mudanças incrementais em branches e PRs; não publique diretamente em produção sem validação.
- Não invente resultados, contatos, propostas ou shows. Diferencie dados registrados de metas planejadas.
- Não exponha dados pessoais ou financeiros sensíveis em páginas públicas, logs ou documentação.
- Se uma decisão importante não estiver documentada, houver conflito entre documentação e código, ou faltar confirmação de regra de negócio, pergunte antes de assumir.
- Ao concluir tarefas, atualize [docs/CONTEXTO-IA.md](docs/CONTEXTO-IA.md) e este arquivo com decisões, commits, testes e pendências.


## Direção estratégica confirmada por Ronan — 14/12/2026

- Objetivo principal da parceria: desenvolver a carreira artística de Diana Blum.
- Modelo de relação desejado: profissional.
- Orientar recomendações pela evolução artística, posicionamento, público, agenda e sustentabilidade financeira; não confundir desenvolvimento da carreira com desenvolvimento de ferramentas ou apenas crescimento de seguidores.
- Preservar o protagonismo e a autonomia artística de Diana e a responsabilidade comercial de Ronan.
- Não tratar decisões unilaterais de Ronan como acordo mútuo. Registrar aceite explícito de ambos antes de considerar o acordo profissional concluído.

## Meta financeira e ritmo de crescimento — decisão de Ronan em 14/12/2026

- Meta de renda mensal nos próximos seis meses: **indefinida**; não inventar ou presumir um valor.
- Ritmo desejado: **crescimento gradual**, priorizando qualidade, consistência artística e sustentabilidade.
- É uma decisão de Ronan, **pendente de alinhamento com Diana**; não tratar como aceite bilateral.
- Definir meta financeira posteriormente com base em custos e resultados reais.
