# Testes e qualidade

As regras estão em [testes.md](../standards/testes.md). As ferramentas abaixo são **opcionais** e dependem da stack.

| Ferramenta | Use quando | Cuidados |
| ---------- | ---------- | -------- |
| [Playwright](https://playwright.dev) + [axe](https://github.com/dequelabs/axe-core-npm) | Site ou painel com fluxo que não pode quebrar | Poucos fluxos, num job separado da CI. Mantenha uma versão só do `playwright-core` |
| [knip](https://knip.dev) | Projeto JavaScript ou TypeScript com mais de um pacote | Comece como relatório e confira cada item à mão |
| [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y) | React com ESLint até a versão 9 | Em 2026-12 não declarava suporte ao ESLint 10. O axe no navegador cobre parte do mesmo |
| [fast-check](https://fast-check.dev) | Função com muitas combinações (telefone, fuso, intervalos) | Não substitui os exemplos que documentam a regra |

## Permissão em todas as rotas

1. Registre as rotas da aplicação com as funções finais trocadas por uma resposta fixa, sem banco.
2. Mantenha uma tabela com cada rota e o papel exigido.
3. Teste sem login (401), com papel errado (403) e com o certo (passa).
4. Reprove a rota que existe e não está na tabela, e a que está na tabela e não existe mais.
5. Prove o teste: retire a proteção de uma rota e veja falhar.

## Navegador sem atalhos perigosos

- **Nunca** crie um código mestre ou rota de teste que possa existir em produção.
- Para confirmação por mensagem, faça o teste enviar o webhook **assinado** com a chave do ambiente de teste. O caminho
  é o real, e não há porta dos fundos.
- Use um banco só do teste, recriado a cada execução.
- Limite de requisições por IP: dê a cada teste o seu próprio endereço, se o servidor de teste confia no proxy.
- Selecione por papel e nome visível, e não por classe CSS.

## Testes que falham às vezes

- Passa sozinho e falha na suíte: suspeite de máquina ocupada. Aumente o tempo de espera **assíncrona** global em vez de
  espalhar pausas.
- Aumentar o tempo só vale depois de provar que a causa é carga, e não disputa no código.
- Disputa se testa com repetição: o teste precisa falhar sempre sem a proteção.
