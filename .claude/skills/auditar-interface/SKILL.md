---
name: auditar-interface
description: >-
  Audita telas inteiras com o sistema rodando (acessibilidade, celular, formulários, estados, padrões enganosos) e gera um relatório, sem corrigir. Não é para revisar o diff da branch: isso é /revisar.
argument-hint: "[telas ou fluxo; padrão: fluxos principais]"
disable-model-invocation: true
---

Alvo: $ARGUMENTS

Siga exatamente `docs/prompts/13-auditar-interface.md` (leia o arquivo agora).

- Somente leitura, exceto o relatório em `docs/auditoria/`.
- Use dados fictícios e ambiente local ou de homologação.
- No fim, pergunte quais achados devo corrigir.
