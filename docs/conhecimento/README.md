# Base de conhecimento

Referências e lições para consultar quando o projeto pedir. **Nada aqui é obrigatório nem vem instalado.**
O que é regra fica em [standards/](../standards/) e no `AGENTS.md`, que vencem em caso de conflito.

| Arquivo | Use quando | Evite quando |
| ------- | ---------- | ------------ |
| [repositorios-avaliados.md](repositorios-avaliados.md) | Alguém sugerir adotar um repositório, skill ou template | O item não está na lista: rode `/avaliar-externo` |
| [interface-e-design.md](interface-e-design.md) | O projeto tem tela, ou ainda não tem identidade visual | API, biblioteca ou ferramenta de linha de comando |
| [seguranca.md](seguranca.md) | Há login, dados pessoais, rota pública ou fornecedor novo | Protótipo descartável e sem dados reais |
| [testes-e-qualidade.md](testes-e-qualidade.md) | Escolher testes de navegador, de permissão ou busca de código sem uso | Projeto que ainda não tem testes básicos: comece por eles |
| [seo-local.md](seo-local.md) | Site público de um negócio com endereço | Sistema interno ou atrás de login |
| [trabalho-com-ia.md](trabalho-com-ia.md) | Configurar agentes, skills ou revisão por IA | — |

## Como manter

- Uma lição entra quando custou tempo de verdade ou quando evitou um erro. Escreva o que fazer, não a história.
- Registre data e versão do que pode envelhecer. Confira de novo antes de usar algo com mais de 6 meses.
- **Este repositório é público:** nunca registre nome de cliente, endereço interno, falha aberta de outro projeto ou
  dado pessoal.
- Quando uma lição passar a valer para todo projeto, mova para `docs/standards/` e deixe só o link.
