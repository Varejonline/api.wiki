### URL

> POST https://integrador.varejonline.com.br/apps/api/pedidos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **numeroPedidoCliente:** número do referência do pedido de venda utilizado pelo cliente (string) (opcional)
* **data:** data de criação do pedido (string dd-MM-yyyy)
* **horario:** horário de criação do pedido, no formato hh:mm:ss (string)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (long)
* **plano:** (Informar o id e/ou descrição do plano) 
  * **id** do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET%20planos-pagamento) utilizado (long).
  * **descricao** do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET%20planos-pagamento) utilizado (string).
* **representante:** (Informar o id e/ou nome do vendedor)
  * **id** do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) utilizado (long)
  * **nome** do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) utilizado (string)
* **idTerceiro:** id to [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long)
* **observacao:** observações do pedido (string) (opcional)
* **valorFrete:** valor de frete do pedido (decimal)
* **valorOutros:** valor de outros do pedido (decimal)
* **valorSeguro:** valor de seguro do pedido (decimal)
* **vendaConsumidorFinal:** indica se a venda é para consumidor final. Se não informado, será considerado true. (boolean) (opcional)
* **itens:** lista de itens do pedido, contendo:
  * **produto:** (obrigatório se existir itens, informar o id e/ou código sistema do item)
       * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
       * **codigoSistema:** código de sistema do produto. (string)
  * **quantidade:** quantidade do item (long)
  * **valorDesconto:** valor de desconto do item (decimal)
  * **valorUnitario:** valor unitário do item antes de ser aplicado desconto (decimal)
  * **operacao:** id da [operação](https://github.com/Varejonline/api/wiki/Tipo-de-operação-em-itens-movimentados) utilizada para o item (long)
  * **reservarEstoque:** indica se deverá ser criada uma reserva de estoque para o item do orçamento (boolean opcional).
  * **dataEntrega:** indica a data em que será entregue o item ao cliente (Apenas para operação de simples faturamento, formato dd-MM-yyyy)
* **servicos:** lista de serviços do pedido, contendo:
  * **idServico:** id do serviço (long)
  * **quantidade:** quantidade do serviço (long)
  * **valorDesconto:** valor de desconto do serviço (decimal)
  * **valorUnitario:** valor unitário do serviço antes de ser aplicado desconto (decimal)


### Retorno

Sucesso HTTP 201 CREATED:

Retorna um Json com informações do resultado da operação realizada, contendo:

* **idRecurso:** id do pedido gerado.
* **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
* **mensagem:** Mensagem da operação realizada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/pedidos

'Content-Type'='application/json'
```javascript
{
  "data":"04-09-2012",
  "horario":"15:28:05",
  "idEntidade":2,
  "idTerceiro":475,
  "representante": {
      "nome": "NOME DO VENDEDOR",
      "id": 1
  },
  "plano" : {
      "descricao": "CREDIÁRIO 1X",
      "id": 12
  },
  "observacao":"Novo pedido",
  "valorFrete":23.80,
  "valorOutros":10,
  "valorSeguro":1.50,
  "vendaConsumidorFinal":true,
  "itens":[
    {
      "produto": {
         "id" : 245
      },
      "quantidade":1,
      "valorUnitario":10.90,
      "valorDesconto":0.90,
      "dataEntrega":"30-06-2020",
      "operacao":1093,
      "reservarEstoque":true
    },
    {
      "produto": {
         "codigoSistema" : "0001.0002" 
      },
      "quantidade":3,
      "valorUnitario":34.05,
      "valorDesconto":0,
      "operacao":1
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
```