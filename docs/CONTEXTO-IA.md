# Contexto central para assistentes de IA — Diana Blum

> **Leia este documento antes de qualquer tarefa neste repositório.** Ele complementa o `CLAUDE.md` e funciona como registro operacional compartilhado entre ChatGPT, Claude, Codex e outras IAs. Atualize-o quando decisões, escopo, estado de PRs ou regras de negócio mudarem.

**Última revisão:** 14/12/2026 — consistência documental atualizada no PR #22; integração consolidada no PR #12  
**Repositório:** `adegacitta-ux/Diana-Blum`  
**Branch de produção:** `main`

## 1. Objetivo e limites do projeto

Este repositório apoia a carreira artística de **Diana Blum**. Contém:
- EPK público da artista.
- Painel privado de gestão em `/gestao/`.
- Ferramentas para organizar prospecção, agenda, financeiro, produção, repertório e metas.

O projeto é da carreira artística de Diana. **Não misturar com a operação do Città Boteco, nem usar as contas ou canais do boteco para promover a carreira.** O trabalho de empresário/prospecção é de Ronan. A alavanca pessoal de divulgação definida é o perfil `@ronancitta`; o perfil artístico acompanhado é `@a.diana.blum`.

## 2. Papéis e responsabilidades

### Ronan
- Empresariamento da carreira.
- Prospecção de casas e contratantes.
- Novos contatos, follow-ups, negociação e envio de propostas.
- Acompanhamento de oportunidades e fechamento de shows.
- Organização e acompanhamento dos indicadores comerciais.

### Diana
- Execução artística.
- Lives e Reels.
- Preparação de repertório e apresentações.
- Compartilhar links e datas das entregas para registro como evidência.

### Ambos
- Revisar os indicadores e pendências.
- Registrar apenas atividades efetivamente realizadas.
- Definir próximos passos e responsáveis.

Não atribuir a Diana a obrigação de executar a prospecção comercial definida para Ronan. Não inventar entregas, contatos, propostas, shows ou resultados.

## 3. Metas de janeiro de 2027

Período: **01/01/2027 a 31/01/2027**.

| Indicador | Meta | Prazo |
|---|---:|---|
| Shows realizados | 2 | Até 31/01/2027 |
| Lives | 2 | 1ª até 15/01; 2ª até 31/01 |
| Reels | 2 | 1º até 15/01; 2º até 25/01 |

Conteúdos:
- Reel 1: Diana cantando, destacando voz e talento.
- Reel 2: apresentação artística — quem é Diana Blum, seu estilo e sua proposta.

Metas comerciais de Ronan:
- Por semana: 10 novos contatos, 10 follow-ups e 2 propostas enviadas.
- Total de quatro semanas: 40 novos contatos, 40 follow-ups e 8 propostas.
- Semana 1: até 07/01; semana 2: até 14/01; semana 3: até 21/01; semana 4: até 31/01/2027.
- Follow-up é retomada de contato já existente. Não contar contato repetido como novo. Proposta enviada não equivale a show fechado.

## 4. Campanha Instagram — 1.000 seguidores

Referência registrada em **14/12/2026**:
- Perfil: `@a.diana.blum`.
- Base: **886 seguidores**.
- Meta mínima: **1.000 seguidores**.
- Meta de segurança: **1.020 seguidores**.
- A informação usada no planejamento é que a Live própria exige conta pública e pelo menos 1.000 seguidores.
- Prazo interno para resposta e publicação do Reel de lançamento: **28/12/2026** (duas semanas a partir do envio do plano em 14/12).
- Ideia do Reel: “eu preciso de 114 pessoas”.
- Plano enviado à Diana por DM de `@ronancitta` e por e-mail em 14/12/2026.

Estratégia: 3 Reels por semana (show ao vivo, voz e violão, bastidores), contagem regressiva nos Stories, collabs com artistas locais, divulgação em shows em outras casas e ativação da rede pessoal pelo @ronancitta. Nunca comprar seguidores nem fazer follow/unfollow.
Metas semanais: 920 em 21/12/2026, 950 em 28/12/2026, 975 em 04/01/2027, 1.000+ em 11/01/2027 e 1.020 em 14/01/2027.
Plano B se não bater 1.000 até 15/01/2027: primeira live como convidada no perfil de artista parceiro ou casa contratante (nunca do Città) e seguir a contagem para a segunda live no perfil dela.
Pendente fora do código: trocar o link da bio do @a.diana.blum (Linktree) pelo endereço do EPK. Há compromisso na agenda do Ronan em 28/12/2026 às 18h com a Diana convidada.

### Automação de seguidores

`data/instagram-seguidores.json` na `main` guarda username, followers, posts, goal, updated_at e source. O Muse atualiza esse arquivo toda segunda-feira com leitura real do perfil, usando token fine-grained do Ronan limitado a este repositório (Contents), guardado no cofre do Muse, nunca no código. Não edite esse JSON com número inventado.
O PR #12, já mesclado, faz o painel ler esse JSON na aba Metas, mostrando a data da atualização; se a leitura falhar, usa o campo manual `instagram_seguidores` em `metas/2027-01` como reserva. Ou seja: a medição é automática semanal via arquivo, não integração direta com a API do Instagram.

## 5. Arquitetura e dados

- Painel: `gestao/index.html` (HTML/JavaScript em arquivo único).
- Autenticação: Firebase Authentication com Google.
- Banco: Cloud Firestore.
- EPK público e painel privado são superfícies diferentes; preservar essa separação.
- Módulos do painel: Evolução, Prospecção, Agenda, Financeiro, Produção, Repertório e Metas.
- Coleções utilizadas: `casas`, `shows`, `despesas`, `producao`, `musicas` e `metas`.
- Documento de metas: `metas/2027-01`.
- Existe histórico de 12 shows informado anteriormente. Preservar todos os registros históricos.
- Firebase em uso: projeto `diana-blum-carreira`, na conta `ronancitta`. O projeto antigo `diana-blum-gestao` foi excluído.
- Conforme configuração informada por Ronan em 14/12/2026, as regras do Firestore permitem leitura e escrita em todas as coleções, inclusive `metas/2027-01`, somente para quatro contas Google autorizadas com e-mail verificado. Não listar e-mails neste repositório público.
- As regras não estão versionadas no repositório. Esta atualização é somente documental: não alterar regras, autenticação ou código de acesso. Confirmar no Firebase Console antes de qualquer mudança futura de permissões.

### Persistência das metas

As funcionalidades de metas de janeiro gravam no mesmo documento `metas/2027-01`. A aba inclui metas artísticas e comerciais. As propostas de evidências guardam links/datas de lives e Reels. A proposta de seguidores acrescenta o campo `instagram_seguidores`. Conferir o código e o estado de cada PR antes de assumir que todos esses campos já estão disponíveis na versão de produção.

## 6. Estado confirmado do GitHub em 14/12/2026

### Main
- PR #4 — **mesclado**: [Adiciona acompanhamento das metas de janeiro de 2027](https://github.com/adegacitta-ux/Diana-Blum/pull/4).
- Commit de merge confirmado: `8cd0a6b180e61f2e513f1a1ea5f553a03322d66d`.
- A aba Metas de janeiro está integrada à `main`. Isso não significa que a validação funcional com Firebase foi concluída.

### Integração das metas — PR #12
- PR #12 — [Integra evidências das metas e acompanhamento de seguidores](https://github.com/adegacitta-ux/Diana-Blum/pull/12). Branch: `feature/metas-integradas-2027`. Consolida os campos de links/datas dos dois Reels e das duas lives, os indicadores baseados em evidências, o card de seguidores e a leitura de `data/instagram-seguidores.json`.
- A leitura de seguidores é automática pelo JSON atualizado semanalmente pelo Muse. Se o JSON não carregar, o painel exibe `instagram_seguidores` como campo manual de reserva.
- Links e datas são salvos como texto; indicadores numéricos permanecem numéricos no documento Firestore `metas/2027-01`.
- O usuário informou que os testes funcionais no painel estão funcionando. A revisão de código confirmou o caminho de leitura do JSON e o fluxo de salvamento. A sessão autenticada no Firebase e as regras Firestore não foram auditadas por esta integração; conferir novamente após a publicação.
- PRs #5 e #6 estão fechados sem merge; o conteúdo consolidado de evidências e seguidores foi incorporado pelo PR #12, já mesclado.

Os estados acima refletem a integração preparada em 14/12/2026. Antes de agir, consulte o GitHub para confirmar estado, base, head e diff atualizados.

## 7. Regras de trabalho para qualquer IA

1. Leia este arquivo e o `CLAUDE.md` antes de alterar o projeto.
2. Consulte `main`, branches e PRs atuais. Não confiar cegamente em resumos de conversas antigas.
3. Diferencie sempre: **em produção/main**, **em PR aberto**, **planejado**, **validado** e **não validado**.
4. Não mesclar PR nem publicar sem concluir os testes exigidos e revisar o diff.
5. Trabalhar em branch própria; mudanças pequenas e rastreáveis.
6. Não reescrever arquivos inteiros quando uma alteração localizada for suficiente.
7. Preservar EPK público, autenticação, dados históricos, módulos existentes e IDs/contratos usados pelo painel.
8. Nunca expor dados pessoais, credenciais, tokens, chaves, dados financeiros sensíveis ou dados de contratantes na documentação pública, logs ou commits.
9. Não inventar regras de negócio. Se uma regra não estiver registrada ou houver conflito entre documentos/código, parar e pedir confirmação.
10. Ao concluir uma tarefa, atualizar este documento com decisão, arquivos, branch, PR, commit, testes realizados e pendências.
11. Em qualquer relatório, declarar explicitamente o que foi testado e o que não foi possível testar.
12. A documentação é contexto para agentes, não autorização para ignorar permissões, controles de acesso ou validações humanas.

## 8. Checklist de encerramento de tarefa

- [ ] Mudanças feitas em branch própria.
- [ ] Diff revisado e escopo respeitado.
- [ ] Testes executados e resultados registrados.
- [ ] Firebase/Firestore validado quando aplicável.
- [ ] Dados históricos e privacidade preservados.
- [ ] PR criado/atualizado com validação e pendências explícitas.
- [ ] Este documento e `CLAUDE.md` atualizados quando decisões/estado mudarem.


## 9. EPK público e conversão

- `index.html` é a página para contratantes: SEO local, Open Graph, schema.org, GA4, vídeos do YouTube, formatos de contratação, repertório, galeria, seção Instagram, canais, CTA de WhatsApp para o Ronan e formulário Formspree.
- Nunca publicar depoimento fictício ou placeholder ("Nome do Cliente"). A seção de depoimentos só volta com depoimentos reais, com nome e tipo de evento.
- Não inventar preço, cachê, casa onde ela tocou, número de shows ou resultado. Sem dado confirmado, deixar a decisão aberta para o Ronan.
- PR #7 (mesclado em 14/12/2026): remove depoimentos fictícios, adiciona botão "Pedir orçamento" por formato abrindo o WhatsApp com mensagem pronta (data, cidade, tipo de evento, nº de convidados, clique rastreado no GA4) e aponta os cards da seção Instagram para posts e Reels reais.
- PR #3 (rascunho): integração com Instagram Graph API, Action diária gravando `data/instagram-feed.json`. Depende de token da conta da Diana como secret e de validação; não presumir que está ativo.
- PR #8 foi fechado como duplicado do PR #9; o conteúdo único dele foi incorporado neste documento. PR #9 criou este contexto central e já foi mesclado.
- PR #18 foi mesclado e substituiu o PR #16, fechado sem merge. PR #17 também foi mesclado.
- PRs #19, #20 e #21 permanecem abertos e não mesclados. PR #22 está aberto, nesta branch, para corrigir os registros de 14/12/2026. PR #3 permanece aberto em rascunho.

### Separação dos canais de contato e identidade dos registros — 14/12/2026

- As mensagens de prospecção registradas em 14/12/2026 saíram do WhatsApp Business do Città. Isso descreve o canal usado nessa data, sem reescrever ou ocultar o histórico.
- Próximos contatos comerciais da carreira da Diana devem sair do número pessoal do Ronan, mantendo a separação entre a operação do Città e o trabalho de empresário.
- Os commits existentes foram feitos com a identidade `Città Boteco de Vinhos <adegacitta@gmail.com>`. Não reescrever o histórico. Os próximos commits devem usar a identidade `Ronan Città <ronancitta@gmail.com>`.

## 10. Plano dezembro/2026 a janeiro/2027 e registro de ações

Regra do Ronan (14/12/2026): tudo o que for feito neste projeto deve ser registrado aqui — decisões, entregas, PRs, merges, envios e pendências — sem esperar pedido.

### Plano em 3 fases

- Fase 1, até 28/12/2026, destravar a Live: Diana posta o Reel da campanha, troca a bio pelo EPK, 3 Reels por semana; Ronan divulga pelo @ronancitta e busca collabs locais. Meta: 950 seguidores em 28/12.
- Fase 2, 29/12/2026 a 14/01/2027, bater 1.020 e abrir a agenda: primeira live marcada e prospecção de janeiro rodando (10 contatos, 10 follow-ups e 2 propostas por semana).
- Fase 3, 15 a 31/01/2027, entregar janeiro: 2 shows, 2 lives, 2 Reels, comercial fechando em 40 contatos, 40 follow-ups e 8 propostas; coletar depoimentos reais de contratantes.
- Ritmo semanal: segunda leitura de seguidores e revisão de indicadores; terça a sábado prospecção e conteúdo entre 18h e 21h; domingo descanso e registro de evidências.

### Registro de 14/12/2026

- Base verificada: @a.diana.blum com 886 seguidores e 26 posts; faltam 114 para a Live própria.
- Plano dos 1.000 e roteiro do Reel enviados à Diana por DM do @ronancitta e por e-mail, prazo 28/12/2026; compromisso na agenda do Ronan em 28/12 às 18h com Diana convidada.
- Monitoramento semanal de seguidores criado (segundas, cerca de 10h) com preenchimento automático de `data/instagram-seguidores.json` via token limitado a este repositório.
- PR #6 foi criado pelo Codex para os seguidores na aba Metas e complementado pelo Muse para leitura automática do JSON; posteriormente, o conteúdo foi consolidado no PR #12. Naquele momento, ainda aguardava validação no Firestore.
- PR #7 mergeado: EPK sem depoimentos fictícios, orçamento por formato no WhatsApp, links reais do Instagram e polimento visual com barra fixa de orçamento no celular.
- PR #8 fechado como duplicado; PR #9 mergeado criando este contexto central; PR #10 mergeado incorporando o conteúdo único do #8.
- PR #11 mergeado: padrões de kits profissionais no EPK — prova em números, agenda de janeiro, material para divulgação e seguidores dinâmicos.
- Convite para a Diana usar o Muse e conectar os assistentes enviado por DM do @ronancitta.
- Pendentes: validar o acesso e a autenticação do painel no Firestore após a publicação; PR #3 em rascunho aguardando token da Diana; confirmar Spotify e rider técnico dela; definir faixa de cachê por formato; resposta da Diana até 28/12.

- Kit do contratante em PDF de uma página criado em 14/12/2026 (`kit-contratante-diana-blum.pdf`, botão de download no hero do EPK), para envio rápido por WhatsApp às casas.
- Referência de EPK indicada pelo Ronan em 14/12/2026: Bandzoogle, templates por objetivo; para a Diana vale o modelo de booking (citação real no topo, bio, fotos em alta para baixar, música, vídeo, rider/stage plot e contato). Bio curta copiável adicionada ao EPK; faltam citação real, áudio de amostra e rider confirmados.
- Referência visual indicada pelo Ronan em 14/12/2026: site da Becca Bartlett (Bandzoogle) — bio com história e prova, ouvir na página, imprensa com fonte, galeria ampla. Aplicado ao EPK: bio reescrita com história e seção Trajetória com marcos reais; sem copiar prêmios ou fatos que não são da Diana.
- Prospecção de 14/12/2026: 4 novos contatos (3 entre 10h46–10h47, incluindo Quintalzinho Bar/Rafa Stuart em registro único, mais Nosso Quintal), 9 follow-ups retomados por volta de 9h55 e 0 propostas. Rafa Stuart respondeu às 12h01 que a agenda do Quintalzinho está comprometida com músicos fixos; porta aberta para data avulsa/substituição. Detalhes em `docs/PROSPECCAO.md`.
- Canto Wine Bar e Colheita Wine Bar (Campinas) foram abordados sem programação de música ao vivo confirmada, como exceções ao filtro vigente; pendência para ambos: confirmar programação.
- Prévia de site em modelo de artista mergeada em 14/12/2026 em `site/index.html` (referência ankerichards.com indicada pelo Ronan), publicada em https://adegacitta-ux.github.io/Diana-Blum/site/ com noindex; EPK atual segue como página principal até decisão do Ronan. PR #16 fechado por conflito de registro e substituído.
- Análise crítica completa registrada em 14/12/2026 em `docs/ANALISE-E-EVOLUCAO.md`, com erros do Ronan, da Diana e dos dois, linha de base e tabela de acompanhamento semanal. Toda segunda, junto da leitura de seguidores, atualizar a tabela e o estado de cada ponto fraco.
- Plano para resolver os pontos da análise criado em 14/12/2026 em `docs/PLANO-PARA-RESOLVER.md`: 8 frentes com dono, prazo e prova de resolução, acompanhadas na tabela semanal de evolução.
- Rascunho do acordo de trabalho Ronan e Diana registrado em 14/12/2026 em `docs/ACORDO-DE-TRABALHO.md`. Ronan decidiu ajustar antes de enviar; nada foi enviado à Diana. Cachê por formato e divisão financeira seguem como [definir].
- Cachê definido pelo Ronan em 14/12/2026: R$ 300 por apresentação; primeira apresentação em casa nova, para conhecer o trabalho, R$ 250. Registrado no acordo e no plano. Divisão financeira/comissão ainda não definida.
- Estratégia de entrada definida pelo Ronan em 14/12/2026: pocket show gratuito em dia alternativo, como quarta-feira, para casas conhecerem a Diana; depois, primeira apresentação paga R$ 250 e cachê padrão R$ 300.
- Mensagens de abordagem das 7 casas confirmadas registradas em `docs/ABORDAGEM-7-CASAS.md` em 14/12/2026. Ronan vai usar o Claude para abordar; registrar cada resultado em `docs/PROSPECCAO.md`.
- Filtros obrigatórios de prospecção registrados em 14/12/2026: cidade conferida no perfil, música ao vivo regular nos posts recentes, repertório compatível, dia alternativo com casa aberta e nunca abordar sem conhecer o espaço. Lista corrigida: 3 casas sólidas (O Escritório, Choperia Estância e On The Beach/Americana).
- Monitoramento ampliado em 14/12/2026 a pedido do Ronan: toda segunda, acompanhar todas as redes públicas da Diana (Instagram, YouTube, TikTok e Facebook quando oficiais confirmados; Spotify só após confirmação), além da evolução da análise.
- TikTok oficial da Diana confirmado pelo Ronan em 14/12/2026: @a.diana.blum (https://www.tiktok.com/@a.diana.blum). Incluir no monitoramento semanal de redes.
- Foto da capa do EPK trocada em 19/12/2026 a pedido do Ronan (nova foto vertical 893x1600 em `hero.jpg`/`hero.webp`, dimensões atualizadas no `index.html`); via branch `trocar-foto-capa-epk` e PR, aguardando merge.
