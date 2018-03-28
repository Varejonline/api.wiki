### URLs

> GET https://integrador.varejonline.com.br/apps/api/pedidos-compra

> GET https://integrador.varejonline.com.br/apps/api/pedidos-compra/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **referenciaPedidoFornecedor:** informar o número de referência do pedido de venda do fornecedor referente ao pedido de compra que deseja buscar
* **numeroPedido:** informar o número do pedido de compra que deseja buscar
* **usuarios:** informar o id do usuário do pedido de compra que deseja buscar, se for vários usuários informar os ids separado por vírgula.
* **fornecedor:** informar o id do fornecedor do pedido de compra que deseja buscar

### Retorno
    
* **id:** id do pedido (long)
* **numeroPedidoCompra:** número do pedido de compras (string)
* **dataPedidoCompra:** data do pedido de compras (string)
* **dataAlteracao:** última data de alteração do pedido, no formato dd-mm-aaaa hh:mi:ss (string)
* **status:** status do pedido de compras. Pode receber os valores ABERTO, CANCELADO, ATENDIDO ou EM_ANDAMENTO, PARCIALMENTE_ATENDIDO (string)
* **previsaoEntrega:** data de previsão de entrega do pedido, no formato dd-mm-aaaa (string)
* **limiteEntrega:** data de limite de entrega do pedido, no formato dd-mm-aaaa (string)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) à qual o pedido pertence (long)
* **nomeEntidade:** nome da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) do pedido de compra (string)
* **idFornecedor:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor do pedido de compra (long)
* **cnpjFornecedor:** documento do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor do pedido de compra (string)
* **nomeFornecedor:** nome do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor do pedido de compra (string)
* **idUsuario:** id do usuário do pedido de compra (long)
* **nomeUsuario:** nome do usuário do pedido de compra (string)
* **observacao:** observações incluídas no pedido de compra (string)
* **valorSeguro:** valor do seguro do pedido de compra(decimal)
* **valorFrete:** valor do frete do pedido de compra(decimal)
* **valorOutros:** valor do outros do pedido de compra(decimal)
* **valorTotal:** valor total do pedido de compra(decimal)
* **itens:** lista de itens do pedido, cada um contendo:
   * **produto:**
       * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)
       * **codigoSistema:** código de sistema do produto.
       * **descricao:** descrição do produto.
   * **codigo:** código do produto levando em consideração a lógica de precedência (string)
   * **quantidade:** quantidade total do produto solicitada no pedido de compras, na unidade informada (decimal)
   * **unidade:** unidade do produto comprado (decimal)
   * **valorUnitario:** valor unitário do item (decimal)
   * **valorDesconto:** valor de desconto oferecido no item (decimal)
   * **valorProdutos:** valor total dos produtos (decimal)
   * **valorIPI:** valor do IPI aplicado ao item (decimal)
   * **valorICMS:** valor do ICMS aplicado ao item (decimal)
   * **valorICMSST:** valor do ICMS ST aplicado ao item (decimal)
   * **valorPis:** valor do PIS aplicado ao item (decimal)
   * **valorCofins:** valor do cofins aplicado ao item (decimal)
   * **idOperacao:** valor que indica o id operação de compra do produto, conforme a lista a seguir (long) [veja a lista de operações] (Operações de Compra)
   * **quantidadeRecebida:** quantidade que já foi recebida deste produto no pedido de compras (decimal)
* **parcelas:** lista de parcelas do pagamento do pedido de compras:
   * **numeroParcela:** numero da parcel (long)
   * **dataVencimento:** data de vencimento da parcela de pagamento do pedido de compras (string)
   * **valor:** valor da parcela (decimal)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/pedidos

```javascript
[
   {
      "id":4,
      "numeroPedidoCompra":"0001-0000005",
      "dataPedidoCompra":"19-06-2012 15:28:05",
      "dataAlteracao":"19-06-2012 15:28:05",
      "status":"ABERTO",
      "previsaoEntrega":"19-07-2012 15:28:05",
      "limiteEntrega":"20-07-2012 15:28:05",
      "idEntidade":3,
      "nomeEntidade":"Loja do Centro",
      "idFornecedor":144,
      "cnpjFornecedor" : "16.885.121/0001-06",
      "nomeFornecedor":"XPTO LTDA",
      "idUsuario":10,
      "nomeUsuario":"João da Silva",
      "observacao":"Pedido de compras de notebooks para novos colaboradores",
      "valorSeguro":20.00,
      "valorFrete":10.00,
      "valorOutros":5.00,
      "valorTotal":23635.00,
      "itens":[
         {
            "codigo":"4457.5417",
            "produto": {
                "id" : 245,
                "descricao" : "Notebook Ultra Preto 2GB HD 500GB 14'",
                "codigoSistema" : "4457.5417" 
            },
            "quantidade":20,
            "unidade":"UN",
            "valorUnitario":1000.00,
            "valorDesconto":0.00,
            "valorProdutos":20000.00,
            "valorIPI":3600.00,
            "valorICMS":2600.00,
            "valorICMSST":0.00,
            "valorPis":800.00,
            "valorCofins":1200.00,
            "idOperacao":1,
            "quantidadeRecebida":20
         }
      ],
      "parcelas":[
         {
            "numeroParcela":1,
            "dataVencimento":"19-06-2013",
            "valor":11817.50
         },
         {
            "numeroParcela":2,
            "dataVencimento":"19-07-2013",
            "valor":11817.50
         }
      ]
   }
]
```