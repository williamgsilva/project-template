# Interface (só para projetos com tela)

Critérios para construir e auditar telas. Use junto com [13-auditar-interface](../prompts/13-auditar-interface.md).
Alvo: [WCAG 2.2 nível AA](https://www.w3.org/TR/WCAG22/).

Textos próprios, inspirados em
[web-interface-guidelines](https://github.com/vercel-labs/web-interface-guidelines) (MIT, `434b7f913646`) e
[frontend-design-audit](https://github.com/mistyhx/frontend-design-audit) (MIT, `40c9a5f91a52`).

## 1. Acessibilidade

- HTML semântico primeiro: `button` executa ação, `a` navega. Nada de `div` clicável.
- Todo campo tem `label` visível; placeholder não substitui label. Botão só com ícone tem nome acessível.
- Tudo funciona só com o teclado, na ordem visual, e o foco é sempre visível (`:focus-visible`).
- Modal prende o foco, fecha com Esc e devolve o foco a quem o abriu.
- Contraste de texto ≥ 4,5:1 (≥ 3:1 em texto grande, ícones e bordas de campo).
- Cor nunca é o único sinal: acompanhe com texto ou ícone.
- Mensagem que aparece sozinha (erro, sucesso, carregando) é anunciada com `aria-live` ou `role="status"`.
- Um `h1` por página e títulos sem pular nível.

## 2. Formulários

- Tipo, `inputmode` e `autocomplete` corretos (telefone, e-mail, código recebido).
- Erro ao lado do campo, dizendo como corrigir; ao enviar, o foco vai para o primeiro erro.
- Nunca bloquear colar. Nunca apagar o que a pessoa digitou depois de um erro.
- Botão de envio mostra que está processando e impede envio duplicado. O servidor também precisa impedir.
- Avisar antes de sair com mudanças não salvas em formulário longo.
- Peça só o necessário; diga por que pede um dado pessoal.

## 3. Celular e tamanhos de tela

- Alvos de toque com pelo menos 24×24 px (WCAG 2.2); 44×44 px nas ações principais.
- Sem rolagem horizontal da página a 320 px de largura nem com zoom de 200%.
- Campos com fonte ≥ 16 px: abaixo disso o Safari do iPhone dá zoom ao focar.
- Altura com `dvh` e respeito às áreas seguras (`env(safe-area-inset-*)`) em elementos fixos.
- Roteiro mínimo: celular (390×844), tablet (820×1180), notebook (1366×768) e monitor (1920×1080).

## 4. Estados e clareza

- Toda tela com dados tem os estados: carregando, vazio, erro e muitos itens.
- O vazio explica o próximo passo. O erro diz o que aconteceu e o que fazer, sem detalhe técnico.
- Ação destrutiva pede confirmação ou permite desfazer; o botão diz a ação ("Cancelar consulta", não "OK").
- Texto longo, nome grande e número alto não quebram o layout.
- Filtros, abas e paginação ficam na URL, **exceto** quando revelariam dado pessoal.
- Uma ação principal por tela.

## 5. Movimento, desempenho e idioma

- Respeite `prefers-reduced-motion`. Anime `transform` e `opacity`; nunca `transition: all`.
- Imagens com largura e altura definidas; as que estão fora da primeira tela com `loading="lazy"`.
- Datas, horas e dinheiro com `Intl`; números em coluna com `tabular-nums`.
- `lang` correto no documento. Em português, só a primeira letra do título em maiúscula.

## 6. Sem padrões enganosos

- Recusar é tão fácil quanto aceitar; consentimento nunca vem marcado.
- Sem urgência falsa, culpa no botão de recusa ou custo revelado só no final.
- Sair de uma lista é tão simples quanto entrar.
- Não prometa resultado nem exiba número, selo ou depoimento sem origem real.

## 7. O que é automático × manual

O que der para checar sozinho (lint de acessibilidade, axe no navegador, rolagem horizontal) vai para a CI.
Ferramenta automática encontra só parte dos problemas: leitor de tela, clareza dos textos e aparelhos reais
continuam exigindo uma pessoa.
