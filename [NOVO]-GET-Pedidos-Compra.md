### URLs

GET https://www.vpsa.com.br/apps/api/pedidos-compra

GET https://www.vpsa.com.br/apps/api/pedidos-compra/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno
    
* **id:** id do pedido (long)
* **numeroPedidoCompra:** número do pedido de compras (string)
* **dataPedidoCompra:** data do pedido de compras (string)
* **status:** status do pedido de compras (string)
* **idFornecedor:** id do terceiro fornecedor do pedido de compras (string)
* **dataAlteracao:** última data de alteração do pedido, no formato dd-mm-aaaa hh:mi:ss (string)
* **idEntidade:** id da entidade à qual o pedido pertence (long)
* **valorTotal:** valor total do pedido de compras(decimal)
* **observacao:** observações incluídas no pedido de compras (string)
* **itens:** lista de itens do pedido, cada um contendo:
	* **idProduto:** id do produto (long)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **unidade:** unidade do produto comprado (decimal)
	* **valorUnitario:** valor unitário do item (decimal)
	* **valorDesconto:** valor de desconto oferecido no item (decimal)
	* **valorProdutos:** valor total dos produtos (decimal)
	* **operacao:** valor que indica a operação de compra do produto (string) >>Veja lista de Operacoes <<
	* **valorIPI:** valor do IPI aplicado ao item (decimal)
	* **valorICMS:** valor do ICMS aplicado ao item (decimal)
	* **valorICMSST:** valor do ICMS ST aplicado ao item (decimal)
	* **valorPis:** valor do PIS aplicado ao item (decimal)
	* **valorCofins:** valor do cofins aplicado ao item (decimal)
* **parcelas:** lista de parcelas do pagamento do pedido de compras:
	* **numeroParcela:** numero da parcel (long)
	* **dataVencimento:** data de vencimento da parcela de pagamento do pedido de compras (string)
	* **valor:** valor da parcela (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/pedidos
