# MTA PR Orchestrator

Skill para Codex que acompanha uma entrega entre as sessões de Review, QA e Debug/Fix. Ela reúne os achados por impacto, registra o histórico de cada correção e indica qual sessão deve agir em seguida.

## Instalação

Para uma nova instalação, execute no terminal.

```bash
git clone https://github.com/MTASolutions/mta-pr-orchestrator-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/pr-orchestrator"
```

## Uso

Abra o Codex no workspace da entrega e identifique o repositório, o PR e o autor. Use a mesma conversa de Orquestração por três ou quatro PRs. Após `/new`, envie `Orquestração` para registrar o novo destino no lote.

```text
$pr-orchestrator Consolide o Review e o QA do PR 42. O que impede o merge e quem deve agir agora?
```

O orquestrador lê os relatórios da pasta indicada no `AGENTS.md` ou aceita os resultados colados na conversa. Mantém o histórico em `ledger.md` e, quando há trabalho pendente, prepara `fix-plan.md` para correção ou `retest.md` para QA.

[Guia do pipeline e diagrama](docs/ai-pipeline.md) · [Instruções da skill](SKILL.md) · [Licença MIT](LICENSE)
