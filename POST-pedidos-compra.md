### URL

> POST https://integrador.varejonline.com.br/apps/api/pedidos-compra

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **dataCompra:** data do pedido de compra (string)
* **dataLimiteEntrega:** data de limite de entrga do pedido de compra (string)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utlizada (long)
* **idFornecedor:** id do [fornecedor](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long)
* **referenciaPedidoFornecedor:** número do referência do pedido no fornecedor (string) (opcional)
* **valorSeguro:** valor de seguro do pedido de compra (decimal) (opcional)
* **valorFrete:** valor de frete do pedido de compra (decimal) (opcional)
* **valorOutros:** valor de outros do pedido de compra (decimal) (opcional)
* **parcelas:** lista de parcelas do pedido de compra, contendo:
   * **dataVencimento:** data de vencimento da parcela (string)
   * **valor:** valor da parcela (decimal)
* **observacao:** observações do pedido de compra (string) (opcional)
* **tipoPlanoPagamento:**  id do plano de pagamento (long) (opcional)
* **produtos:** lista de produtos do pedido de compra, contendo:
   * **produto:** (obrigatório informar o id e/ou código sistema do item)
      * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)
      * **codigoSistema:** código de sistema do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos).
   * **quantidade:** quantidade de produtos (decimal)
   * **valorDesconto:** valor de desconto no produto (decimal) (opcional)
   * **valorUnitario:** valor unitário do produto (decimal)
   * **idOperacao:** valor que indica o id da [operação](/Varejonline/api/wiki/Operações-de-Compra) de compra do produto.
* **dataPrevisaoEntrega:** data de previsão de entrega do pedido de compra (string) (opcional)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do pedido de compra gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/pedidos-compra

'Content-Type'='application/json'
```javascript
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
         "produto": {
             "id" : 245,
             "codigoSistema" : "0001.0001" 
         },
         "quantidade":10,
         "valorDesconto":1,
         "valorUnitario":5,
         "idOperacao":20
      }
   ],
   "dataPrevisaoEntrega":"07-05-2014",
}
```