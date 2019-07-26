### URLs

> GET https://integrador.varejonline.com.br/apps/api/pedidos

> GET https://integrador.varejonline.com.br/apps/api/pedidos/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **terceiro:** [Veja o filtro de Terceiro](https://github.com/Varejonline/api/wiki/Filtro-de-Terceiro)

### Retorno
    
* **id:** id do pedido (long)
* **numero:** número do pedido de venda gerado pelo sistema (string)
* **numeroPedidoCliente:** número do referência do pedido de venda utilizado pelo cliente (string)
* **data:** data de emissão do pedido (string)
* **horario:** horário de criação do pedido, no formato hh:mm:ss (string)
* **dataAlteracao:** última data de alteração do pedido, no formato dd-mm-aaaa hh:mi:ss (string)
* **cancelado:** informa se o pedido está cancelado (boolean)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) à qual o pedido pertence (long)
* **idRepresentante:** id do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) da empresa na venda (long)
* **idTerceiroCliente:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) que foi o cliente na venda (long)
* **documentoTerceiro:** CPF ou CNPJ formatado do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) que foi o cliente na venda (string)
* **statusConferencia:** status da conferência de caixa: 'NAO_CONFERIDO', 'CONFERIDO', 'CONFIRMADO', 'PROCESSANDO', 'CONCLUIDO', 'CONFERIDO_AUTOMATICAMENTE' e 'ERRO'  (string)
* **plano:** Dados do plano de pagamento utilizado
  * **id:** id do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento) utilizado na venda (string)
  * **descricao:** nome do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento) utilizado na venda (string)
* **valorTotal:** valor total do pedido (decimal)
* **valorLiquido:** valor líquido do pedido de vendas (valor do pedido - valor trocas) (decimal)
* **valorFrete:** valor de frete do pedido (decimal)
* **valorSeguro:** valor de seguro do pedido (decimal)
* **valorOutros:** outros valores do pedido (decimal)
* **observacao:** observações incluídas no pedido (string)
* **itens:** lista de itens do pedido, cada um contendo:
    * **produto:** dados do produto devolvido (objeto complexo)
        * **id:** id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
        * **descricao:** id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
        * **codigoSistema:** Código Sistema da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
        * **codigoInterno:** Código Interno da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
        * **codigoBarras:** Código de Barras da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **unidade:** unidade utilizada na venda (string)
    * **quantidade:** quantidade vendida do produto na unidade informada (decimal)
    * **tabelaPrecoId:** [tabela de preço](https://github.com/Varejonline/api/wiki/GET-tabelas-preco) aplicada na venda do item (long)
    * **valorTotal:** valor total do item (decimal)
    * **valorDesconto:** valor de desconto total do item (decimal)
    * **valorDescontoItem:** valor de desconto oferecido no item (decimal)
    * **valorDescontoRateado:** valor de desconto oferecido na venda, rateado no item (decimal)
    * **valorPIS:** valor do PIS aplicado ao item (decimal)
    * **valorICMS:** valor do ICMS aplicado ao item (decimal)
    * **valorCOFINS:** valor do CONFINS aplicado ao item (decimal)
    * **valorICMSST:** valor do ICMS ST aplicado ao item (decimal)
    * **valorIPI:** valor do IPI aplicado ao item (decimal)
    * **valorCusto:** valor apurado de quanto custou a mercadoria vendida para a empresa. Este é o valor total para toda a quantidade dos itens, o valor individual pode ser obtido dividindo-se este valor pela quantidade de itens (decimal)
    * **lote:** o lote de origem do item, contendo
        * **id:** id do lote (long)
        * **codigo:** código do lote (string)
        * **dataFabricacao:** data de fabricação do lote (string)
        * **dataVencimento:** data de vencimento do lote (string)
    * **serie:** lista de séries dos produtos vendidos, cada uma contendo:
        * **id:** id da série (long)
        * **numero:** número de série do produto (string)
        * **dataFabricacao:** data de fabricação do produto (string)
* **servicos:** lista de servicos vendidos no pedido, cada um contendo:
    * **idServico:** id do [serviço](https://github.com/Varejonline/api/wiki/GET-servicos)(long)
    * **unidade:** unidade utilizada na venda (string)
    * **quantidade:** quantidade vendida do serviço na unidade informada (decimal)
    * **valorTotal:** valor total do serviço (decimal)
    * **valorDesconto:** valor de desconto oferecido no serviço (decimal)
    * **valorPIS:** valor do PIS aplicado ao serviço (decimal)
    * **valorCOFINS:** valor do CONFINS aplicado ao serviço(decimal)
    * **valorISS:** valor do ISS aplicado ao serviço(decimal)
* **parcelas:** lista das parcelas do pedido, cada uma contendo:
  * **id:** id da [parcela](https://github.com/Varejonline/api/wiki/GET-contas-receber) (long)
  * **dataVencimento:** data de vencimento da parcela (string)
  * **valor:** valor total da parcela (decimal)
* **notasFiscais:**  lista de notas fiscais do pedido, cada uma contendo:
  * **idNotaFiscal:** id da [nota fiscal](https://github.com/Varejonline/api/wiki/GET-notas-mercadoria) (long)
  * **tipoNotaFiscal:** tipo da nota fiscal (string)
* **valeTrocaGerado:** Vale trocas gerados durante a venda (Venda com troca de mercadorias)
  * **numeroValeTroca:** numero do vale troca gerado na troca de mercadorias (string)
  * **idDevolucaoGerada:** id da [devolução de venda](https://github.com/Varejonline/api/wiki/GET-devolucoes) gerada na troca (decimal)
* **valeTrocasUtilizados:** lista de valores de vale trocas utilizados no pagamento do pedido
  * **valorUtilizado:** valor utilizado no pagamento (decimal)

### Observações Importantes

As parcelas do pedido só são geradas após a conferência de caixa, ou seja, as parcelas só serão retornadas no endpoint quando o statusConferencia for 'CONCLUIDO' ou 'CONFERIDO_AUTOMATICAMENTE'.
 
### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/pedidos

```javascript
[
   {
      "id":4,
      "numero":"0001-0000005",
      "numeroPedidoCliente":"500250001",
      "data":"19-06-2012",
      "horario":"15:28:05",
      "dataAlteracao":"19-06-2012 15:28:05",
      "cancelado":"false",
      "idEntidade":3,
      "idRepresentante":144,
      "documentoTerceiro":"12.123.123/0001-12",
      "idTerceiroCliente":137,
      "plano": {
            "id": 1,
            "descricao": "A VISTA"
      },
      "valorTotal":28,
      "valorLiquido":28,
      "valorFrete":0,
      "valorSeguro":0,
      "valorOutros":0,
      "observacao":"cliente do grupo x",
      "valeTrocaGerado": {
            "numeroValeTroca": "7-6448",
            "idDevolucaoGerada": 6478
      },
      "valeTrocasUtilizados": [
            {
                "valorUtilizado": 43
            }
      ],
      "itens":[
         {
            "produto": {
                "id":112,
                "descricao":"BLUSA MALHA PRETA GG",
                "codigoSistema":"0001.0001",
                "codigoInterno":"",
                "codigoBarras":""
            },
            "unidade":"pote",
            "quantidade":7,
            "tabelaPrecoId": 1,
            "valorTotal":28,
            "valorDesconto":10,
            "valorDescontoItem":5,
            "valorDescontoRateado":5,
            "valorPIS": 0,
            "valorICMS": 0,
            "valorCOFINS": 0,
            "valorICMSST":3.00,
            "valorIPI":1.30,
            "valorCusto":22.56
         },
         {
            "produto": {
                "id":123,
                "descricao":"BLUSA MALHA PRETA GG",
                "codigoSistema":"0001.0001",
                "codigoInterno":"",
                "codigoBarras":""
            },
            "descricao":"AVEIA 180G",
            "unidade":"pote",
            "quantidade":3,
            "tabelaPrecoId": 1,
            "valorTotal":12.50,
            "valorDesconto":0.08,
            "valorDescontoItem":0,
            "valorDescontoRateado":0.08,
            "valorCusto":8.98,
            "lote": {
                "id":1430,
                "codigo":"1234567890",
                "dataFabricacao":"25-03-2012",
                "dataVencimento":"25-06-2012"
            }
         },
         {
            "produto": {
                "id":321,
                "descricao":"BLUSA MALHA PRETA GG",
                "codigoSistema":"0001.0001",
                "codigoInterno":"",
                "codigoBarras":""
            },
            "unidade":"barra",
            "quantidade":5,
            "tabelaPrecoId": 1,
            "valorTotal":10,
            "valorDesconto":15,
            "valorDescontoItem":10,
            "valorDescontoRateado":5,
            "valorCusto":5.34,
            "series":[
                {
                   "id":1430,
                   "numero":"1234567890",
                   "dataFabricacao":"25-03-2012"
                }
            ]
         }
      ],
      "servicos":
      [
         {
            "idServico":165,
            "unidade":"HR",     
            "quantidade":2.5,  
            "valorTotal":600,  
            "valorDesconto":100,  
            "valorPIS":39.76,  
            "valorCOFINS":18.52,  
            "valorISS":42.5  
         },
         {
            "idServico":455,
            "unidade":"APLIC",     
            "quantidade":1,  
            "valorTotal":250,  
            "valorDesconto":0,  
            "valorPIS":15.77,  
            "valorCOFINS":6.58,  
            "valorISS":42.68  
         }
      ],
      "parcelas":[
         {
            "id":6,
            "valor":28,
            "dataVencimento":"19-06-2012"
         }
      ]
      "notasFiscais":[
         {
            "idNotaFiscal":1452,
            "tipoNotaFiscal":"SERVICO",
         }
      ]
   }
]
```