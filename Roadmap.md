Acompanhe este Roadmap e prepare-se para as atualizações da API. As datas definidas aqui são apenas previsões da disponibilização em produção e podem ser alteradas. Geralmente, as alterações são efetuadas nas terças e quintas-feiras à noite.


### 18/09/2013

 * [GET categorias produto] ([NOVO] GET Categorias produto): Adição do nível da categoria e alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [POST categorias produto] ([NOVO] POST Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [PUT categorias produto] ([NOVO] PUT Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [GET Produtos] ([NOVO] GET Produtos): Adição de novo campo que mostra todas categorias que formam a referência base dos produtos
 * [POST Produtos] ([NOVO] POST Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.
 * [PUT Produtos] ([NOVO] PUT Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.
 * [POST baixas] ([NOVO] POST-baixas) : Alterações para permitir que sejam utilizados instrumentos diferentes de dinheiro, como por exemplo adiantamentos, cheques e cartões para baixar uma conta a receber ou a pagar.

### 24/09/2013

 * [GET conhecimentos transporte] ([NOVO] GET-Conhecimentos-transporte): Adição de novos campos: serie, modalidadeFrete
 * [GET notas mercadoria] ([NOVO] GET-Notas-Mercadoria):  Adição do campo serie
 * [GET notas consumo] ([NOVO] GET-Notas-consumo): Adição do campo serie
 * [GET Entidades] ([NOVO] GET Entidades): Adição de campo modalidadeTributacao
 * [GET Representantes] ([NOVO] GET Representantes): Adicionado campo entidades, que indica as entidades nas quais um representante está atrelado para realizar vendas.