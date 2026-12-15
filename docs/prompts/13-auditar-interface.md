# 13 — Auditar a interface

Avalia **telas inteiras** com o sistema rodando. Para olhar só o que mudou na branch, use
[04-review](04-review.md) (ângulo L). Critério: [interface.md](../standards/interface.md).

```text
Alvo: <telas ou fluxo; padrão: os fluxos principais do usuário>

Somente leitura: não corrija nada. Use dados fictícios, nunca dados reais de pessoas.

1. Defina o fluxo e o público: quem usa, em que aparelho, com que pressa.
2. Suba o sistema e percorra o fluxo como essa pessoa. Screenshot sozinho não prova interação.
3. Repita em celular, tablet, notebook e monitor (medidas em docs/standards/interface.md).
   Refaça o caminho só com o teclado e com movimento reduzido.
4. Passe por cada seção do padrão (acessibilidade, formulários, telas, estados, movimento,
   padrões enganosos). Force os estados: vazio, erro, carregando, texto longo.
5. Releia cada achado e tente derrubá-lo: acontece mesmo? Alguém é prejudicado? Gosto pessoal
   não é achado.

Entregue em docs/auditoria/<AAAA-MM-DD>-interface.md:

## Resumo
3 linhas: o que está bom, o que mais atrapalha, o que fazer primeiro.

## Achados
Tabela com ID estável (UI-01…) · gravidade · tela e arquivo:linha · quem é afetado e como ·
critério violado · correção · esforço (P/M/G).
Gravidade: bloqueia (impede a tarefa ou exclui alguém) · importante (atrapalha) · detalhe.

## Pontos fortes
O que não deve ser mexido.

## Não auditado
Telas, aparelhos, navegadores e leitores de tela que ficaram de fora, e por quê.
```
