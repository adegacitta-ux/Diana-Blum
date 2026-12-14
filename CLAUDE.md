# Contexto do projeto — Diana Blum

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

Prazos de acompanhamento:
- Semana 1: até 07/01/2027.
- Semana 2: até 14/01/2027.
- Semana 3: até 21/01/2027.
- Semana 4: até 31/01/2027.

Follow-up significa retomar contato com uma casa ou contratante já abordado. Proposta enviada não significa show fechado. Não contabilize contato repetido como novo contato.

### Responsabilidades

**Ronan**
- Prospecção de casas e contratantes.
- Contatos, follow-ups e negociações.
- Envio de propostas e acompanhamento até o fechamento.
- Buscar oportunidades para realizar os 2 shows.

**Diana**
- Realizar as 2 lives.
- Gravar e publicar os 2 Reels.
- Preparar repertório e apresentações.

**Ambos**
- Revisar os indicadores semanalmente.
- Registrar entregas realizadas, pendências e próximos passos.

### Critério de acompanhamento

Acompanhar semanalmente:
1. Meta prevista.
2. Quantidade realizada.
3. Quanto falta para atingir a meta.
4. Responsável e prazo da próxima ação.

Ao final de janeiro, avaliar os resultados com base nas entregas efetivamente realizadas e registradas. Não tratar metas como resultados garantidos.

## Contexto do sistema de gestão

- Repositório: `adegacitta-ux/Diana-Blum`.
- O projeto possui um EPK público e um painel privado de gestão em `/gestao/`.
- O painel atual usa HTML/JavaScript em `gestao/index.html`, Firebase Authentication (Google) e Firestore.
- Módulos existentes: Evolução, Prospecção, Agenda, Financeiro, Produção e Repertório.
- Coleções já utilizadas: `casas`, `shows`, `despesas`, `producao` e `musicas`.
- Há histórico de 12 shows informado no contexto do projeto. Preserve os registros históricos.
- A implementação das metas de janeiro foi preparada na branch `feature/metas-janeiro-2027`, com PR #4. Verifique o estado atual do PR antes de continuar; não presuma que foi mesclado.
- A funcionalidade proposta salva os dados das metas em `metas/2027-01`. Antes de publicar ou alterar essa funcionalidade, verifique as regras atuais do Firestore e valide permissões. Não substitua regras de segurança sem auditoria.

## Orientações para trabalhar neste repositório

- Preserve o EPK público, os dados históricos e os módulos existentes.
- Antes de editar, inspecione o estado atual da branch, os arquivos e os PRs relacionados.
- Faça mudanças incrementais em branches e PRs; não publique diretamente em produção sem validação.
- Não invente resultados, contatos, propostas ou shows. Diferencie dados registrados de metas planejadas.
- Não exponha dados pessoais ou financeiros sensíveis em páginas públicas, logs ou documentação.
- Se uma decisão importante não estiver documentada aqui ou no código, pergunte antes de assumir.

## Campanha dos 1.000 seguidores (dez/2026)

- Em 14/12/2026, @a.diana.blum tinha 886 seguidores. O Instagram só libera Live própria para conta pública com 1.000 seguidores ou mais; meta de segurança: 1.020 até 14/01/2027.
- Plano enviado à Diana por DM do @ronancitta e e-mail em 14/12/2026, com prazo de 2 semanas (28/12/2026) para responder e postar o Reel de lançamento da campanha ("eu preciso de 114 pessoas").
- A aba Metas do painel acompanha os seguidores no campo `instagram_seguidores` do documento `metas/2027-01`.
- O trabalho de empresário da Diana é só do Ronan. Não envolva o Città Boteco de Vinhos nem as contas do boteco na carreira dela — o Città também é da esposa dele. A alavanca pessoal é o @ronancitta.
