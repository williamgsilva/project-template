---
name: triar-vulnerabilidades
description: >-
  Decide o que fazer com um alerta de dependência (CVE, GHSA, npm audit, Trivy, Dependabot): confirma alcance e exploração real e recomenda corrigir agora, no ciclo ou aceitar com prazo.
argument-hint: "<CVE/GHSA, pacote ou saída do scanner>"
---

Alerta: $ARGUMENTS

Siga exatamente `docs/prompts/16-triar-vulnerabilidades.md` (leia o arquivo agora).

- Somente leitura até a aprovação da correção.
- Não envie nome do projeto nem dados do código em buscas externas.
- Nunca desligue o scanner; exceção só por ID, com motivo e validade.
