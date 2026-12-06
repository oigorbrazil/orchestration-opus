---
name: orchestration-opus
description: Planeja e coordena tarefas de desenvolvimento em ondas com subagentes nativos. Use quando o usuário pedir orquestração, delegação, execução paralela, segunda opinião, reparo de CI no GitHub Actions ou revisão de segurança. Em tarefas comuns, trabalhe com a IA da sessão.
license: MIT
---

# Orchestration Opus

Mantenha o agente da conversa como coordenador. Inspecione o estado do projeto e use os agentes
nativos do cliente quando o pedido autorizar delegação. Prefira execução direta quando o trabalho
é pequeno, os passos dividem o mesmo contexto ou o custo de coordenação supera o ganho.
Na execução direta, use a IA da sessão, mantenha planejamento, implementação e verificação
no mesmo contexto e escolha esforço maior quando houver uma necessidade concreta.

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
- **Reparar CI.** Quando pedirem para investigar ou corrigir uma checagem do GitHub Actions, leia
  [Reparo de CI](references/ci-repair.md). Distinga falha do código de falha de infraestrutura
  antes de propor mudanças.
- **Revisão de segurança.** Quando pedirem uma revisão de segurança, leia
  [Revisão de segurança](references/security-review.md). É somente leitura, com escopo confirmado.

## Menor mudança completa

Aplique a regra do [Ponytail](https://github.com/DietrichGebert/ponytail) na execução direta e nos briefings: reaproveite o que o projeto já tem antes de adicionar código ou dependências. Escolha a menor mudança legível que cumpra todo o pedido e preserve os contratos, as validações e as verificações necessárias.

Com o RTK ativo, a saída de Git, testes e builds chega resumida. Quando uma decisão depende da
saída completa, como confirmar que algo não existe, diagnosticar uma falha ou revisar um diff, use
`rtk bypass <comando>`. Resumo não prova ausência.

Para uma dúvida concreta de API, migração ou configuração, confirme a versão da biblioteca no projeto. Use o MCP Context7, quando disponível, para buscar apenas o trecho relevante com uma consulta genérica. Sem Context7, consulte a documentação oficial da versão.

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
