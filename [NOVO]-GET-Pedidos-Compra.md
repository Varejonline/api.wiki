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
* **dataCompra:** data do pedido de compras (string)
* **status:** status do pedido de compras (string)
* **idFornecedor:** id do terceiro fornecedor do pedido de compras (string)
* **dataAlteracao:** última data de alteração do pedido, no formato dd-mm-aaaa hh:mi:ss (string)
* **idEntidade:** id da entidade à qual o pedido pertence (long)
* **valorTotal:** valor total do pedido (decimal)
* **observacao:** observações incluídas no pedido (string)
* **itens:** lista de itens do pedido, cada um contendo:
	* **idProduto:** id do produto (long)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **valorUnitario:** valor total do item (decimal)
	* **valorDesconto:** valor de desconto oferecido no item (decimal)
	* **valorProdutos:** valor de desconto oferecido no item (decimal)
	* **operacao:** valor de desconto oferecido no item (decimal)
	* **valorIPI:** valor do IPI aplicado ao item (decimal)
	* **valorICMSST:** valor do ICMS ST aplicado ao item (decimal)
	* **valorCusto:** valor apurado de quanto custou a mercadoria vendida para a empresa (decimal)
	* **lote:** o lote de origem do item, contendo
		* **id:** id do lote (long)
		* **codigo:** código do lote (string)
		* **dataFabricacao:** data de fabricação do lote (string)
		* **dataVencimento:** data de vencimento do lote (string)
	* **serie:** lista de séries dos produtos vendidos, cada uma contendo:
		* **id:** id da série (long)
		* **numero:** número de série do produto (string)
		* **dataFabricacao:** data de fabricação do produto (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/pedidos

<pre>
[
   {
      "id":4,
      "numero":"0001-0000005",
      "data":"19-06-2012",
      "horario":"15:28:05",
      "dataAlteracao":"19-06-2012 15:28:05",
      "cancelado":"false",
      "idEntidade":3,
      "idRepresentante":144,
      "idTerceiroCliente":137,
      "planoPagamento":"A VISTA",
      "valorTotal":28,
      "valorFrete":0,
      "valorSeguro":0,
      "valorOutros":0,
      "observacao":"cliente do grupo x",
      "itens":[
         {
            "idProduto":244,
            "descricao":"GRANOLA 200G",
            "unidade":"pote",
            "quantidade":7,
            "valorTotal":28,
            "valorDesconto":0,
            "valorIPI":1.30,
            "valorICMSST":3.00,
            "valorCusto":22.56
         },
         {
            "idProduto":245,
            "descricao":"AVEIA 180G",
            "unidade":"pote",
            "quantidade":3,
            "valorTotal":12.50,
            "valorDesconto":0.08,
            "valorCusto":8.98,
            "lote": {
                "id":1430,
                "codigo":"1234567890",
                "dataFabricacao":"25-03-2012",
                "dataVencimento":"25-06-2012"
            }
         },
         {
            "idProduto":246,
            "descricao":"BARRA DE CEREAIS",
            "unidade":"barra",
            "quantidade":5,
            "valorTotal":10,
            "valorDesconto":0,
            "valorCusto":5.34,
            "series":[
                {
                   "id":1430,
                   "numero":"1234567890",
                   "dataFabricacao":"25-03-2012"
                }
            ]
         }
      ],
      "parcelas":[
         {
            "id":6,
            "valor":28,
            "dataVencimento":"19-06-2012"
         }
      ]
   }
]
</pre>