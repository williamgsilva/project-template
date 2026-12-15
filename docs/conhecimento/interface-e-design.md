# Interface e design

O padrão obrigatório para projetos com tela é [interface.md](../standards/interface.md). Aqui ficam consultas e lições.

## Projeto sem identidade visual

1. Escreva em uma página: quem usa, onde, com que pressa e o que a marca **não** é.
2. Peça três direções realmente diferentes e compare a mesma tela nas três.
3. Registre a escolhida num único arquivo (cores, fontes, espaçamento, cantos, tom dos textos) e siga só ele.

Consulta: [oil-ui](https://github.com/oil-oil/oil-ui) e
[anti-slop-design-skills](https://github.com/jhuse25/anti-slop-design-skills).
Evite efeitos obrigatórios, fotos genéricas e número ou depoimento sem origem real.

## Varredura automática das telas

- Percorra todas as telas nas larguras 320, 390, 820, 1366 e 1920 px, com axe e captura de tela.
- Verifique em cada uma: rolagem lateral, alvo menor que 24 px, campo com fonte menor que 16 px e quantidade de `h1`.
- **Confirme que está na tela certa.** Uma sessão caída faz a varredura aprovar 80 vezes a tela de login. O teste deve
  falhar se for redirecionado para a entrada.
- Use dados difíceis: nome enorme, lista vazia, lista cheia.

## O que costuma passar despercebido

- O mesmo `<title>` em todas as páginas de um site de página única.
- Área com rolagem própria (tabela larga) que o teclado não alcança: precisa de `tabindex="0"`, `role="region"` e nome.
- Texto visível diferente do nome acessível: quem usa comando de voz não consegue acionar.
- Verde do WhatsApp e cinzas claros quase sempre reprovam em contraste. Meça, não confie no olho.
- Menu horizontal no celular que esconde opções sem dar sinal.
- Ação definitiva com um toque só, sem confirmar nem desfazer.

## O que a ferramenta não vê

Leitor de tela, clareza dos textos, iPhone com Safari e aparelho real. Liste sempre como "não verificado".
