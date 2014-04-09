### URL

POST https://www.vpsa.com.br/apps/api/pedidos-compra

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **dataCompra:** data do pedido de compra (string)
* **dataLimiteEntrega:** data de limite de entrga do pedido de compra (string)
* **idEntidade:** id da entidade utlizada (long)
* **idFornecedor:** id to fornecedor utilizado (long)
* **referenciaPedidoFornecedor:** 
* **valorSeguro:** valor de seguro do pedido de compra (decimal)
* **valorFrete:** valor de frete do pedido de compra (decimal)
* **valorOutros:** valor de outros do pedido de compra (decimal)
* **parcelas:** lista de parcelas do pedido de compra, contendo:
 * **dataVencimento:** data de vencimento da parcela (string)
 * **valor:** valor da parcela (decimal)
* **observacao:** observações do pedido de compra (string)
* **produtos:**
 * **idProduto:** 
 * **quantidade:** 
 * **valorDesconto:** 
 * **valorUnitario:** 
 * **idOperacao:** 
 * **icms:** 
   * **valor:** 
   * **base:** 
   * **aliquota:**
 * **icmsst:** 
 * **ipi:** 

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do pedido gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/pedidos

'Content-Type'='application/json'
<pre>
{
   "dataCompra":"07-04-2014",
   "dataLimiteEntrega":"07-05-2014",
   "idEntidade":1,
   "idFornecedor":84,
   "referenciaPedidoFornecedor":"REF. PEDIDO 1",
   "valorSeguro":1,
   "valorFrete":2,
   "valorOutros":3,
   "parcelas":[
      {
         "dataVencimento":"07-04-2014",
         "valor":53
      },
      {
         "dataVencimento":"07-05-2014",
         "valor":23
      }
   ],
   "observacao":"Detalhe adicional",
   "produtos":[
      {
         "idProduto":310,
         "quantidade":10,
         "valorDesconto":1,
         "valorUnitario":5,
         "idOperacao":2,
         "icms":{
            "valor":1,
            "base":1,
            "aliquota":1
         },
         "icmsst":{
            "valor":1,
            "base":1,
            "aliquota":1
         },
         "ipi":{
            "valor":1,
            "base":1,
            "aliquota":1
         }
      }
   ]
}
</pre>