# SEO para negócio local

Para site público de um negócio com endereço (clínica, oficina, restaurante). Não se aplica a sistema interno.

## Mínimo que funciona

1. **Título e descrição próprios por página**, com o serviço e a cidade.
2. **URL canônica** com o domínio definitivo.
3. **`robots.txt`**: libere o site e bloqueie o painel. Não liste nele caminhos secretos: o arquivo é público.
4. **`sitemap.xml`** só com páginas públicas que devem aparecer na busca.
5. **JSON-LD** do tipo mais específico em [schema.org](https://schema.org/LocalBusiness) (`Dentist`, `AutoRepair`,
   `Restaurant`), com nome, endereço, telefone e horário iguais aos do Perfil da Empresa no Google.
6. Cadastro no Google Search Console e no Perfil da Empresa.

## Cuidados

- Página com token no endereço ou dado pessoal: resposta com `noindex`. O `robots.txt` sozinho não impede que um
  endereço compartilhado apareça na busca.
- Ambiente de teste: `noindex` em tudo, ou atrás de login.
- Dado dentro do JSON-LD vem do cadastro: escape o `<` para ninguém fechar a tag e injetar código.
- Conferir se a política de conteúdo (CSP) não gera erro no navegador.
- Não invente nota, avaliação ou prêmio nos dados estruturados. Profissões regulamentadas têm regras próprias de
  publicidade: confira com o conselho.
- Não mostre o pedido de avaliação só a quem ficou satisfeito: o Google proíbe.
- `llms.txt`: benefício ainda incerto em 2026-12; não priorize.

## Conferir

Abra `/robots.txt`, `/sitemap.xml` e o código da página, e valide com o
[teste de resultados ricos](https://search.google.com/test/rich-results).
