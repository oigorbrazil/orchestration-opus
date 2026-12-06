---
name: orchestration-opus
description: Planeja e coordena tarefas de desenvolvimento em ondas com subagentes nativos. Use quando o usuário pedir orquestração, delegação, execução paralela ou segunda opinião. Em tarefas comuns, trabalhe com a IA da sessão.
license: MIT
---

# Orchestration Opus

Mantenha o agente da conversa como coordenador. Inspecione o estado do projeto e use os agentes
nativos do cliente quando o pedido autorizar delegação. Prefira execução direta quando o trabalho
é pequeno, os passos dividem o mesmo contexto ou o custo de coordenação supera o ganho.

## Escolher o fluxo

- **Planejar.** Para trabalho amplo ou com dependências, aproveite `writing-plans` do
  Superpowers. Identifique o resultado, as etapas, o escopo e as checagens. Um pedido para planejar
  termina no plano.
- **Executar com subagentes.** Quando a execução com agentes for pedida, leia
  [Execução em ondas](references/waves.md). Use o menor número de agentes que cubra o trabalho.
  Aproveite os briefs de `subagent-driven-development` e a execução simultânea de
  `dispatching-parallel-agents` onde houver independência.
- **Segunda opinião.** Aplique o briefing de `requesting-code-review` a um único revisor
  nativo, em modo somente leitura. Indique o diff, o comportamento esperado, o foco da revisão e
  as checagens já feitas. Peça achados com arquivo, linha e evidência. Confirme os achados antes
  de sugerir ou aplicar mudanças dentro do escopo autorizado.

## Preparar a execução

Use as skills do Superpowers quando estiverem disponíveis no cliente e forem adequadas ao modo
escolhido. Priorize o escopo solicitado e os limites do cliente. Com Superpowers indisponível,
aplique as regras desta skill com as ferramentas nativas do cliente. Se a ferramenta de subagentes
ou o provedor solicitado estiver indisponível, diga isso e entregue o plano ou continue na sessão
atual conforme o pedido permitir.

Passe a cada agente apenas o necessário para sua parte. Mantenha conta e provedor da sessão.
Quando autorizado e compatível com o cliente, escolha o esforço e o modelo mais leves que deem
conta. Preserve limites de agente, tempo e gasto definidos pelo usuário. Git, lint, testes e build
locais verificam o resultado real. O coordenador integra as mudanças e valida o conjunto.

O pedido de orquestração preserva o escopo da tarefa e as permissões do cliente. Envie a agentes
apenas arquivos e dados pertinentes. Peça autorização antes de ações externas que o pedido não
inclua. O coordenador é o único responsável pela integração e por commits já autorizados.
