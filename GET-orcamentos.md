### URLs

> GET https://integrador.varejonline.com.br/apps/api/orcamentos

> GET https://integrador.varejonline.com.br/apps/api/orcamentos/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **numeroPedidoCliente:** Número do pedido que originou o orçamento (Pedido de compra em software terceiro gerando orçamento de venda no ERP Varejonline)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)

### Retorno
  
* **id:** id do orçamento (long)
* **dataEmissao:** data de emissão do orçamento (string)
* **dataAlteracao:** última data de alteração do orçamento (string)
* **dataValidade:** data de validade do orçamento (string)  
* **status:** Status do Orçamento (string) APROVADO, AGUARDANDO_APROVACAO, NEGADO, VIROU_PEDIDO
* **idSaida:** Id da [saída](https://github.com/Varejonline/api/wiki/GET-saidas) gerada na efetivação da venda dos itens do orçamento.
* **idPedido:** Id do [pedido](https://github.com/Varejonline/api/wiki/GET-pedidos) gerado na efetivação da venda dos itens do orçamento.
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) à qual o orçamento pertence (long)
* **plano:** [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento) utilizado no orçamento (string)
   * **id:** id do plano de pagamento
   * **descricao:** nome do plano de pagamento
* **representante:** [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) associado ao orçamento (string)
   * **id:** id do vendedor
   * **nome:** nome do vendedor
   * **documento:** CPF do vendedor
* **idTerceiro:** id do [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) associado ao orçamento (long)
* **documentoTerceiro:** documento do cliente associado ao orçamento (string)
* **itens:** lista de itens do orçamento, cada um contendo:
   * **id:** id do item no orçamento
   * **produto:**
     * **id:** id do produto
     * **codigoSistema:** código de sistema do produto.
     * **codigoInterno:** código interno do produto.
     * **codigoBarras:** código de barras do produto.
     * **descricao:** descrição do produto.
   * **quantidade:** quantidade orçada do produto (decimal)
   * **tabelaPrecoId:** [tabela de preço](https://github.com/Varejonline/api/wiki/GET-tabelas-preco) aplicada no orçamento do item (long)
   * **valorUnitario:** valor unitário do produto (decimal)
   * **valorDesconto:** valor do desconto concedido no produto (decimal)
   * **ordem:** ordem do item no orçamento (inteiro)
* **servicos:** lista de serviços do orçamento, cada um contendo:
   * **id:** id do item no orçamento
   * **servico:**
     * **id:** id do serviço (long)
     * **codigoSistema:** código de sistema do serviço (string)
     * **descricao:** descrição do serviço (string)
   * **quantidade:** quantidade orçada do serviço (decimal)
   * **valorUnitario:** valor unitário do serviço (decimal)
   * **valorDesconto:** valor do desconto concedido no produto (decimal)
   * **ordem:** ordem do item no orçamento (inteiro)
   * **tabelaPrecoId:** [tabela de preço](https://github.com/Varejonline/api/wiki/GET-tabelas-preco) aplicada no orçamento do item (long)
* **numeroOrcamento:** número do orçamento no sistema (string)
* **numeroPedidoCliente:** Número do pedido que originou o orçamento (string)
* **observacao:** observações incluídas no pedido (string)
* **valorFrete:** valor de frete do orçamento (decimal)
* **valorSeguro:** valor de seguro do orçamento (decimal)
* **valorOutros:** outros valores do orçamento (decimal)
* **vendaConsumidorFinal:** indicador de orçamento para cliente final (boolean)
* **reservarEstoque:** boolean indicando se o orçamento possui [reservas de estoque](https://github.com/Varejonline/api/wiki/GET-Reserva-Estoque)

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
      "idPedido":464,
      "idEntidade" : 1,
      "plano" : { 
          "id": 1,
          "descricao": "A VISTA" 
      },
      "representante" : { 
          "id": 1,
          "nome": "ANA MARIA",
          "documento": "051.265.098-34" 
      },
      "idTerceiro" : 2,
      "documentoTerceiro" : "88.559.252/0001-04",
      "itens" : [ 
          { 
            "id" : 1002,
            "produto": {
                 "id" : 245,
                 "descricao":"BLUSA MALHA PRETA GG",
                 "codigoSistema":"0001.0001",
                 "codigoInterno":"",
                 "codigoBarras":""
            },
            "quantidade" : 8,
            "tabelaPrecoId": 1,
            "valorUnitario" : 10,
            "valorDesconto" : 1,
            "ordem" : 1
          } 
      ],
      "servicos" : [ 
          { 
            "id" : 1003,
            "serviço": {
                 "id" : 15,
                 "descricao":"Limpeza de artefatos",
                 "codigoSistema":"S099.0003"
            },
            "quantidade" : 1,
            "valorUnitario" : 5,
            "valorDesconto" : 0,
            "ordem" : 2,
            "tabelaPrecoId" : 1
          } 
      ],
      "numeroOrcamento" : "1-1212",
      "numeroPedidoCliente" : "111-12",
      "observacao" : "Entrar em contato pelo tel: XXXXXXX",
      "valorFrete" : 2,
      "valorOutros" : 4,
      "valorSeguro" : 6,
      "vendaConsumidorFinal" : true,
      "reservarEstoque":false
   }
]
```