# Execução em ondas

Uma onda agrupa tarefas que podem avançar ao mesmo tempo. Para dividir o plano, registre por tarefa:

- Objetivo e resultado verificável.
- Arquivos que o agente pode alterar e contexto que precisa ler.
- Dependências, inclusive indiretas.
- Recursos que a implementação ou os testes modificam, como porta, banco, cache, processo
  ou diretório de build.
- Como verificar o resultado e o que deve ser devolvido ao coordenador.

Tarefas entram juntas em uma onda quando independem umas das outras, escrevem em arquivos distintos
e usam recursos mutáveis separados ou isolados. Coloque tarefas em sequência quando houver dúvida
sobre escopo ou independência. Uma worktree separa o checkout e o índice do Git. Avalie portas,
bancos e serviços à parte.

## Executar uma onda

1. Despache juntos os agentes autorizados para a onda. Envie um briefing curto a cada um, com as
   instruções do projeto aplicáveis à tarefa e o que pode alterar.
2. Ao acabar sua parte, cada agente devolve os arquivos alterados, as checagens e pendências.
   Os implementadores deixam as alterações para o coordenador integrar.
3. O coordenador verifica os diffs, roda as checagens combinadas e resolve conflitos. Se houver
   commit autorizado, ele prepara e registra os commits em sequência. Para revisão, delimite
   a mudança por commits conhecidos ou pelo estado atual da árvore de trabalho.
4. Comece a onda seguinte quando suas dependências estiverem verificadas. Caso um agente falhe
   ou seja interrompido, confirme que ele parou e revise as mudanças parciais antes de retomar a
   tarefa ou repassá-la. Continue o trabalho independente enquanto isso for seguro.

## Exemplo

Uma mudança em `src/report-labels.ts` e uma em `src/search/format.ts` podem rodar juntas se
tiverem testes com recursos independentes. Uma terceira tarefa que ajusta a tela de relatórios
com base no novo formato depende da primeira e entra em outra onda. Se os testes das duas
primeiras tarefas precisarem da mesma porta, execute essa verificação em sequência.

O fluxo adapta as ondas do [Vibe Coding Toolkit](https://github.com/soumatheusgomes/vibe-coding-toolkit/blob/main/docs/prompts/05-parallel-wave-dispatch.md) e os briefings do [Superpowers](https://github.com/obra/superpowers).
