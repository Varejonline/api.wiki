Veja abaixo as últimas alterações da API.

### 31/03/2015
 * [GET Representante] (GET-representantes) : Inclusão do id do terceiro vinculado ao usuário associado ao representante.
 * [GET adiantamentos recebidos] (GET adiantamentos recebidos) : Inclusão de filtros de consulta por data e tipo. inclusão do retorno da data de geração e tipo.
 * [GET adiantamentos pagos] (GET adiantamentos pagos) : Inclusão de filtros de consulta por data e tipo. inclusão do retorno da data de geração e tipo.

### 27/03/2015
 * [GET Comissões] (GET-comissao) : inclusão de nova API que permite consultar apurações de comissão do tipo: por vendedores.
 * [GET Representante] (GET-representantes) : inclusão de campo que define o perfil do representante.

### 05/06/2014
 * [GET Boletos] (GET-Boletos) : inclusão de nova API que permite consultar os boletos gerados em uma base
 * [POST Boletos] (POST-Boletos) : inclusão de nova API que permite criar novos boletos em uma base
 * [GET Impressao Boletos] (GET-Impressao) : inclusão de nova API que permite visualizar os boletos impressos (PDF)
 * [POST Pedidos] (POST-Pedidos) : inclusão de campo que permite vender serviços no pedido
 * [GET Orcamentos] (GET-Orcamentos) : inclusão de campo que mostra os serviços incluídos no orçamento
 * [POST Orcamentos] (POST-Orcamentos) : inclusão de campo que permite incluir serviços no pedido de orçamento
 * [PUT Orcamentos] (PUT-Orcamentos) : inclusão de campo que permite incluir serviços no pedido de orçamento


### 23/05/2014
 * [GET Orcamentos] (GET-Orcamentos) : inclusão de nova API
 * [POST Orcamentos] (POST-Orcamentos) : inclusão de nova API

### 11/04/2014
 * [GET Niveis de Categoria] (GET-Niveis-Categoria) : inclusão de nova API
 * [POST Pedidos de Compra] (POST-Pedidos-Compra) : inclusão de nova API
 * [PUT Pedidos de Compra] (PUT-Pedidos-Compra) : inclusão de nova API

### 03/04/2014
 * [GET Pedidos](GET-Pedidos) : inclusão das informações numeroPedidoCliente, valorLiquido e dados dos serviços vendidos no pedido de venda.

### 01/04/2014
 * [GET devolucoes](GET-devolucoes) : inclusão do atributo idPedidoOrigem nos itens devolvidos

### 11/03/2014
 * [GET tabelas-preco/:id/produtos](GET-tabelas-preco-produtos) : inclusão do atributo ativo para indicar se o preço está ativo ou não
 * [GET tabelas-preco/:id/servicos](GET-tabelas-preco-servicos) : inclusão do atributo ativo para indicar se o preço está ativo ou não
 * [GET Pedidos](GET-Pedidos) : inclusão no retorno, na parte de itens, dos valores de IPI, CONFINS e ICMS. Inclusão também do parâmetro 'terceiro', que retorna somente os pedidos relacionados a este.
 * [GET Produtos](GET-Produtos) : possibilidade de retornar até 500 produtos.
 * [GET Terceiros](GET-Terceiros) : inclusão da data de nascimento, quando pessoa física, no xml de retorno
 * [POST Terceiros](POST-Terceiros) : inclusão da data de nascimento, quando pessoa física.
 * [PUT Terceiros](PUT-Terceiros) : inclusão da data de nascimento, quando pessoa física.

### 11/02/2014
 * [GET Pedidos Compra] (GET Pedidos Compra): Adicionado novos campos, no filtro: "referenciaPedidoFornecedor, numeroPedido, usuarios e fornecedor". No retorno da api: "nomeFornecedor, idUsuario, nomeUsuario, nomeEntidade, previsaoEntrega, limiteEntrega, valorSeguro, valorFrete e valorOutros". Nos itens de retorno: "codigo e descricao".

### 30/01/2014
 * [GET Reducoes Z] (GET Reducoes Z): Adicionados novos totalizadores de ICMS e ISS relativos a desconto, acrescimo e cancelamentos

### 30/01/2014
 * [GET Grades] (GET Grades): Adicionado dataAlteração e filtro "alteradoApos"
 * [GET tabela preco produto] (GET tabela preco produto): Adicionado dataAlteração e filtro "alteradoApos"

### 14/01/2014
 * [GET Saldos Mercadorias] (GET Saldos Mercadorias): Adicionado campos data, dataAlteração e filtro "alteradoApos"
 * [GET Saidas] (GET Saidas): Nova API desenvolvida

### 09/01/2014

 * [GET contas disponibilidade] (GET contas disponibilidade): retornando também as contas do tipo Aplicação Financeira, não somente Caixa e Banco.
 * [GET Pedidos] (GET Pedidos): adicionado o campo dos documentos fiscais emitidos e lista de vale trocas utilizados. Adicionada informação que mostra que um pedido foi pago com um vale troca.
 * [GET Saidas] (GET Saidas): criada nova API para consultar as saídas de estoque

### 05/12/2013
 * [GET Produtos] (GET Produtos): adicionado o campo dataCriacao.
 * [GET Reducoes Z] (GET Reducoes Z): adicionados os campos cro, numeroSequencialECF e totalizadorGeral.
 * [GET Terceiros] (GET Terceiros): adicionados os campos RG e IE.
 * [POST Terceiros] (POST terceiros): adicionados os parâmetros RG e IE. 
 * [PUT terceiros] (PUT terceiros): adicionados os parâmetros RG e IE.
 * [GET cupons-fiscais-emitidos] (GET cupons-fiscais-emitidos): adicionados o número de série do ECF que gerou o cupom fiscal.

### 14/11/2013

 * [GET Contas-Receber] (GET Contas-Receber): Adicionado detalhamento dos campos de como uma conta baixada foi recebida com cartão e cheque
 * [GET Empresas] (GET Empresas): Adicionado id do terceiro da empresa, que pode indicar o endereço, estado, documento e demais dados cadastrais da empresa.
 * [GET Produtos] (GET Produtos): adicionado campos codigoReferenciaBase e codigoSKU.
 * [POST Produtos] (POST Produtos): Permitir especificar codigoReferenciaBase para produtos base e para produtos gerados a partir de uma grade (quando a geração destes códigos estiver configurada no sistema como manual)



### 05/11/2013

 * [GET Pedidos Compra] (GET Pedidos Compra): Nova API para consultar os pedidos de compras criados em uma base do VPSA

### 22/10/2013

 * [GET Terceiros] (GET Terceiros): Incluido novo campo "tipoEndereco" em enderecos para indicar o tipo de endereço do terceiro (Sede, cobrança, correspondencia, etc)
 * [POST Terceiros] (POST Terceiros): Incluido novo campo "tipoEndereco" em enderecos para indicar o tipo de endereço do terceiro (Sede, cobrança, correspondencia, etc)
 * [PUT Terceiros] (PUT Terceiros): criada nova API para atualizar terceiros, nos moldes da POST Terceiros.
 * [GET Negociações Cartão] ([NOVO] GET Negociações Cartão): Incluído novos campos para indicar todos os detalhes da negociação do cartao, conforme a documentação.

### 22/10/2013

 * [GET Reducoes Z] (GET-Reducoes-Z): Criação de nova API para visualizar reduções Z efetuadas em emissores de cupom fiscal.


### 03/10/2013

 * [GET Produtos] ([NOVO] GET Produtos): Adicionado novo campo "fci" (ficha de conteúdo de importação) no cadastro de produtos.
 * [POST Produtos] ([NOVO] POST Produtos): Adicionado novo campo "fci" (ficha de conteúdo de importação) no cadastro de produtos.
 * [PUT Produtos] ([NOVO] PUT Produtos): Adicionado novo campo "fci" (ficha de conteúdo de importação) no cadastro de produtos.


### 01/10/2013

 * [GET Grades] (GET-Grades): A lista de valores de um atributo de uma grade passa a ser uma estrutura complexa, com código e nome, e não apenas uma lista de descrição de valores.
 * [POST Grades] (POST Grades): A lista de valores de um atributo de uma grade passa a ser uma estrutura complexa, com código e nome, e não apenas uma lista de descrição de valores.


### 26/09/2013

 * [GET conhecimentos transporte] (GET-Conhecimentos-transporte): Adição de novos campos: serie, numeroConhecimentoTransporte, modalidadeFrete, valorDesconto
 * [GET notas mercadoria] (GET-Notas-Mercadoria):  Adição do campo serie, numeroNotaFiscal, valorDesconto e dataAlteracao. Também é possível utilizar o parâmetro "alteradoApos" para buscar apenas notas fiscais novas e alteradas.
 * [GET notas servico] (GET-Notas-Servico):  Adição do campo numeroNotaFiscal, valorDesconto
 * [GET notas consumo] (GET-Notas-consumo): Adição do campo serie, numeroNotaConsumo, valorDesconto
 * [GET Entidades] (GET Entidades): Adição de campo modalidadeTributacao

### 24/09/2013

 * [GET adiantamentos-pagos] (GET-Adiantamentos-Pagos): Adição de novos campos que indica se o adiantamento está excluído ou não
 * [GET adiantamentos-recebidos] (GET-Adiantamentos-Recebidos):  Adição de novos campos que indica se o adiantamento está excluído ou não
 * [GET representantes] (GET Representantes): Adição do campo entidades, que lista as entidades nas quais um representante pode realizar vendas

### 19/09/2013

 * [GET categorias produto] (GET Categorias produto): Adição do nível da categoria e alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [POST categorias produto] (POST Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [PUT categorias produto] (PUT Categorias produto): Alteração do campo "categoriaPai" para lista para seguir uma alteração no VPSA onde será possível associar uma mesma categoria de produto a vários pais.
 * [GET Produtos] (GET Produtos): Adição de novo campo que mostra todas categorias que formam a referência base dos produtos
 * [POST Produtos] (POST Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.
 * [PUT Produtos] (PUT Produtos): Adição de um novo campo que permite indicar as categorias que formam a referência base dos produtos.
 * [POST baixas] (POST-baixas) : Alterações para permitir que sejam utilizados instrumentos diferentes de dinheiro, como por exemplo adiantamentos, cheques e cartões para baixar uma conta a receber ou a pagar.


### 10/09/2013

 * [GET negociacoes cartao] (GET-negociacoes-cartao): Nova API que permite visualizar as negociações com as diferentes operadoras de cartões de débito e crédito utilizados na base de um cliente
 * [GET planos de pagamento] (GET-planos-pagamento): Adição de detalhes como o acréscimo e valor de juros e multas a ser aplicado na utilização de um plano de pagamento
 * [GET Terceiros] (GET terceiros): Adição de parâmetro que permite filtrar terceiros por número de documento (CNPJ ou CPF)
 * [GET Contas Pagar] (GET Contas Pagar): Adição de novos campos: valorTotalParcelas, valorTotalRetencoes e idOperacaoFinanceira que indicam os valores da conta a receber no contexto de todas as parcelas geradas em uma mesma operação financeira.
 * [GET Contas Receber] (GET Contas Receber):  Adição de novos campos: valorTotalParcelas, valorTotalRetencoes e idOperacaoFinanceira que indicam os valores da conta a receber no contexto de todas as parcelas geradas em uma mesma operação financeira.
 * [GET Unidades] (GET Unidades):  Criada nova API para listar as unidades cadastradas no VPSA
 * [POST Unidades] (POST Unidades):  API que permite criar novas unidades no sistema
 * [PUT Unidades] (PUT Unidades):  API que permite atualizar as unidades existentes no sistema.


### 02/07/2013

 * [POST Produtos](POST Produtos) : Adicionada nova API para a criação de produtos
 * [PUT Produtos](PUT Produtos) : Adicionada nova API que permite atualizar produtos existentes
 * [POST Categorias Produto](POST Categorias Produto) : Adicionada nova API para a criação de categorias de produto
 * [PUT Categorias Produto](PUT Categorias Produto) : Adicionada nova API para atualizar categorias de produto existentes
 * [POST Grades](POST Grades) : Adicionada nova API para a criação de grades de produto
 * [POST Categorias Servico](POST Categorias Servico) : Adicionada nova API que permite criar novas categorias de serviço
 * [PUT Categorias Servico](PUT Categorias Servico) : Adicionada nova API que permite alterar categorias de serviço existentes
 * [GET Contas Pagar](GET Contas Pagar) : Adicionado nova tipo de filtro que permite especificar se as datas de busca são por datas de vencimento, baixa ou emissão.
 * [GET Contas Receber](GET Contas Receber) : Adicionado nova tipo de filtro que permite especificar se as datas de busca são por datas de vencimento, baixa ou emissão.


### 02/07/2013

 * [GET Produtos](GET Produtos) : Adicionados novos campos: origem, metodoControle e codigoNCM
 * [GET Categorias Produto](GET-Categorias-Produto) : Adicionados novos campos: origem, metodoControle, codigoNCM, classificacao, dataAlteracao, unidade e possibilidade de utilizar o filtro "alteradoApos"


###25/06/2013

 * [GET Pedidos](GET-pedidos) : adicionado campo que indica o valor de custo (quando o item vendido custou para a empresa)
 * [GET Contas Pagar]([GET-contas-pagar) : adicionado novo campo "composicaoValorBaixa" que indica como a baixa foi paga entre dinheiro, cheque e outras formas de pagamento.
 * [GET Contas Receber](GET-contas-receber) : adicionado novo campo "composicaoValorBaixa" que indica como a baixa foi paga entre dinheiro, cheque, cartões e outras formas de pagamento.
 * [GET Entradas](GET Entradas) : Adicionado campo que indica o tipo de operação que gerou a entrada de estoque

### 20/06/2013

 * [GET Produtos](GET-produtos) : adicionado campo idFabricante, que retorno o ID do terceiro que fabrica o produto (se existir)

### 29/05/2013

 * [GET Produtos](GET-produtos): inclusão do atributo "idsFornecedores" que retorna uma lista com os ids dos terceiros fornecedores do produto

### 18/05/2013

 * [GET Representantes](GET-representantes): inclusão do atributo ativo para indicar se o representante está ativo ou não

### 17/05/2013
 * [POST Pedidos](POST-pedidos) : adicionado novo atributo opcional "vendaConsumidorFinal" para indicar se a venda será feita para um consumidor final, além do cálculo dos tributos de IPI e ICMS ST ao receber um POST de pedido
 * [GET Classificacoes Fiscais produtos](GET-classificacoes-fiscais-produtos) : nova API para retornar a carga tributária de um produto
 * [GET Pedidos](GET-pedidos) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Produtos](GET-produtos) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Planos Pagamento](GET-planos-pagamento) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Representantes](GET-representantes) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Terceiros](GET-terceiros) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Contas pagar](GET-contas-pagar) : alterada máscara de campo de data para dd-mm-aaaa
 * [GET Contas Receber](GET-contas-receber) : alterada máscara de campo de data para dd-mm-aaaa

### 15/05/2013
 * [GET Terceiros](GET-terceiros) : adicionado novo atributo "nomeFantasia" para terceiros Pessoa Jurídica

### 02/04/2013
 * [GET contas receber](GET contas receber) : incluído novo atributo e filtro para mostrar quando a conta a receber foi atualizado pela última vez
 * [GET contas pagar](GET contas pagar) : incluído novo atributo e filtro para mostrar quando a conta a pagar foi atualizado pela última vez
 * [GET categorias produto](GET categorias produto) : incluido novo atributo para indicar se a categoria está inativa (ou se foi excluída)
 * [GET categorias servico](GET categorias servico): incluido novo atributo para indicar se a categoria está inativa (ou se foi excluída)

### 26/03/2013
 * [GET contas receber](GET contas receber) : incluído novos atributos: data emissão, contaContabilDebito e classificacoesContabeis
 * [GET contas pagar](GET contas pagar) : incluído novos atributos: data emissão, contaContabilCredito e classificacoesContabeis
 * [GET previsoes](GET-previsoes) : incluído novos atributos: tipoOperacao (pagamento ou recebimento), contaContabilPrevisao e classificacoesContabeis


### 12/03/2013

Incluído novo atributo e filtro para mostrar quando o recurso foi atualizado pela última vez nas seguintes APIS:

 * [GET Produtos]([NOVO]-GET-produtos) : incluído novo atributo: código sistema
 * [GET tabelas preco]([NOVO]-GET-tabelas-preco): incluído novo parâmetro: entidades

### 07/03/2013

Incluído novo atributo e filtro para mostrar quando o recurso foi atualizado pela última vez nas seguintes APIS:

 * [GET Pedidos](GET pedidos)
 * [GET planos pagamento](GET planos-pagamento)
 * [GET produtos](GET-produtos)
 * [GET representantes](GET-representantes)
 * [GET terceiros](GET-terceiros)


### 22/02/2013

Novas APIs:
 * [GET empresas](GET-empresas) : lista de empresas do cliente VPSA

Alteração de APIs:
 * [GET categorias-produto](GET categorias-produto) : trazer id da categoria de produto pai
 * [GET categorias-servico](GET categorias-servico) : trazer id da categoria de serviço pai
 * [GET entidades](GET-entidades) : trazer id da empresa e indicar se a entidade está ativa
 * [GET terceiros](GET-terceiros) : inclusão do filtro de classes


### 07/02/2013

Alteração de APIs:

 * [GET pedidos](GET pedidos) : inclusão do horário do pedido, ICMS ST e IPI
 * [POST pedidos](POST pedidos) : inclusão do horário do pedido
 * [GET produtos](GET-produtos) : inclusão do custo referencial do produto

### 05/02/2013

Alteração de APIs:
 * [GET produtos](GET-produtos) : inclusão do código de barras e do código interno do produto
 * [GET saldos-mercadorias](GET-saldos-mercadorias) : inclusão parâmetro data, que permite consultar saldos do passado.


### 24/01/2013

Novas APIs:
 * [GET previsoes](GET-previsoes) : lista as previsões por período

### 22/01/2013

Novas APIs:
 * [GET dados-login](GET-dados-login) : informações sobre o usuário logado
 * [GET grades](GET-grades) : lista as grades de produtos existentes
 * [GET tabelas-preco](GET-tabelas-preco) : lista as tabelas de preço cadastradas
 * [GET tabelas-preco/:id/produtos](GET-tabelas-preco-produtos) : lista os preços dos produtos em uma certa tabela
 * [GET tabelas-preco/:id/servicos](GET-tabelas-preco-servicos) : lista os preços dos serviços em uma certa tabela
 * [GET notas-consumo](GET-notas-consumo) : lista as notas fiscais de consumo, como: contas de água, energia elétrica e gás
 * [GET notas-mercadoria](GET-notas-mercadoria) : lista as notas fiscais de mercadoria
 * [GET notas-servico](GET-notas-servico) : lista as notas fiscais de serviço
 * [GET cupons-fiscais-emitidos](GET-cupons-fiscais-emitidos) : lista os cupons fiscais emitidos pela empresa
 * [GET conhecimentos-transporte](GET-conhecimentos-transporte) : lista os conhecimentos de transporte

Alterações em APIs:
 * [GET produtos](GET-produtos) : inclusão de dados da grade de produtos

### 08/11/2012

Novas APIs:
 * GET categorias-produtos
 * GET categorias-servicos
 * GET contas-disponibilidade
 * GET lancamentos-padroes
 * POST baixas
 * POST provisoes
 * GET plano-gerencial
 * GET demonstrativo-financeiro
 * GET demonstrativo-contabil
 * GET adiantamentos-pagos
 * GET adiantamentos-recebidos
 * POST adiantamentos-pagos
 * POST adiantamentos-recebidos

Alterações em APIs:
 * GET produtos:
  * Adição do parâmetro categoria (id da categoria), possibilitando filtrar produtos por categoria.
  * Inclusão dos campos "especificacao", "descontoMaximo", "comissao" e "margemLucro".
 * GET servicos:
  * Adição do parâmetro categoria (id da categoria), possibilitando filtrar serviços por categoria.
 * GET pedidos:
  * Alteração do atributo "idTerceiroRepresentante" para "idRepresentante".
 * POST pedidos:
  * Inclusão do atributo "observacao".
 * GET contas-pagar:
  * Unificação de contas a pagar e contas pagas.
  * Inclusão dos campos "baixada", "numeroDocumento" e "tipoDocumento".
 * GET contas-receber:
  * Unificação de contas a receber e contas recebidas.
  * Inclusão do campo "baixada", "numeroDocumento" e "tipoDocumento".

APIs removidas:
 * GET contas-pagas ("contas pagas" estão dentro da API de "contas a pagar", com atributo baixada = true)
 * GET contas-recebidas ("contas recebidas" estão dentro da API de "contas a receber", com atributo baixada = true)

Atualizações:

* Permitir troca de usuário na tela de permissão.
* Adequação à especificação do OAuth 2.0: aceitar client_id e client_secret.