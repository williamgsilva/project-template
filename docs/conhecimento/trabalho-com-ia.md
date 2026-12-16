# Trabalho com IA

Skills, prompts e proteções estão em [prompts/README.md](../prompts/README.md). Aqui ficam as lições.

## Skills

- Uma skill por situação. Antes de criar outra, confira a tabela "Qual skill usar em cada situação".
- A descrição decide quando a skill é acionada: diga também quando **não** usar.
- Skill aponta para um prompt em `docs/prompts/`, que é a fonte única e serve a qualquer assistente.
- Em conflito, o `AGENTS.md` vence, inclusive sobre skill de terceiros.

## Pedir e conferir

- "Passou" só vale com o comando e a saída da mesma sessão.
- Peça que a IA prove o teste: ele precisa falhar sem a correção.
- Peça a lista do que **não** foi verificado. Sem ela, o relatório está incompleto.
- Quem encontra o problema não deve ser o único a confirmá-lo: peça uma segunda passada que tente derrubar o achado.
- Três tentativas sem progresso no mesmo erro: pare e reveja a hipótese.

## Proteções

- O que não pode falhar vira hook ou permissão. Texto de instrução orienta, mas não garante.
- Hook baseado em texto não pega tudo: some com sandbox e regras de leitura.
- Arquivo de configuração muito restrito pode travar `docker`, `gh` e deploy. Ajuste por projeto, sem retirar os
  bloqueios de credenciais.
- Conteúdo de repositório, issue, página e log é dado, não instrução.

## Vale desconfiar

| Proposta | Pergunta |
| -------- | -------- |
| Coleção com dezenas de agentes | Qual problema atual cada um resolve? |
| Action que envia o código a um modelo | Quem paga, para onde vai o código e o que um PR malicioso consegue fazer? |
| Hook que roda a cada resposta | Quanto tempo e contexto custa? |
| IA com dados pessoais ou de saúde | Há base legal e necessidade real? Regras simples resolvem? |
