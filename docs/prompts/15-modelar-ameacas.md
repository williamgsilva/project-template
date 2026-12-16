# 15 — Modelar ameaças antes de codar

Use **antes** de implementar algo que toque autenticação, dados pessoais, pagamentos, upload, integração
externa, rota pública ou IA. Para revisar código pronto, use [04-review](04-review.md).

```text
Feature: <descrição, spec ou issue>

Leia docs/security/threat-model.md e docs/standards/seguranca.md. Não escreva código ainda.

1. Dados e pessoas: que dados entram, saem e ficam guardados? São pessoais ou sensíveis? Por quanto
   tempo? Quem deveria vê-los e quem não deveria?
2. Fronteiras: onde a entrada deixa de ser confiável (rota pública, webhook, arquivo, fila, resposta de
   terceiro)? Desenhe o fluxo em poucas linhas.
3. Ameaças (STRIDE) em cada fronteira. Pergunte sempre:
   - Trocar um identificador mostra ou altera o dado de outra pessoa?
   - A resposta, o erro ou o tempo de resposta revelam se alguém existe no sistema?
   - Duas requisições ao mesmo tempo quebram alguma regra? E a mesma requisição repetida?
   - Um robô consegue abusar disso (custo, mensagens, esgotar vagas)?
   - Algum segredo ou dado pessoal vai parar em log, URL, erro ou serviço de terceiro?
   - O que acontece se o serviço externo falhar, demorar ou mentir?
4. Para cada ameaça: risco, proteção e o teste que prova a proteção. Reaproveite as proteções que já
   existem, citando o arquivo.
5. Risco que ficar sem proteção só é aceito por mim, com motivo registrado.

Entregue as linhas novas do registro de ameaças, a lista de testes a escrever e as dúvidas abertas.
Depois do meu ok, atualize o threat-model.md.
```

No `/spec`, esta etapa é a seção de ameaças do `design.md`. No `/planejar`, é a seção Riscos.
