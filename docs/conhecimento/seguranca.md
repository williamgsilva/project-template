# Segurança

As regras estão em [seguranca.md](../standards/seguranca.md). Aqui ficam padrões de erro e de solução que se repetem.

## Padrões que valem conferir em todo projeto

| Situação | Erro comum | Como fazer |
| -------- | ---------- | ---------- |
| Renovação de sessão com troca do token | Ler, conferir e depois revogar: duas chamadas juntas geram duas sessões | Revogar com condição no próprio UPDATE (`WHERE revoked_at IS NULL`) e conferir se mudou 1 linha. Trate 0 como reuso |
| Código de uso único, vaga, cupom ou estoque | Conferir e depois gravar | Restrição única, trava ou UPDATE condicional, com teste de chamadas simultâneas no banco real |
| Travas em mais de uma tabela | Ordem diferente em cada fluxo termina em deadlock | Uma ordem única, sempre começando pelo mesmo recurso |
| Rota nova | Nasce aberta por esquecimento | Teste que percorre todas as rotas e reprova a que não está na tabela |
| Ordem das verificações | Validar o corpo antes do login revela os campos e gasta recurso | Conferir o login antes de ler o corpo |
| Webhook | Aceitar quando a assinatura falta | Recusar sem assinatura válida, comparar em tempo constante e tolerar repetição |
| Resposta pública | Mensagem diferente revela quem está cadastrado | Resposta única e genérica |
| Token em endereço | Vai parar no log e no histórico | Mascarar no log; guardar só o hash no banco |
| Mudança de papel ou desativação | O token de acesso antigo continua valendo | Token curto e sessões revogadas na mesma operação |
| Resposta de login | Pode ser guardada por um cache | `Cache-Control: no-store` |

## Auditoria

- Separe o que foi **executado** do que foi **lido**. Termine com o que ficou fora.
- Quem achou tenta derrubar o próprio achado antes de reportar.
- Procure também o que foi **retirado**: permissão, validação, limite de requisições.
- Uma sonda de disputa pode derrubar a sessão usada no resto da auditoria: rode-a separada.
- Repositório público: descreva a falha no canal privado de segurança, nunca em issue ou documento aberto.

## Dependências e fornecedores

- Priorize pela exploração real (catálogo [KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) e
  [EPSS](https://www.first.org/epss/)), não só pela nota.
- Fixe ações da CI e imagens pelo SHA ou digest, com atualização automática por PR.
- Varredura de segredos só nos arquivos do git: evita ler credenciais locais e reduz ruído.
- Segredo fictício de teste deve parecer fictício (`'x'.repeat(32)`), ou o gitleaks reprova a entrega.
