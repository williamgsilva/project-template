# Repositórios avaliados

Avaliados em **2026-12-15**, lendo o README e os arquivos principais. Nenhum foi instalado nem executado.
O SHA é a versão lida: se o repositório mudou, avalie de novo com `/avaliar-externo`.

- **Adaptar:** a ideia foi reescrita com as nossas palavras neste template.
- **Estudar:** serve de consulta num caso específico.
- **Rejeitar:** não usar.

| Repositório | SHA | Licença | Veredito | Motivo |
| ----------- | --- | ------- | -------- | ------ |
| [abinauv/dental-erp](https://github.com/abinauv/dental-erp) | `6fc4282059a7` | MIT | Estudar | Bom mapa de funções de um sistema odontológico. Outra stack: só ideias, sem copiar código |
| [HardikQuantumCybernetic/hardik-dental](https://github.com/HardikQuantumCybernetic/hardik-dental) | `8cf9b704a602` | MIT | Rejeitar | Parado há meses e sem práticas básicas de segurança |
| [wasp-lang/open-saas](https://github.com/wasp-lang/open-saas) | `a7a9966b8469` | MIT | Estudar | Referência de SaaS com assinatura, mas depende do framework Wasp |
| [shinpr/ai-coding-project-boilerplate](https://github.com/shinpr/ai-coding-project-boilerplate) | `19d1692a2a2e` | MIT | Adaptar (`knip`) | O resto substituiria a nossa estrutura e depende de muitos subagentes |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `18e8440f8e9e` | Sem licença no repositório | Adaptar ideias | A checklist de interface está em [web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines) (MIT, `434b7f913646`). Regras de React: consulta, muitas são só de Next.js |
| [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) | `a772af1462db` | MIT | Estudar | Útil em projeto ainda sem identidade visual |
| [Consensys/repo-security-review](https://github.com/Consensys/repo-security-review) | `3d418af41cb3` | Sem licença | Adaptar ideias | Validador separado, proteção removida e cobertura declarada. Não copiar texto |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) | `0c6a49f1fa56` | MIT | Não instalar | Exige chave paga, envia código para fora e admite não resistir a injeção de prompt. O `/security-review` nativo cobre |
| [jassics/awesome-claude-security](https://github.com/jassics/awesome-claude-security) | `b78a6bc74ea1` | GPL-3.0 | Adaptar ideias | Teste de permissão por rota. Não copiar texto, por causa da licença |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | `d58092ecba03` | MIT | Rejeitar | Os agentes lidos são listas genéricas; um que só revisa tem permissão para editar |
| [awesome-skills/code-review-skill](https://github.com/awesome-skills/code-review-skill) | `4850184dfd77` | MIT | Adaptar ideias | Gravidade dos achados e ângulo de concorrência |
| [mistyhx/frontend-design-audit](https://github.com/mistyhx/frontend-design-audit) | `40c9a5f91a52` | MIT | Adaptar | Heurísticas de interface, só no modo de avaliação |
| [obra/superpowers](https://github.com/obra/superpowers) | `522986dabe61` | MIT | Adaptar ideias | Evidência antes de concluir e causa raiz. Inteiro, injeta regras em toda sessão e obriga subagentes |
| [vmarafetti/crit](https://github.com/vmarafetti/crit) | `87a6c56a8b71` | MIT | Adaptar ideias | Formato do achado, dados estruturados e padrões enganosos |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `952435f63ace` | MIT | Rejeitar | Hook que roda a cada resposta e efeitos visuais obrigatórios |
| [jhuse25/anti-slop-design-skills](https://github.com/jhuse25/anti-slop-design-skills) | `cf80583a273b` | MIT | Estudar | Útil em projeto ainda sem identidade visual |

## Lições desta avaliação

- Popularidade não é segurança: olhe o que o projeto **executa** (hooks, scripts, MCP) antes da lista de recursos.
- Sem licença quer dizer todos os direitos reservados: use a ideia, nunca o texto.
- Skill que busca regras na internet a cada uso pode mudar sem revisão. Copie fixada por SHA.
- Pacote grande costuma valer por duas ou três ideias. Reescrevê-las custa menos que conviver com o resto.
