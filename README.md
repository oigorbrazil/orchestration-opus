# Orchestration Opus

Skill independente para planejar, delegar e revisar trabalho de desenvolvimento com os
subagentes nativos do Claude Code ou do Codex. O modo de execução usa uma IA como padrão e
reserva a delegação para pedidos que se beneficiam de revisão ou paralelismo.

## Uso

1. Adicione a pasta `skills/orchestration-opus` à pasta de skills do seu cliente.
2. Abra uma sessão que descubra a skill e peça, por exemplo, “Use Orchestration Opus para
   dividir este plano em ondas e executar as tarefas independentes”.
3. Para uma revisão focada, peça “Use Orchestration Opus para dar uma segunda opinião sobre
   este diff, com foco nos testes de regressão”.

As skills do Superpowers são usadas quando disponíveis. A execução depende das ferramentas
nativas e das permissões do cliente.

## Fontes

- [Superpowers](https://github.com/obra/superpowers), para planejamento, briefings, delegação
  e revisão focada.
- [Subagent Orchestration](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/main/docs/tools/02-subagent-orchestration.md),
  do Vibe Coding Toolkit, para independência de tarefas, execução em ondas e integração.

Licença [MIT](LICENSE).
