### URLs

GET https://www.vpsa.com.br/apps/api/notas-mercadoria

GET https://www.vpsa.com.br/apps/api/notas-mercadoria/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da nota (long)
* **tipo:** tipo da nota (string). Os valores possíveis são: ENTRADA e SAIDA
* **modelo:** modelo da nota (string). Até o momento, existe apenas o modelo: MERCADORIA.
* **idTerceiroRemetente:** id do terceiro remetente da nota (long)
* **idTerceiroDestinatario:** id do terceiro destinatário da nota (long)
* **status:** status da nota (string). Os valores possíveis são EMITIDO e CANCELADO.
* **valorTotal:** valor total da nota (decimal)
* **itens:** lista de itens da nota
 * **idProduto:** id do produto (long)
 * **cfop:** código CFOP da operação (integer)
 * **quantidade:** quantidade do produto (decimal)
 * **valorUnitario:** valor unitário do produto na nota (decimal)
 * **valorFrete:** valor de frete do item (decimal)
 * **valorOutros:** outros valores do item (decimal)
 * **valorSeguro:** valor de seguro do item (decimal)
 * **valorTotal:** valor total do item (decimal)
 * **icms:** dados do ICMS aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)
 * **cofins:** dados do COFINS aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)
 * **pis:** dados do PIS aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)
 * **ipi:** dados do IPI aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)
 * **icmssn:** dados do ICMSSN aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)
 * **icmsst:** dados do ICMSST aplicado ao item
  * **base:** valor da base de cálculo do tributo (decimal)
  * **aliquota:** valor da alíquota aplicada (decimal)
  * **valor:** valor do tributo (decimal)
  * **cst:** código de situação tributária (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/notas-mercadoria

<pre>
[
   {
      "id":281,
      "tipo":"SAIDA",
      "modelo":"MERCADORIA",
      "idTerceiroRemetente":46,
      "idTerceiroDestinatario":46,
      "status":"EMITIDO",
      "valorTotal":16622.20,
      "itens":[
         {
            "idProduto":1,
            "cfop":5102,
            "quantidade":1000,
            "valorUnitario":14.00,
            "valorFrete":0,
            "valorOutros":0,
            "valorSeguro":0,
            "valorTotal":14000,
            "icms":{
               "base":14000,
               "valor":2520,
               "aliquota":18,
               "cst":"10"
            },
            "cofins":{
               "base":14000,
               "valor":420,
               "aliquota":3,
               "cst":"01"
            },
            "pis":{
               "base":14000,
               "valor":91,
               "aliquota":0.65,
               "cst":"01"
            },
            "ipi":{
               "base":14000,
               "valor":1400,
               "aliquota":10,
               "cst":"50"
            },
            "icmssn":{
               "base":0,
               "valor":0,
               "aliquota":0,
               "cst":"10"
            },
            "icmsst":{
               "base":20790,
               "valor":1222.2,
               "aliquota":18,
               "cst":"10"
            }
         }
      ]
   }
]
</pre>