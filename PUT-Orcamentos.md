### URL

> PUT https://integrador.varejonline.com.br/apps/api/orcamentos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **id:** id do orçamento (long obrigatório) 
* **validade:** dias de validade para o vencimento do orçamento (long obrigatório)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (long obrigatório)
* **idTerceiro:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long obrigatório)
* **idRepresentante:** id do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) utilizado (long obrigatório)
* **itens:** lista de itens do orçamento, contendo:
   * **produto:** (obrigatório se existir itens)
       * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)
       * **codigoSistema:** código de sistema do produto.
   * **quantidade:** quantidade do item (decimal obrigatório se existir itens)
   * **valorUnitario:** valor unitário do item do orçamento (decimal obrigatório se existir itens)
   * **tabelaPrecoId:** [tabela de preço](https://github.com/Varejonline/api/wiki/GET-tabelas-preco) aplicada no orçamento do item (long)
* **servicos:** lista de serviços do orçamento, contendo:
   * **idServico:** id do serviço (long obrigatório se existir serviços)
   * **quantidade:** quantidade do serviço (decimal obrigatório se existir serviços)
   * **valorUnitario:** valor unitário do serviço do orçamento (decimal obrigatório se existir serviços)
* **valorFrete:** valor de frete do orçamento (decimal opcional)
* **valorSeguro:** valor de seguro do orçamento (decimal opcional)
* **valorOutros:** valor de outros do orçamento (decimal opcional)
* **numeroPedidoCliente:** Número do pedido que originou o orçamento (string opcional)
* **idPlanoPagamento:** id do plano de pagamento utilizado (long obrigatório).
   Utilizar a API https://github.com/Varejonline/api/wiki/GET%20planos-pagamento para obter o id do Plano de Pagamentos.
* **observacao:** observações do orçamento (string opcional)
* **vendaConsumidorFinal:** indica se o orçamento é para consumidor final (boolean obrigatório)
* **reservarEstoque:** indica se deverá ser criada/atualizada a reserva de estoque para os itens do orçamento (boolean opcional).

### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id do orçamento alterado.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/orcamentos

'Content-Type'='application/json'
```javascript
{
   "validade":15,
   "idEntidade":1,
   "idTerceiro":2,
   "idRepresentante":3,
   "itens":[
      {
         "produto": {
             "id" : 245,
             "codigoSistema" : "0001.0001" 
         },
         "quantidade":8, 
         "valorUnitario":10, 
         "tabelaPrecoId":1
      }
   ],
   "servicos":[
      {
         "idServico":9,
         "quantidade":1, 
         "valorUnitario":20
      }
   ],
   "valorFrete":2,
   "valorSeguro":6,
   "valorOutros":4,
   "numeroOrcamento" : "1 - 1",
   "numeroPedidoCliente" : "111-12",
   "idPlanoPagamento":1,
   "observacao":"Ref. 007",
   "vendaConsumidorFinal":true,
   "reservarEstoque":true
}
```