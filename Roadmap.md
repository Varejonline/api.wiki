Acompanhe este Roadmap e prepare-se para as atualizações da API. As datas definidas aqui são apenas previsões da disponibilização em produção e podem ser alteradas. Geralmente, as alterações são efetuadas nas terças e quintas-feiras à noite.

### 10/10/2013

 * [GET negociacoes cartao] ([NOVO] GET-negociacoes-cartao): Nova API que permite visualizar as negociações com as diferentes operadoras de cartões de débito e crédito utilizados na base de um cliente
 * [POST baixas] ([NOVO] POST-baixas) : Alterações para permitir que sejam utilizados instrumentos diferentes de dinheiro, como por exemplo adiantamentos, cheques e cartões para baixar uma conta a receber ou a pagar.
 * [GET planos de pagamento] ([NOVO] GET-planos-pagamento): Adição de detalhes como o acréscimo e valor de juros e multas a ser aplicado na utilização de um plano de pagamento
 * [GET Terceiros] (GET terceiros): Adição de parâmetro que permite filtrar terceiros por número de documento (CNPJ ou CPF)
 * [GET Contas Pagar] (GET Contas Pagar): Adição de novos campos: valorTotalParcelas, valorTotalRetencoes e idOperacaoFinanceira que indicam os valores da conta a receber no contexto de todas as parcelas geradas em uma mesma operação financeira.
 * [GET Contas Receber] (GET Contas Receber):  Adição de novos campos: valorTotalParcelas, valorTotalRetencoes e idOperacaoFinanceira que indicam os valores da conta a receber no contexto de todas as parcelas geradas em uma mesma operação financeira.

### 12/10/2013

 * [GET categorias produto] ([NOVO] GET Categorias produto): Adição do nível da categoria e alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [POST categorias produto] ([NOVO] POST Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [PUT categorias produto] ([NOVO] PUT Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [GET Produtos] ([NOVO] GET Produtos): Adição de novo campo que mostra todas categorias que formam a referência base dos produtos
 * [POST Produtos] ([NOVO] POST Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.
 * [PUT Produtos] ([NOVO] PUT Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.



