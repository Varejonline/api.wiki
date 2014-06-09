### URL

PUT https://www.vpsa.com.br/apps/api/orcamentos/:id

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **validade:** dias de validade para o vencimento do orçamento (long)
* **idEntidade:** id da entidade utlizada (long)
* **idTerceiro:** id do terceiro utlizado (long)
* **idRepresentante:** id do represetante utilizado (long)
* **itens:** lista de itens do orçamento, contendo:
   * **idProduto:** id do produto (long)
   * **quantidade:** quantidade do item (decimal)
   * **valorUnitario:** valor unitário do item do orçamento (decimal)
* **valorFrete:** valor de frete do orçamento (decimal)
* **valorSeguro:** valor de seguro do orçamento (decimal)
* **valorOutros:** valor de outros do orçamento (decimal)
* **idPlanoPagamento:** id do plano de pagamento utilizado (long).
   Utilizar a API https://github.com/VPSA/api/wiki/GET%20planos-pagamento para obter o id do Plano de Pagamentos.
* **observacao:** observações do orçamento (string)
* **vendaConsumidorFinal:** indica se o orçamento é para consumidor final (boolean)

### Retorno

Sucesso:
* HTTP STATUS 200 – OK
* Body: id do orçamento atualizado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

PUT https://www.vpsa.com.br/apps/api/orcamentos/1

'Content-Type'='application/json'
<pre>
{
   "validade":15,
   "idEntidade":1,
   "idTerceiro":2,
   "idRepresentante":3,
   "itens":[
      {
         "idProduto":6,
         "quantidade":8, 
         "valorUnitario":10
      }
   ],
   "valorFrete":2,
   "valorSeguro":6,
   "valorOutros":4,
   "idPlanoPagamento":1,
   "observacao":"Ref. 007",
   "vendaConsumidorFinal":true
}
</pre>