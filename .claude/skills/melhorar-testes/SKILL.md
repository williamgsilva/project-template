---
name: melhorar-testes
description: >-
  Encontra o que os testes não pegariam (permissões, disputa, repetição, tempo, falha externa, limites) e escreve testes provados, que falham quando o código está errado. Para um bug já conhecido, use depurar.
argument-hint: "<módulo, fluxo ou mudanças da branch>"
disable-model-invocation: true
---

Alvo: $ARGUMENTS

Siga exatamente `docs/prompts/17-melhorar-testes.md` (leia o arquivo agora).

- Mostre as lacunas em ordem de risco antes de escrever.
- Não altere código de produção, salvo para provar que o teste falha, e restaure em seguida.
- Bug revelado por teste novo: pare e avise.
