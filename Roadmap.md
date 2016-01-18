Acompanhe este Roadmap e prepare-se para as atualizações da API. 

**Descontinuação de atributos:**

* [GET Pedidos Compra](/Varejonline/api/wiki/GET Pedidos Compra) **(Prazo para adequação: 20/01/2016)**
 * operacao: Será substituído pelo campo idOperacao.

* [GET Categorias Produto](/Varejonline/api/wiki/GET%20categorias-produto) **(Prazo para adequação: 20/01/2015)**
 * categoriaPai: O atributo será removido

* [GET Orcamentos](/Varejonline/api/wiki/GET Orcamentos) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id

* [POST Orcamentos](/Varejonline/api/wiki/POST Orcamentos) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id

* [PUT Orcamentos](/Varejonline/api/wiki/PUT Orcamentos) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id

* [GET Pedidos Compra](/Varejonline/api/wiki/GET-pedidos-compra) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id
 * descricao:  foi substituído pelo atributo produto.descricao

* [POST Pedidos Compra](/Varejonline/api/wiki/POST-pedidos-compra) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id

* [PUT Pedidos Compra](/Varejonline/api/wiki/PUT-pedidos-compra) **(Prazo para adequação: 01/12/2015)**
 * idProduto: foi substituído pelo atributo produto.id

* [GET Produtos](/Varejonline/api/wiki/GET produtos) **(Prazo para adequação: 01/10/2015)**
 * idsFornecedores: Será substituído pelo campo cnpjFornecedores
 * idProdutoBaseGrade: Foi incluído o atributo mercadoriaBase com os campos id, codigoSistema e nome do produto base.
 * codigoReferenciaBase: O valor deste atributo passou a ser informado no campo codigoSistema quando for produto simples ou no campo mercadoriaBase.codigoSistema quando for um produto item de grade.
 * codigoSKU: O valor deste atributo passou a ser informado no campo codigoSistema.
 * referenciaBase: Foi substituído pelo novo campo categorias.

* [GET Contas Receber](/Varejonline/api/wiki/GET Contas receber) **(Prazo para adequação: 02/11/2015)**
 * outros: Será substituído pelos campos renegociacao, saldoDevedor, baixaContabil e adiantamentoRecebido.

* [GET Contas Pagar](/Varejonline/api/wiki/GET Contas pagar) **(Prazo para adequação: 02/11/2015)**
 * outros: Será substituído pelos campos renegociacao, saldoDevedor, baixaContabil e adiantamentoRecebido.

