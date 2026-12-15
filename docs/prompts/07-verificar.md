# 07 — Verificar em execução

Testes e typecheck provam que a CI passa, não que a mudança funciona para quem usa.
**Verificar é executar o sistema, levar o fluxo até o código alterado e observar o resultado.**
Rode depois de `make check` e antes de abrir o PR.

```text
Verifique que a mudança desta branch funciona de verdade (git diff main...HEAD).

1. Leia o diff e a descrição da tarefa. Se os dois discordarem, isso já é um achado.
2. Identifique a superfície onde o usuário (pessoa ou sistema) encontra a mudança:
   - CLI: execute o comando e capture a saída
   - API/servidor: suba a aplicação e envie a requisição (curl/httpie), capture a resposta
   - Interface web: abra no navegador (ou Playwright) e capture a tela
   - Biblioteca: use pela API pública do pacote, não importando arquivos internos
   - Pipeline de CI: valide localmente (ex.: actionlint) e peça para EU disparar o workflow
     (exige push e gasta minutos de CI)
   Função interna não é superfície: siga até quem a chama e chegue a uma das opções acima.
3. Exercite o caminho feliz, pelo menos um caso de erro e um caso de borda.
4. Não conta como verificação: rodar testes de novo, importar a função e chamá-la num
   script, ou "ler o código e concluir que está certo".
5. Correção de bug: prove que o teste novo FALHA sem a correção e passa com ela. Em disputa ou
   concorrência, repita várias vezes dos dois jeitos. Teste que passa sem a correção não prova nada.
6. Mudança em tela: confira celular, tablet, notebook e monitor, o caminho só com teclado e
   movimento reduzido (medidas em docs/standards/interface.md).
7. Cada afirmação precisa de evidência desta sessão: "passou" exige o comando e a saída.

Entregue: comandos executados, saída observada (resumida) e veredito por cenário
(funciona / não funciona / não foi possível verificar, e o motivo). Termine com "Não verificado":
aparelhos, navegadores, integrações e cenários que ficaram de fora.
```

Cole a evidência (comandos + saída ou print) na seção **Verificação** do PR.
