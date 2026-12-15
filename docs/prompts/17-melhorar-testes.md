# 17 — Melhorar os testes

Use para encontrar o que os testes **não pegariam**. Cobertura alta não basta: um teste pode passar com o
código errado. Para um bug que já apareceu, comece por [14-depurar](14-depurar.md).

```text
Alvo: <módulo, fluxo ou mudanças da branch>

Leia docs/standards/testes.md e os testes que já existem. Não altere código de produção.

1. Liste os comportamentos que importam: regras de negócio, dinheiro, permissões, dados pessoais.
2. Para cada um, procure o teste que falharia se ele quebrasse. Não existe? É uma lacuna.
   Olhe com atenção:
   - Permissão: cada rota, sem login e com cada papel; acesso ao registro de outra pessoa.
   - Disputa: duas requisições ao mesmo tempo no banco real, repetidas várias vezes.
   - Repetição: a mesma mensagem ou webhook chegando duas vezes.
   - Tempo: fuso, virada do dia, prazo exato, horário de verão.
   - Falha externa: timeout, erro e resposta malformada.
   - Limites: vazio, um, máximo, acima do máximo, acento, texto enorme.
3. Desconfie dos testes atuais: sem assert de resultado, mock do próprio código testado, espera por
   tempo fixo, nome que não diz o cenário.
4. Ordene as lacunas por dano × chance e me mostre antes de escrever.
5. Escreva os testes aprovados e PROVE cada um: quebre o código de propósito, veja falhar pelo motivo
   certo, restaure e veja passar. Em disputa, repita o bastante para falhar sempre sem a proteção.

Entregue: lacunas encontradas, testes escritos, a prova (falhou sem / passou com) e o que ficou de fora.
Se um teste novo revelar um bug, pare e me avise: a correção é outra tarefa.
```
