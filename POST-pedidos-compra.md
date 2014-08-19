### URL

POST https://www.vpsa.com.br/apps/api/pedidos-compra

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **dataCompra:** data do pedido de compra (string)
* **dataLimiteEntrega:** data de limite de entrga do pedido de compra (string)
* **idEntidade:** id da entidade utlizada (long)
* **idFornecedor:** id to fornecedor utilizado (long)
* **referenciaPedidoFornecedor:** número do referência do pedido do fornecedor (string)
* **valorSeguro:** valor de seguro do pedido de compra (decimal)
* **valorFrete:** valor de frete do pedido de compra (decimal)
* **valorOutros:** valor de outros do pedido de compra (decimal)
* **parcelas:** lista de parcelas do pedido de compra, contendo:
 * **dataVencimento:** data de vencimento da parcela (string)
 * **valor:** valor da parcela (decimal)
* **observacao:** observações do pedido de compra (string)
* **tipoPlanoPagamento:**  id do plano de pagamento (long)
* **produtos:** lista de produtos do pedido de compra, contendo:
 * **idProduto:** id do produto (long)
 * **quantidade:** quantidade de produtos (decimal)
 * **valorDesconto:** valor de desconto no produto (decimal)
 * **valorUnitario:** valor unitário do produto (decimal)
 * **idOperacao:** id de operação do produto (long)
 * **icms:** dados do tributo ICMS, contendo:
   * **valor:** valor do ICMS (decimal)
    * **base:** base de cálculo do ICMS (decimal)
    * **aliquota:** alíquota do ICMS (decimal)
 * **icmsst:** dados do tributo ICMSST, contendo:
   * **valor:** valor do ICMSST (decimal)
    * **base:** base de cálculo do ICMSST (decimal)
    * **aliquota:** alíquota do ICMSST (decimal)
 * **ipi:** dados do tributo IPI, contendo:
   * **valor:** valor do IPI (decimal)
    * **base:** base de cálculo do IPI (decimal)
    * **aliquota:** alíquota do IPI (decimal)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do pedido de compra gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/pedidos-compra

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
   "tipoPlanoPagamento": 2,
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