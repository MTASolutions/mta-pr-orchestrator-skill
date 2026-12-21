---
name: pr-orchestrator
description: Coordena as sessões de Review, QA Funcional e Debug/Fix de uma entrega. Use para entender o estado dos PRs, priorizar achados, preparar planos de correção e reteste e avaliar a liberação técnica.
---

# Orquestração de PRs

Responda em português. Consolide as evidências das sessões especializadas. Deixe a revisão linha a linha para o Review, a execução funcional para QA e a edição do produto para Debug/Fix.

## Retomar uma entrega

### Conectar as sessões do lote

Cada lote usa uma conversa por papel (Review, QA, Fix e Orquestração) para até quatro PRs distintos. O usuário pode trocar após três. Conte cada `org/repo#PR` uma vez, incluindo PRs complementares. Retestes e novas rodadas usam a mesma entrada. Ao trocar de PR, releia o escopo, a fonte da regra, o head e os artefatos da pasta correspondente.

Na primeira mensagem que identifique o papel, inclusive só `Review`, `QA`, `Fix` ou `Orquestração`, registre o ID real da própria conversa no cadastro compartilhado `.ai-handoff/sessoes.md`. Use o ID fornecido pelo Codex. Siga a organização em lotes do workspace. Na ausência de cadastro, crie o primeiro lote com uma vaga para cada um dos quatro papéis e uma lista de PRs. Ao editar, use `flock` em `sessoes.md.lock`, releia o arquivo sob o lock e substitua-o atomicamente. O cadastro contém apenas destinos e referências às pastas dos PRs.

Quem entra ocupa a vaga do próprio papel no lote em formação e avisa a Orquestração via `send_message_to_thread`. Se ela entrar por último, lê o cadastro diretamente. A Orquestração comunica o mapa atualizado aos participantes registrados e encaminha as pendências vigentes aos destinatários que acabaram de entrar. Registre quais IDs receberam cada versão do mapa. Uma conversa já cadastrada retoma o próprio lote. Na troca solicitada, o primeiro novo papel abre o próximo lote se preciso e os demais se juntam a ele. Preserve os destinos dos PRs em andamento até uma transferência explícita. No quarto PR, conclua ou encaminhe as pendências antes de sugerir `/new` para o próximo lote.

Ao entregar uma etapa autorizada, envie uma mensagem ao ID do próximo responsável, com repositório/PR, rodada, SHA, caminho absoluto do arquivo e ação esperada. Review, QA e Fix devolvem os resultados à Orquestração. Ela despacha o plano ao Fix e o reteste ao QA. Registre o envio aceito no artefato do remetente e confira destino, plano e versão antes de reenviar. Se faltar o destino ou a ferramenta, registre o handoff pendente para retomada. A conclusão depende do relatório do destinatário.

### Identificar a pasta do PR

Na raiz compartilhada do workspace (inclusive em worktrees), use `.ai-handoff/pr-<numero>-<autor>/`, por exemplo `.ai-handoff/pr-142-joao/`. Sem PR, use `.ai-handoff/<branch>-<autor>/`. Para o PR, consulte o repositório de destino, número, título, branch de origem e login do autor nos metadados do provedor. Para branch avulsa, use o autor identificado no pedido ou na abertura do handoff. Use o autor do último commit (`git log -1 --format='%an'`) como pista, confirmando a identidade antes de reservar a pasta. Para o caminho, normalize cada valor em minúsculas sem acentos, substitua sequências fora de `[a-z0-9]` por um hífen e remova hífens das pontas. Preserve os valores originais no cabeçalho.

Na configuração do workspace, inclua `/.ai-handoff/` no `.gitignore` da raiz compartilhada. Confira a exclusão antes de criar arquivos. Reserve a subpasta com criação exclusiva. Quem a criar publica primeiro `escopo.md` com repositório, PR/título ou branch e autor. Em pasta existente, confira essa identidade antes de acessar os relatórios. Se estiver em inicialização, aguarde a identificação. Se outra identidade ocupar o mesmo nome, acrescente `--<org>-<repo>`; para branches do mesmo repo que normalizem para o mesmo nome, acrescente os 12 primeiros caracteres do SHA-256 do nome original da branch em UTF-8. Reutilize o caminho confirmado entre rodadas. Se a branch ganhar PR, transfira o histórico para o caminho do PR entre rodadas, com as sessões informadas e sem sobrescrever outra entrega.

Mantenha os seis arquivos de handoff, quando aplicáveis, exclusivamente na pasta do PR em questão. Escreva repositório, PR/título, branch, autor, rodada e SHA (ou versão exercitada) em **cada artefato**. Registre em pastas distintas os links, SHAs e dependências dos PRs complementares. Inclua no encaminhamento o caminho absoluto do arquivo. Confira no cadastro o destino do papel para esse PR e lote. Para um ciclo anterior já em andamento, conclua no caminho documentado e preserve suas referências históricas.

Use relatórios colados no chat como entrada equivalente quando identificarem o PR e a versão. Registre o que faltar para o veredito.

Leia `ledger.md`, os relatórios `review.md`, `qa.md`, `fix.md` e o plano ou reteste ativo **daquela entrega**. Confira escopo, revisões dos componentes e ambiente. Registre divergências e peça à sessão responsável só a evidência que precisa de atualização. Um patch local validado deve ser vinculado ao conteúdo do PR antes de recomendar merge.

## Consolidar o ledger

Somente o orquestrador escreve `ledger.md`. Abra cada ledger com estes campos, preenchendo-os a cada rodada:

| Campo | Conteúdo |
| --- | --- |
| PR / Branch | Repositório de destino, número, título, URL e branch original (ou branch sem PR) |
| Autor | Login original ou autor identificado da branch |
| Rodada atual | Número e data/hora com fuso |
| Semáforo | 🔴 BLOQUEADO, 🟡 RESSALVAS ou 🟢 PRONTO PARA MERGE |
| Versão e próximo responsável | Base/head, ação pendente e sessão responsável |

No resumo ao usuário, mostre PR, autor e semáforo. Para liberar um conjunto de PRs dependentes, exija a conclusão de cada um e evidência sobre os SHAs testados em conjunto. Registre uma linha histórica por evento com data, rodada, referência inequívoca ao relatório, plano ou reteste e resultado. Reprocessar os mesmos arquivos deve produzir o mesmo estado e contadores. Avance a rodada ao emitir novo plano de correção, preservando seu ID no fix e no reteste.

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

### Antes de usar `/new`

1. Atualize e releia o resumo desta conversa e sua entrada no índice de conversas do workspace. No Locavibe ficam em `api/.codex/docs/`. Registre lote e papel na linha única do índice. No resumo, confira cada PR do lote em uma entrada própria com autor, SHA, decisões, evidências, pendências e próximo responsável.
2. Abra `ledger.md` e, quando aplicável, o plano ou reteste vigente. Confira seu cabeçalho, resultado, links de evidência e próxima ação. Registre o caminho absoluto no resumo. Crie apenas os artefatos da etapa alcançada; um bloqueio deve constar com o motivo e o que falta.
3. Entregue o caminho à próxima sessão ou ao usuário conforme o encaminhamento autorizado. Confirme onde a conversa pode ser retomada. Se um registro ou arquivo necessário faltar, complete-o antes de indicar `/new`. Informe quais PRs continuam no lote anterior e onde retomar cada pendência.
