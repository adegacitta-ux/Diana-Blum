# Análise crítica do projeto Diana Blum
**Data:** 14/12/2026  
**Escopo:** estratégia artística e comercial, EPK, prévia de site, Instagram, painel de gestão, Firebase/Firestore, financeiro, prospecção, documentação e governança técnica.

## 1. Síntese executiva

O projeto avançou na infraestrutura digital: EPK público, painel privado, kit de contratante, metas de janeiro, acompanhamento de evidências e registro de prospecção. O risco central é confundir evolução de ferramentas com evolução da carreira. Não há evidência suficiente, neste levantamento, de um funil comercial funcionando, conversão de propostas, rentabilidade por show ou consistência de conteúdo.

Prioridade recomendada: primeiro confiabilidade e segurança do painel; em paralelo, operação comercial manual disciplinada; depois evolução de funcionalidades. Não abrir novas frentes visuais ou integrações antes de validar o que já existe.

## 2. Estado observado

- EPK principal em `index.html`, com vídeos, fotos, formatos, CTA de WhatsApp, formulário, GA4, kit PDF e SEO.
- Painel em `gestao/index.html`, single-file, com Evolução, Prospecção, Agenda, Financeiro, Produção, Repertório e Metas.
- Firebase Authentication com Google e Firestore.
- Coleções observadas no código: `casas`, `shows`, `despesas`, `producao`, `musicas`; metas em `metas/2027-01`.
- `data/instagram-seguidores.json` registra 886 seguidores, 26 posts, meta 1.000, atualizado em 14/12/2026.
- `docs/PROSPECCAO.md` registra um contato documentado: Rafa Stuart, com retorno de agenda comprometida e possibilidade futura de data avulsa/substituição.
- `site/index.html` existe na main como prévia com `noindex,nofollow`. O PR #16 foi fechado sem merge; a origem exata do arquivo na main deve ser esclarecida.
- PR #12 e #13 integraram metas, evidências e documentação; #14, #15 e #17 também constam como mesclados.
- PR #3 permanece aberto em rascunho e depende de credenciais/validação para feed do Instagram. Não é requisito para a leitura semanal de seguidores pelo JSON.

## 3. Estratégia artística e comercial

O posicionamento atual abrange MPB, Pop, Jazz e Rock Acústico e atende restaurantes, wine bars, casamentos e eventos corporativos. A amplitude é útil para não limitar oportunidades, mas a comunicação comercial fica genérica quando todos os segmentos recebem a mesma proposta.

Recomendação:
- Priorizar inicialmente casas com programação musical recorrente (restaurantes, wine bars e espaços de música) e eventos privados acústicos.
- Criar abordagem, material e proposta específicos por segmento.
- Confirmar cachê mínimo viável, duração, o que está incluído, deslocamento, custos técnicos e condições de pagamento.
- Confirmar rider técnico, formatos realmente disponíveis e vídeos/áudios demonstrativos de qualidade.
- Não publicar preços, depoimentos, números ou capacidades sem comprovação.

O EPK apresenta a artista; ainda precisa qualificar melhor o contratante e medir a conversão. Faltam depoimentos reais, rider confirmado e áudio de demonstração apontados na documentação.

## 4. Prospecção e CRM

As metas de 10 novos contatos, 10 follow-ups e 2 propostas por semana são metas de atividade, não de resultado. Elas não demonstram, sozinhas, que o esforço gera shows ou receita.

O painel cadastra casas com status e próximo follow-up, mas não foi identificada uma entidade própria de propostas com valor, formato, data, validade, versão, resultado e motivo de perda. Também não foi identificada uma ligação estruturada entre proposta e show fechado.

Evolução necessária:
- Pipeline: identificado → primeiro contato → conversa qualificada → proposta enviada → negociação → fechado/perdido.
- Registrar origem, segmento, cidade, canal, data da última ação e próximo passo.
- Registrar cada proposta com valor, formato, validade e resultado.
- Medir conversões entre etapas, tempo até resposta, motivos de perda, cachê médio e recorrência.
- Separar contato novo, follow-up, proposta enviada e show efetivamente realizado.

No registro documental consultado há um contato detalhado. Isso não permite inferir que o Firestore tenha apenas um contato; os dados do Firestore não foram inspecionados nesta análise.

## 5. Instagram e audiência

A base registrada é 886 seguidores em 14/12/2026; faltavam 114 para 1.000 e 134 para a meta de segurança de 1.020. A orientação da Meta consultada informa que Live própria requer conta pública e pelo menos 1.000 seguidores. Atingir o número não garante, por si só, elegibilidade se houver outras restrições da conta.

O número de seguidores é uma condição de acesso e uma métrica de vaidade se não for ligado a audiência e oportunidade comercial. Acompanhar também alcance, retenção de vídeo, visitas ao perfil, seguidores gerados por conteúdo, compartilhamentos, salvamentos, cliques na bio, mensagens de contratantes e oportunidades originadas no Instagram.

O JSON é atualizado semanalmente, não em tempo real. O arquivo consultado ainda marca 886; a rotina externa/Muse não foi validada operacionalmente nesta análise. Não alterar o JSON com estimativas.

## 6. EPK e prévia de site

O EPK atual tem uma base sólida de apresentação e conversão: CTA de WhatsApp, vídeos, formulário, kit PDF, SEO e prova rápida. Ainda faltam testes ponta a ponta do formulário, WhatsApp, eventos GA4, downloads e experiência mobile.

A prévia `site/index.html` está marcada com `noindex,nofollow`, o que é adequado enquanto não for escolhida como site principal. Porém:
- exibe 886+ seguidores como valor fixo;
- apresenta três cards de formatos enquanto anuncia seis formatos na prova rápida;
- usa embed de lista do YouTube que precisa ser testado;
- não há validação visual responsiva registrada nesta análise.
Não substituir o EPK atual até comparar desempenho, conteúdo, acessibilidade, mobile e conversão.

## 7. Painel e riscos técnicos

### Autorização e dados
O frontend permite login Google, mas não foi encontrada allowlist explícita no código do painel. Isso não prova acesso indevido: a autorização real precisa estar nas regras Firestore. Essas regras não estão versionadas no repositório e não foram auditadas nesta análise. Portanto, não é possível afirmar que o acesso esteja seguro.

O Firebase apiKey presente no HTML é configuração cliente, não uma senha. A segurança depende de regras Firestore restritivas e autenticação/autorização.

### Função de importação
`window.importarDados` permanece exposta globalmente após o login, apesar do comentário de que foi usada uma vez para importar dados iniciais. Deve ser removida ou limitada a uma função administrativa controlada, depois de confirmar que não é mais necessária.

### Confirmação de gravação
O envio de formulário chama `save(...)` e fecha o modal sem aguardar a conclusão. A falha é tratada depois. Isso pode confundir o usuário sobre o sucesso do salvamento. Deve aguardar o Firestore, bloquear envios repetidos e só fechar após confirmação.

### Leitura de dados
O painel abre listeners `onSnapshot` para coleções inteiras. Conforme o volume cresce, isso pode elevar leituras, custo e tempo de carregamento. Avaliar consultas filtradas, paginação e carregamento sob demanda.

### Testes e backup
Não foram encontrados resultados de CI/status associados aos commits consultados. Isso não prova que não exista workflow; significa que a validação automatizada não foi comprovada. Criar testes para login autorizado/não autorizado, leitura, gravação, exclusão, metas, falha de rede e restauração de backup.

Antes de ampliar o painel:
1. auditar e versionar as regras Firestore sem substituir regras atuais às cegas;
2. provar que contas não autorizadas não leem nem gravam;
3. provar que as contas autorizadas operam normalmente;
4. remover/proteger importação global;
5. corrigir confirmação de gravação;
6. estabelecer backup e restauração testada;
7. registrar auditoria de operações críticas.

## 8. Financeiro

O cálculo atual de recuperação usa despesas e o campo `retido` em shows realizados. Isso pode medir recuperação de investimento, mas não deve ser chamado de lucro ou caixa recebido sem conciliação.

Separar:
- cachê contratado;
- valor efetivamente recebido;
- despesas de deslocamento;
- músicos/produção;
- locação/equipamentos;
- comissões;
- resultado líquido por apresentação;
- investimento acumulado e saldo de recuperação.

Manter dois indicadores: recuperação do investimento histórico e resultado operacional por show.

## 9. Documentação e governança GitHub

Há divergências entre documentação e estado real:
- `CLAUDE.md` e trechos do contexto ainda descrevem PRs #5/#6 como abertos e #7 como aberto, embora #5/#6 estejam fechados sem merge e #7 esteja mesclado.
- PR #12 consolidou os recursos de evidências e seguidores; PR #13 atualizou parte da documentação, mas restaram trechos antigos.
- PR #16 está fechado sem merge, embora `site/index.html` esteja na main e a documentação descreva a prévia como integrada. Rastrear o commit que introduziu o arquivo e registrar corretamente a relação com o PR.
- PR #3 continua aberto em rascunho; não confundir feed Graph API com leitura semanal de seguidores por JSON.
- Não foram encontrados resultados de CI associados aos commits consultados.

Regra de governança: distinguir main, PR aberto, planejado, testado, não testado e publicado. Nenhuma tarefa deve ser considerada concluída sem diff, commit/PR, teste e pendências registrados.

## 10. Publicação e validação

A consulta externa ao GitHub Pages não conseguiu carregar os endereços do EPK, painel ou prévia nesta análise. O conteúdo da main foi verificado, mas a publicação efetiva e o comportamento no navegador não foram comprovados. Não declarar deployment validado até testar:
- EPK público;
- painel com conta autorizada;
- painel com conta não autorizada;
- gravação e leitura no Firestore;
- formulário e WhatsApp;
- PDF e imagens;
- versão mobile.

## 11. Prioridades recomendadas

### P0 — Confiabilidade e governança
- Corrigir documentação e esclarecer PR #16/arquivo da prévia.
- Auditar regras Firestore e autorização.
- Remover/proteger importação global.
- Corrigir confirmação de gravação.
- Validar Pages e Firebase com testes reais.
- Definir backup e restauração.

### P1 — Operação comercial
- Definir segmentos prioritários e cachês/formats.
- Criar pipeline e entidade de propostas.
- Registrar contatos e resultados reais.
- Medir conversão, cachê médio, tempo de fechamento e recorrência.

### P2 — Produto artístico e audiência
- Confirmar rider, duração e formatos.
- Organizar vídeos e áudio demonstrativos.
- Executar campanha de conteúdo e acompanhar métricas de qualidade e leads.
- Coletar depoimentos reais.

### P3 — Otimização
- Melhorar relatórios financeiros.
- Paginar consultas e modularizar código quando necessário.
- Automatizar apenas rotinas comprovadamente repetitivas.
- Comparar EPK atual e prévia antes de eventual substituição.

## 12. Limites desta análise

Esta foi uma revisão estática do código e da documentação acessível no GitHub, dos estados de PR e dos arquivos de seguidores. Não houve login no Firebase, inspeção das regras no Console, leitura dos dados reais do Firestore, teste manual no navegador, validação de envio do formulário, inspeção de métricas GA4 ou confirmação da rotina externa do Muse. As conclusões sobre esses pontos são classificadas como pendências, não como falhas comprovadas.
