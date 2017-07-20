### URL

POST https://integrador.varejonline.com.br/apps/api/pedidos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **numeroPedidoCliente:** número do referência do pedido de venda utilizado pelo cliente (string) (opcional)
* **data:** data de criação do pedido (string)
* **horario:** horário de criação do pedido, no formato hh:mm:ss (string)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utlizada (long)
* **idPlanoPagamento:** id do plano de pagamento utilizado (long). Utilizar a API https://github.com/Varejonline/api/wiki/GET%20planos-pagamento para obter o id do Plano de Pagamentos.
* **idRepresentante:** id to [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) utilizado (long)
* **idTerceiro:** id to [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long)
* **observacao:** observações do pedido (string) (opcional)
* **valorFrete:** valor de frete do pedido (decimal)
* **valorOutros:** valor de outros do pedido (decimal)
* **valorSeguro:** valor de seguro do pedido (decimal)
* **vendaConsumidorFinal:** indica se a venda é para consumidor final. Se não informado, será considerado true. (boolean) (opcional)
* **itens:** lista de itens do pedido, contendo:
  * **idProduto:** id do produto (long)
  * **quantidade:** quantidade do item (long)
  * **valorDesconto:** valor de desconto do item (decimal)
  * **valorUnitario:** valor unitário do item antes de ser aplicado desconto (decimal)
* **servicos:** lista de serviços do pedido, contendo:
  * **idServico:** id do serviço (long)
  * **quantidade:** quantidade do serviço (long)
  * **valorDesconto:** valor de desconto do serviço (decimal)
  * **valorUnitario:** valor unitário do serviço antes de ser aplicado desconto (decimal)


### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do pedido gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://integrador.varejonline.com.br/apps/api/pedidos

'Content-Type'='application/json'
<pre>
{
  "data":"04-09-2012",
  "horario":"15:28:05",
  "idEntidade":2,
  "idTerceiro":475,
  "idRepresentante":32,
  "idPlanoPagamento":1,
  "observacao":"Novo pedido",
  "valorFrete":23.80,
  "valorOutros":10,
  "valorSeguro":1.50,
  "vendaConsumidorFinal":true,
  "itens":[
    {
      "idProduto":264,
      "quantidade":1,
      "valorUnitario":10.90,
      "valorDesconto":0.90
    },
    {
      "idProduto":435,
      "quantidade":3,
      "valorUnitario":34.05,
      "valorDesconto":0
    }
  ],
  "servicos":[
    {
      "idServico":18,
      "quantidade":10,
      "valorUnitario":11.50,
      "valorDesconto":0.10
    }
  ]
}
</pre>