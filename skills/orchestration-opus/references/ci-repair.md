# Reparo de CI

Fluxo sob demanda para uma checagem que falhou no GitHub Actions. Baseado no `gh-fix-ci` das
skills curadas da OpenAI. Use a skill quando estiver instalada; sem ela, siga estes passos com o
GitHub CLI.

## Investigar sem alterar

1. Confira o login com `gh auth status`. Sem acesso, diga isso e pare.
2. Encontre a execução pelo commit ou pela branch:
   `gh run list --commit <sha>` ou `gh pr checks <número>`.
3. Veja os jobs e os passos: `gh run view <id> --json jobs`.
4. Leia só o log do que falhou: `gh run view <id> --log-failed`.
5. Separe três casos antes de corrigir:
   - **Falha do código ou dos testes:** há passo com erro e evidência no log.
   - **Falha de infraestrutura:** job cancelado sem passos, fila esgotada, runner indisponível,
     queda de rede. Não há o que corrigir no código. Relate a evidência e ofereça rodar de novo.
   - **Checagem externa:** fora do GitHub Actions, pode expor só um link de detalhes. Registre
     esse limite e não invente o conteúdo do log.

## Explicar e corrigir

Explique a causa com o trecho do log, o arquivo e a linha. Investigar não autoriza editar,
comentar, enviar, fazer merge, mudar segredos ou rodar de novo workflows privilegiados: peça
autorização para cada ação que o pedido não incluiu.

Com autorização, faça a menor correção que resolve a causa. Rode localmente as checagens que
reproduzem a falha e relate o resultado local separado do resultado remoto. Depois do envio,
informe o commit e a execução que validam a correção. Remova tokens e dados pessoais de trechos de
log antes de mostrá-los.
