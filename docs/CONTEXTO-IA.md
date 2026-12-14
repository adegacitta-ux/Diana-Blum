# Contexto central para assistentes de IA — Diana Blum

> **Leia este documento antes de qualquer tarefa neste repositório.** Ele complementa o `CLAUDE.md` e funciona como registro operacional compartilhado entre ChatGPT, Claude, Codex e outras IAs. Atualize-o quando decisões, escopo, estado de PRs ou regras de negócio mudarem.

**Última revisão:** 14/12/2026  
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
O PR #6 faz o painel ler esse JSON na aba Metas, mostrando a data da atualização; se a leitura falhar, usa o campo manual `instagram_seguidores` em `metas/2027-01` como reserva. Ou seja: a medição é automática semanal via arquivo, não integração direta com a API do Instagram.

## 5. Arquitetura e dados

- Painel: `gestao/index.html` (HTML/JavaScript em arquivo único).
- Autenticação: Firebase Authentication com Google.
- Banco: Cloud Firestore.
- EPK público e painel privado são superfícies diferentes; preservar essa separação.
- Módulos do painel: Evolução, Prospecção, Agenda, Financeiro, Produção, Repertório e Metas.
- Coleções utilizadas: `casas`, `shows`, `despesas`, `producao`, `musicas`.
- Documento de metas: `metas/2027-01`.
- Existe histórico de 12 shows informado anteriormente. Preservar todos os registros históricos.
- As regras atuais do Firestore não estão versionadas neste repositório. Não sobrescrevê-las nem presumir que permissões estejam corretas. Confirmar no Firebase Console e testar com as contas autorizadas antes de publicar alterações que dependam de novas leituras/gravações.

### Persistência das metas

As funcionalidades de metas de janeiro gravam no mesmo documento `metas/2027-01`. A aba inclui metas artísticas e comerciais. As propostas de evidências guardam links/datas de lives e Reels. A proposta de seguidores acrescenta o campo `instagram_seguidores`. Conferir o código e o estado de cada PR antes de assumir que todos esses campos já estão disponíveis na versão de produção.

## 6. Estado confirmado do GitHub em 14/12/2026

### Main
- PR #4 — **mesclado**: [Adiciona acompanhamento das metas de janeiro de 2027](https://github.com/adegacitta-ux/Diana-Blum/pull/4).
- Commit de merge confirmado: `8cd0a6b180e61f2e513f1a1ea5f553a03322d66d`.
- A aba Metas de janeiro está integrada à `main`. Isso não significa que a validação funcional com Firebase foi concluída.

### Pull requests abertos — não mesclados
- PR #5 — [Adiciona evidências das metas artísticas](https://github.com/adegacitta-ux/Diana-Blum/pull/5). Branch: `feature/evidencias-metas-janeiro-2027`. Inclui link e data de cada Reel/live, link para abrir evidência e contagem baseada no link registrado. **Validação pendente:** salvar links/datas com as duas contas autorizadas, recarregar e confirmar persistência e abertura dos links.
- PR #6 — [Adiciona acompanhamento de seguidores do Instagram nas Metas](https://github.com/adegacitta-ux/Diana-Blum/pull/6). Branch: `feature/metas-seguidores-instagram`. Inclui base inicial 886, card de seguidores/meta 1.000, texto de contexto e campo editável `instagram_seguidores`. **Validação pendente:** conferir 886/1000, salvar valor de teste, recarregar e confirmar persistência; verificar permissões Firestore.

**Importante sobre a integração:** PR #5 e PR #6 foram criados separadamente a partir da `main` que já contém o PR #4. Ambos alteram `gestao/index.html` e `CLAUDE.md`; portanto, ao integrar, verificar conflitos e combinar as mudanças conscientemente. Não assumir que um PR já contém o outro. Não mesclar nenhum deles apenas porque está aberto ou aparece como mergeable. A validação funcional descrita nos próprios PRs deve ser concluída antes do merge.

Os estados acima são um retrato de 14/12/2026. Antes de agir, consulte o GitHub para confirmar estado, base, head e diff atualizados.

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
- PR #7 (aberto em 14/12/2026): remove depoimentos fictícios, adiciona botão "Pedir orçamento" por formato abrindo o WhatsApp com mensagem pronta (data, cidade, tipo de evento, nº de convidados, clique rastreado no GA4) e aponta os cards da seção Instagram para posts e Reels reais.
- PR #3 (rascunho): integração com Instagram Graph API, Action diária gravando `data/instagram-feed.json`. Depende de token da conta da Diana como secret e de validação; não presumir que está ativo.
- PR #8 foi fechado como duplicado do PR #9; o conteúdo único dele foi incorporado neste documento. PR #9 criou este contexto central e já foi mesclado.
