# 04 — Code review

Dois prompts: **review geral** (bugs + qualidade) e **review de segurança**. Rode os dois
antes do review humano. São independentes: um procura bugs, o outro procura vulnerabilidades.

## Review geral (por ângulos)

```text
Revise as mudanças desta branch em relação à main (git diff main...HEAD, mais as mudanças
não commitadas em git diff HEAD). Use AGENTS.md e docs/standards/ como critério.

Analise cada ângulo (A a L) separadamente, sem misturar:

A. Linha a linha — para cada linha alterada pergunte: que entrada, estado, timing ou
   plataforma torna esta linha errada? (condição invertida, off-by-one, nulo, await
   esquecido, zero tratado como falso, variável errada por copiar/colar, erro engolido).
   Leia a função inteira em volta: bug em linha não alterada de função tocada também conta.
B. Comportamento removido — para cada linha apagada ou substituída, diga que garantia ela
   dava (validação, tratamento de erro, teste) e onde o código novo restabelece essa
   garantia. Se não restabelece, é um achado. Dê atenção a controle de segurança retirado:
   checagem de permissão, validação, limite de requisições, escape, log de auditoria.
C. Chamadas cruzadas — para cada função alterada, encontre quem a chama e verifique se a
   mudança quebra algum chamador (nova pré-condição, retorno diferente, nova exceção).
D. Arquitetura — regra de dependência entre camadas e módulos (docs/standards/estrutura-de-pastas.md).
E. Testes — o comportamento alterado está coberto? Os testes falhariam se o código estivesse errado?
F. Reuso e simplificação — código que reimplementa algo existente (cite o helper),
   complexidade desnecessária, estado derivável, código morto.
G. Eficiência — trabalho repetido, I/O em loop, N+1, operações independentes em sequência.
H. Causa raiz — a correção ataca a causa ou só tapa o sintoma com um caso especial?
I. Falhas silenciosas — catch vazio ou genérico demais, erro convertido em null/lista
   vazia/valor padrão sem log, fallback que esconde a falha do usuário, log sem contexto ou
   com nível errado, stack trace perdido ao relançar, I/O de rede/arquivo/banco sem timeout,
   operação em várias etapas sem rollback, mock/fake usado fora dos testes.
J. Concorrência — o que acontece se dois pedidos chegarem juntos, ou o mesmo chegar duas vezes?
   Ler e depois gravar sem trava, restrição única ou checagem no próprio UPDATE; travas
   pegas em ordens diferentes (deadlock); job ou webhook que não é idempotente.
K. Dados pessoais (LGPD) — a mudança coleta, mostra, guarda ou envia dado pessoal? Há
   necessidade, consentimento quando preciso, prazo e exclusão? Algo vai para log, URL, erro
   ou terceiro? A resposta pública revela se alguém está cadastrado?
L. Interface — só se a mudança toca tela: teclado e foco, nome acessível, erro no campo,
   celular, estados vazio/erro/carregando (docs/standards/interface.md).

Para cada achado:
- arquivo:linha
- gravidade: bloqueia (não pode ir para a main) / importante / detalhe
- cenário de falha concreto: "com a entrada X no estado Y, acontece Z" (obrigatório)
- correção sugerida e esforço (P / M / G)

Segunda passada, antes de entregar: releia o código de cada achado tentando DERRUBÁ-LO. Há
proteção em outra camada? O estado é mesmo possível? Se cair, descarte. Se não der para
confirmar, marque como "a confirmar" e diga o que falta.

Regras:
- Sem cenário de falha concreto, não é achado: descarte.
- Agrupe achados duplicados (mesma linha ou mesmo mecanismo).
- Não comente estilo que o formatter/linter já cobre.
- Ordene por gravidade. Se um ângulo não tiver achados, diga isso em uma linha.
- Termine com "Não revisado": arquivos ou ângulos que ficaram de fora, e por quê.
- Mais de 400 linhas alteradas à mão: avise que vale dividir o PR.
```

## Review de segurança

```text
Atue como engenheiro de segurança sênior. Revise somente as vulnerabilidades INTRODUZIDAS
pelas mudanças desta branch (git diff main...HEAD), incluindo proteções REMOVIDAS ou
enfraquecidas. Problemas antigos ficam fora.

Antes de julgar, pesquise no repositório quais proteções já existem (validação, ORM,
escape de templates, middleware de autenticação) para não reportar o que já está protegido.

Categorias:
- Injeção: SQL/NoSQL, comando de shell, template, XXE, path traversal, SSRF
- Autenticação e autorização: bypass, escalada de privilégio, IDOR, sessão, JWT
- Criptografia e segredos: chave/senha no código, algoritmo fraco, aleatoriedade insegura,
  validação de certificado desligada
- Execução de código: desserialização insegura, eval, XSS (refletido, armazenado, DOM)
- Exposição de dados: PII/segredos em log, URL ou resposta, detalhes internos em erros
- Abuso de rota pública: falta de limite de requisições onde há custo, envio de mensagem,
  tentativa de adivinhar código ou reserva de recurso

Regras:
- Reporte apenas o que tiver confiança > 80% de ser explorável, com o caminho de ataque
  (de onde vem a entrada controlada pelo atacante até o ponto vulnerável).
- Fora de escopo (tratados por outros processos): negação de serviço por volume de tráfego e
  segredos em disco já cobertos pelo gitleaks.
- Costumam ser alarme falso: UUID aleatório "adivinhável", variável de ambiente como entrada do
  atacante, XSS em framework que já escapa a saída, checagem que falta só no cliente. Token em
  URL registrada em log NÃO é alarme falso.
- Releia cada achado tentando derrubá-lo antes de reportar.
- Para cada achado: arquivo:linha, gravidade, caminho de ataque, correção.
- Se não houver nada com confiança suficiente, diga "nenhuma vulnerabilidade encontrada".
```

> No Claude Code, os comandos nativos `/code-review` e `/security-review` aplicam o mesmo
> método. Estes prompts servem para qualquer ferramenta e documentam o critério do time.
