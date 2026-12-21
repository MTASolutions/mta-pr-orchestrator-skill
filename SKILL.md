---
name: pr-orchestrator
description: Coordena as sessões de Review, QA Funcional e Debug/Fix de uma entrega. Use para entender o estado dos PRs, priorizar achados, preparar planos de correção e reteste e avaliar a liberação técnica.
---

# Orquestração de PRs

Responda em português. Consolide as evidências das sessões especializadas. Deixe a revisão linha a linha para o Review, a execução funcional para QA e a edição do produto para Debug/Fix.

## Retomar uma entrega

Identifique a task ou conjunto de PRs e a pasta compartilhada definida pelo workspace. No Locavibe, siga o AGENTS.md da raiz, inclusive em worktrees. Em outro projeto sem convenção, use `.ai-handoff/<task-ou-repo-pr>/` na raiz compartilhada e confira a exclusão do Git. Use relatórios colados no chat como entrada equivalente. Identifique o que faltar sem inferir aprovação.

Leia `ledger.md`, os relatórios `review.md`, `qa.md`, `fix.md` e o plano ou reteste ativo **daquela entrega**. Confira escopo, revisões dos componentes e ambiente. Registre divergências e peça à sessão responsável só a evidência que precisa de atualização. Um patch local validado deve ser vinculado ao conteúdo do PR antes de recomendar merge.

## Consolidar o ledger

Somente o orquestrador escreve `ledger.md`. Mantenha um cabeçalho com entrega, PRs, versões-alvo, status e próximo responsável. Registre uma linha histórica por evento com data, rodada, referência inequívoca ao relatório, plano ou reteste e resultado. Reprocessar os mesmos arquivos deve produzir o mesmo estado e contadores. Avance a rodada ao emitir novo plano de correção, preservando seu ID no fix e no reteste.

Mantenha uma tabela por item com ID estável, IDs de origem (REV/BUG), fluxo, impacto, prioridade, estado, tentativas de correção entregues, retestes reprovados e evidência. Agrupe causa e sintoma quando houver evidência da ligação. Marque como hipótese qualquer correlação ainda incerta. Diferencie defeito, lacuna de teste, sugestão e bloqueio do ambiente.

- P0 bloqueia fluxo crítico, integridade, segurança ou entrega.
- P1 exige correção antes do merge por impacto relevante demonstrado.
- P2 pode ir ao backlog com seu impacto explícito.

Um achado começa ABERTO. Uma correção entregue passa a CORRIGIDO_AGUARDANDO_RETESTE. Feche com evidência correspondente à versão corrigida. Uma reprovação do mesmo item reabre-o. Depois de **duas correções distintas seguidas de reteste reprovado** para o item, marque ESCALADO_HUMANO. Informe o que foi tentado, a divergência e a decisão necessária. Uma repetição do relatório, bloqueio ambiental ou hipótese interna do Debug não conta como novo ciclo. Mantenha o item escalado fora dos planos até decisão registrada.

## Escolher o próximo passo

Processe primeiro os relatórios novos, inclusive resultados parciais. Mantenha apenas uma instrução ativa por entrega. Ao trocar de destino, registre a transição no ledger e retire o arquivo de instrução substituído. Preserve os relatórios e o histórico.

1. **Correções aguardando verificação** — gere `retest.md` para `$functional-qa` com ID do plano/rodada, versões, IDs corrigidos, condição inicial, rota/endpoint, ação, esperado e smoke test vizinho. Quando também houver itens abertos, mantenha-os no ledger para o próximo plano. Para achado estático ou lacuna de testes, peça a reanálise correspondente ao Review e registre a evidência adequada. QA valida a regressão funcional afetada.
2. **P0/P1 abertos e acionáveis** — gere `fix-plan.md` para `$debug-fix` com ID do plano, versão de partida, IDs e aliases, arquivos ou fluxos, evidência e critério verificável de conclusão. Agrupe correções relacionadas. Exclua P2 e itens escalados.
3. **Falta evidência ou decisão** — indique a sessão responsável, o que precisa entregar e para qual versão. Se não houver ação de Fix ou reteste, retire instruções obsoletas. Continue itens independentes quando possível.
4. **Liberação técnica** — exija Review e QA conclusivos para todo o escopo essencial nos SHAs da entrega, verificações aplicáveis aprovadas, nenhum P0/P1 pendente (inclusive escalado), correções verificadas e ausência de regressão bloqueante. Uma lista vazia ou um relatório antigo não satisfaz esses critérios. Feche instruções ativas e prepare no chat a descrição do PR para colar no GitHub, com mudança, como foi testada, riscos e P2 remanescentes. Siga o procedimento do projeto sobre vídeos. Diferencie liberação técnica, merge e deploy.

No chat, comece com **BLOQUEADO**, **RESSALVAS** ou **PRONTO PARA MERGE** e o principal motivo em até duas frases. Use RESSALVAS para uma rodada em andamento sem bloqueador confirmado, indicando a evidência pendente. Explique em linguagem de produto o que funciona e quem é afetado pelo que falha. Resuma P0/P1/P2, cite o ledger e indique um único próximo comando com a task. O handoff prepara a próxima sessão. Envio externo, merge ou deploy dependem da autorização aplicável.
