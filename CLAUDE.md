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

## Papéis e limite importante

- Ronan Citta é o empresário artístico da Diana Blum e o contato comercial público do EPK.
- O trabalho de empresário é só do Ronan. Não envolva o Città Boteco de Vinhos nem as contas do boteco (@cittabotecodevinhos, @adegacitta) na carreira dela: o Città também é da esposa dele. A alavanca pessoal é o @ronancitta.
- Diana é cantora e compositora de Limeira/SP. Posicionamento: MPB, Pop, Jazz e Rock Acústico para restaurantes, wine bars, eventos corporativos, casamentos e eventos privados, em Limeira, Campinas, Americana, Piracicaba, São Paulo capital e região.

## Estado em 14/12/2026

- Instagram @a.diana.blum: 886 seguidores, 26 posts, conta pública. Cadência recente baixa; formatos que melhor funcionaram: trecho de show ao vivo, bastidores/rotina de artista e voz e violão intimista.
- PR #4 (metas de janeiro de 2027 no painel) foi mesclado. O painel tem aba Metas além dos módulos citados acima.
- PRs abertos em 14/12/2026, nenhum mesclado sem validação:
  - PR #3 (rascunho): integração com Instagram Graph API; Action diária que grava `data/instagram-feed.json`. Depende de token da conta da Diana cadastrado como secret e de validação.
  - PR #5: evidências das metas artísticas (link/data de Reels e lives) em `metas/2027-01`.
  - PR #6: acompanhamento de seguidores na aba Metas; o painel lê `data/instagram-seguidores.json` e mantém campo manual salvo no Firestore como reserva.
  - PR #7: conversão do EPK; remove depoimentos fictícios, botões de orçamento por formato no WhatsApp com mensagem pronta e links reais de posts/Reels na seção Instagram.
- Antes de opinar ou continuar qualquer um deles, verifique o estado atual no GitHub: PRs andam rápido e este arquivo pode ficar para trás.

## Campanha dos 1.000 seguidores (dez/2026)

- O Instagram só libera Live própria para conta pública com 1.000 seguidores ou mais. Em 14/12/2026 faltavam 114; meta de segurança: 1.020 até 14/01/2027, antes da 1ª live de janeiro (prazo 15/01/2027).
- Plano enviado à Diana em 14/12/2026 por DM do @ronancitta e por e-mail, com roteiro e legenda do Reel de lançamento ("eu preciso de 114 pessoas"). Prazo combinado: responder e postar até 28/12/2026, entre 18h e 21h, com o Reel fixado no perfil. Há compromisso na agenda do Ronan em 28/12/2026 às 18h com a Diana convidada.
- Estratégia: 3 Reels por semana (show ao vivo, voz e violão, bastidores), contagem regressiva nos Stories, collabs com artistas locais, divulgação em shows em outras casas e ativação da rede pessoal pelo @ronancitta. Nunca comprar seguidores nem fazer follow/unfollow. Nunca usar o Città ou suas contas.
- Metas semanais de seguidores: 920 em 21/12/2026, 950 em 28/12/2026, 975 em 04/01/2027, 1.000+ em 11/01/2027, 1.020 em 14/01/2027.
- Plano B se não bater 1.000 até 15/01/2027: primeira live como convidada no perfil de artista parceiro ou casa contratante (nunca do Città) e seguir a contagem para a segunda live no perfil dela.
- Pendente fora do código: trocar o link da bio do @a.diana.blum (Linktree) pelo endereço do EPK.

## Automação de seguidores

- `data/instagram-seguidores.json` na `main` guarda username, followers, posts, goal, updated_at e source. O Muse atualiza esse arquivo toda segunda-feira com a leitura do perfil, usando um token fine-grained do Ronan limitado a este repositório (Contents), guardado no cofre do Muse, nunca no código.
- O painel (PR #6) lê esse JSON na aba Metas e mostra a data da atualização; se a leitura falhar, usa o campo manual `instagram_seguidores` salvo em `metas/2027-01` no Firestore.
- Não edite esse JSON manualmente com número inventado: ele deve refletir leitura real do perfil, com data.

## EPK público (index.html)

- Página única com SEO local, Open Graph, schema.org, GA4, vídeos do YouTube, formatos de contratação, repertório, galeria, seção Instagram, canais, CTA de WhatsApp para o Ronan e formulário Formspree.
- Depoimentos: não publicar depoimento fictício nem placeholder ("Nome do Cliente"). A seção só volta com depoimentos reais de contratantes, com nome e tipo de evento.
- Orçamento: os botões por formato abrem o WhatsApp com mensagem pronta pedindo data, cidade, tipo de evento e nº de convidados. Cliques são rastreados no GA4.
- Não invente preço, cachê, casa onde ela tocou, número de shows ou resultado. Sem dado confirmado, deixe a decisão aberta para o Ronan.

## Painel de gestão (gestao/index.html)

- Acesso por login Google; os dados ficam no Firestore (coleções `casas`, `shows`, `despesas`, `producao`, `musicas` e documento `metas/2027-01`).
- O código do painel está neste repositório público; `noindex,nofollow` não é proteção. A proteção real são as regras do Firestore, que não estão versionadas aqui. Não presuma que uma regra foi publicada no Firebase Console sem confirmação; valide leitura e gravação com as contas autorizadas antes de merge que dependa de campo novo.
- Nunca exponha dados pessoais ou financeiros da Diana ou de contratantes em página pública, commit ou documentação.

## Como as IAs devem trabalhar aqui

- Várias IAs atuam neste projeto (Muse, Codex e outras). Este arquivo é a fonte comum de contexto: leia antes de agir e atualize quando uma decisão, estado ou pendência mudar.
- Verifique o estado atual do repositório (branch, PRs abertos e mesclados) antes de opinar, propor ou implementar. Não trate memória antiga como estado atual.
- Mudanças em branch e PR, com descrição do que muda e da validação necessária. Não faça merge nem publique sem validação do Ronan.
- Separe fato verificado, simulação e pendência. Não declare teste, merge ou publicação que não aconteceu.
- Ao concluir algo relevante, registre aqui o novo estado em uma ou duas linhas, com data.
