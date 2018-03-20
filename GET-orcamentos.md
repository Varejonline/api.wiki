### URLs

> GET https://integrador.varejonline.com.br/apps/api/orcamentos

> GET https://integrador.varejonline.com.br/apps/api/orcamentos/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **numeroPedidoCliente:** Número do pedido que originou o orçamento (Pedido de compra em software terceiro gerando orçamento de venda no ERP Varejonline)

### Retorno

* **dataEmissao:** data de emissão do orçamento (string)
* **dataAlteracao:** última data de alteração do orçamento (string)
* **dataValidade:** data de validade do orçamento (string)    
* **id:** id do orçamento (long)
* **status:** Status do Orçamento (string) APROVADO, AGUARDANDO_APROVACAO, NEGADO, VIROU_PEDIDO
* **idSaida:** Id da [saída](https://github.com/Varejonline/api/wiki/GET-saidas) gerada na efetivação da venda dos itens do orçamento.
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) à qual o orçamento pertence (long)
* **idPlanoPagamento:** plano de pagamento utilizado no orçamento (string)
* **idRepresentante:** id do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) da empresa no orçamento (long)
* **idTerceiro:** id do [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) associado ao orçamento (long)
* **documentoTerceiro:** documento do cliente associado ao orçamento (string)
* **itens:** lista de itens do orçamento, cada um contendo:
   * **produto:**
     * **id:** id do produto
     * **codigoSistema:** código de sistema do produto.
   * **quantidade:** quantidade orçada do produto (decimal)
   * **valorUnitario:** valor unitário do produto (decimal)
* **servicos:** lista de serviços do orçamento, cada um contendo:
   * **idServico:** id do serviço (long)
   * **quantidade:** quantidade orçada do serviço (decimal)
   * **valorUnitario:** valor unitário do serviço (decimal)
* **numeroOrcamento:**  (string)
* **numeroPedidoCliente:** Número do pedido que originou o orçamento (string)
* **observacao:** observações incluídas no pedido (string)
* **valorFrete:** valor de frete do orçamento (decimal)
* **valorSeguro:** valor de seguro do orçamento (decimal)
* **valorOutros:** outros valores do orçamento (decimal)
* **vendaConsumidorFinal:** indicador de orçamento para cliente final (boolean)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/orcamentos

```javascript
[
   { 
      "dataAlteracao" : "19-05-2014",
      "dataEmissao" : "19-05-2014",
      "dataValidade" : "03-06-2014",
      "id" : 192,
      "status" : "VIROU_PEDIDO",
      "idSaida" : 79,
      "idEntidade" : 1,
      "idPlanoPagamento" : 1,
      "idRepresentante" : 3,
      "idTerceiro" : 2,
      "documentoTerceiro" : "88.559.252/0001-04",
      "itens" : [ 
            { 
            "produto": {
                 "id" : 245,
                 "codigoSistema" : "0001.0001" 
            },
            "quantidade" : 8,
            "valorUnitario" : 10
            } 
      ],
      "servicos" : [ 
            { 
            "idServico" : 10,
            "quantidade" : 1,
            "valorUnitario" : 5
            } 
      ],
      "numeroOrcamento" : null,
      "numeroPedidoCliente" : "111-12",
      "observacao" : "obsobsobs",
      "valorFrete" : 2,
      "valorOutros" : 4,
      "valorSeguro" : 6,
      "vendaConsumidorFinal" : true
   }
]
```