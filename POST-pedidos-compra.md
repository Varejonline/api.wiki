### URL

> POST https://integrador.varejonline.com.br/apps/api/pedidos-compra

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **dataCompra:** data do pedido de compra (string) (obrigatório)
* **dataLimiteEntrega:** data de limite de entrga do pedido de compra (string) (obrigatório)
* **entidade:** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utlizada (obrigatório)
  * **id:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (long) (opcional)
  * **documento:** documento da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (string) (opcional)
* **fornecedor:** fornecedor do pedido (obrigatório)
  * **id:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor do pedido de compra (long) (opcional)
  * **documento:** documento do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor do pedido de compra (string) (opcional)
* **referenciaPedidoFornecedor:** número do referência do pedido no fornecedor (string) (opcional)
* **valorSeguro:** valor de seguro do pedido de compra (decimal) (obrigatório)
* **valorFrete:** valor de frete do pedido de compra (decimal) (obrigatório)
* **valorOutros:** valor de outros do pedido de compra (decimal) (obrigatório)
* **parcelas:** lista de parcelas do pedido de compra (obrigatório)
   * **dataVencimento:** data de vencimento da parcela (string) (obrigatório)
   * **valor:** valor da parcela (decimal) (obrigatório)
* **observacao:** observações do pedido de compra (string) (opcional)
* **tipoPlanoPagamento:**  id do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento-compras) (long) (opcional)
* **produtos:** lista de produtos do pedido de compra (obrigatório)
   * **produto:** (obrigatório informar o id e/ou código sistema do item)
      * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (opcional)
      * **codigoSistema:** código de sistema do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (opcional)
   * **quantidade:** quantidade de produtos (decimal) (obrigatório)
   * **valorDesconto:** valor de desconto no produto (decimal) (opcional)
   * **valorUnitario:** valor unitário do produto (decimal) (obrigatório)
   * **idOperacao:** valor que indica o id da [operação](/Varejonline/api/wiki/Operações-de-Compra) de compra do produto. (obrigatório)
   * **epcs:** lista de epcs vinculados ao produto (lista de string) (opcional)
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
   "dataCompra":"07-05-2021",
   "dataLimiteEntrega":"07-07-2021",
   "entidade": {
       "id": 1,
       "documento": "00.000.000/0000-00"
   },
   "fornecedor": {
       "id": 1,
       "documento": "00000000000000"
   },
   "referenciaPedidoFornecedor":"REF. PEDIDO 1",
   "valorSeguro":0,
   "valorFrete":0,
   "valorOutros":0,
   "parcelas":[
      {
         "dataVencimento":"07-06-2021",
         "valor":25
      },
      {
         "dataVencimento":"07-07-2021",
         "valor":25
      }
   ],
   "observacao":"Detalhe adicional",
   "tipoPlanoPagamento": 2,
   "produtos":[
      {
         "produto": {
             "codigoSistema" : "0082.0005" 
         },
         "quantidade":10,
         "valorDesconto":0,
         "valorUnitario":5,
         "idOperacao":20,
         "epcs": [
             "ZX0000000000000000000001",
             "XX0000000000000000000002"
         ]
      }
   ],
   "dataPrevisaoEntrega":"07-06-2021"
}
```