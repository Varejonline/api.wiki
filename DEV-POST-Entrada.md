### URL

> POST https://integrador.varejonline.com.br/apps/api/entradas/nota

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **entidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (long) _(obrigatório)_
* **fornecedor:** [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado _(obrigatório)_
  *   **id:** _(opcional)_
  *   **documento:** _(opcional)_
* **dataEmissao:** data de emissão do documento (string dd-MM-yyyy) _(obrigatório)_
* **dataEntrada:** data de entrada do documento (string dd-MM-yyyy) _(obrigatório)_
* **operacao:** id da [operação](https://github.com/Varejonline/api/wiki/Tipo-de-operação-em-itens-movimentados). Pode ser alterada em cada produto (long) _(obrigatório)_
* **pedidosCompra:** ids dos [pedidos de compra](https://github.com/Varejonline/api/wiki/GET-pedidos-compra) array (long) _(opcional)_
* **encerrarPedidosCompra:** (boolean) altera automaticamente o status do(s) pedido(s) vinculados a entrada para encerrado _(opcional, padrão: false)_ 
* **numeroDocumento:** número da nota (int) _(obrigatório)_
* **serie:** série da nota (int) _(obrigatório)_
* **chaveNfe:** chave da nota (String) _(obrigatório caso tipoNotaFiscal = NOTA_55)_
* **tipoNotaFiscal:** tipo de nota fiscal: NOTA_55, NOTA_1, NOTA_1A ou NOTA_4  (enum) _(obrigatório)_
* **dadosAdicionais:** dados adicionais da nota (String)  _(opcional)_ 
* **excluirIcmsDaBasePisCofins:** excluir o ICMS da base de cálculo do PIS e COFINS (boolean)  _(opcional, padrão: false)_ 
* **cte:** Conhecimento de transporte (opcional)
  *   **numero:** (obrigatório)
  *   **valorIcms:** _(opcional)_
  *   **data:** _(obrigatório)_
  *   **prestadorServico:** [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) terceiro prestador do serviço _(obrigatório)_
        *   **id:** _(opcional)_
        *   **documento:** _(opcional)_
  *   **parcelas:** 
      *   **numero:** _(obrigatório)_
      *   **dataVencimento:** _(obrigatório)_
      *   **valor:** _(obrigatório)_
* **produtos:** lista de itens do pedido _(obrigatório)_
  * **produto:** informar um dos critérios para pesquisa do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) _(obrigatório. Usa-se o primeiro critério da ordem)_
     * **id:** id do produto (long) (opcional)
     * **codigoSistema:** código de sistema (string) (opcional)
     * **codigoBarras:** código de barras (string) (opcional)
     * **codigoInterno:** código interno (string) (opcional)
  * **quantidade:** quantidade do item (decimal) _(obrigatório)_
  * **valorUnitario:** valor unitário do item (decimal) _(opcional, padrão: preço de custo referencial do produto.)_
  * **operacao:** id da [operação](https://github.com/Varejonline/api/wiki/Tipo-de-operação-em-itens-movimentados) (long) _(opcional, padrão: operacao principal)_
  * **desconto:** desconto individual (decimal) _(opcional)_
  * **ean:** (String) _(opcional)_
  * **codigoProduto:** (String) _(opcional)_
  * **considerarNoValorTotal:** correspondente a tag indTot. Indica se o produto faz parte do somatório do Total (boolean) _(opcional, padrão: true)_
  * **baseIcms:** (decimal) _(opcional)_
  * **valorIcms:**  (decimal) _(opcional)_
  * **valorIcmsDesonerado:**  (decimal) _(opcional)_
  * **baseIcmsSn:** (decimal) _(opcional)_
  * **valorIcmsSn:** (decimal) _(opcional)_
  * **baseIcmsSt:** (decimal) _(opcional)_
  * **valorIcmsSt:** (decimal) _(opcional)_
  * **valorIpi:** (decimal) _(opcional)_
  * **valorPis:** (decimal) _(opcional)_
  * **valorCofins:** (decimal) _(opcional)_
* **totalProdutos:** _(opcional)_
  * **desconto:** valor do desconto para ser rateado entre os itens. Caso informado, o desconto individual dos itens será ignorado (decimal) _(opcional)_ 
  * **frete:**  (decimal) _(opcional)_ 
  * **seguro:**  (decimal) _(opcional)_ 
  * **outrasDespesas:** (decimal) _(opcional)_ 
  * **custoAdicional:** (decimal)_(opcional)_ 
  * **baseCalculoIcms:** (decimal)
  * **valorIcms:** (decimal)
  * **baseCalculoIcmsSt:** (decimal)
  * **valorIcmsSt:** (decimal)
  * **valorTotalProdutos:** (decimal)
  * **baseCalculoIcmsSn:** (decimal)
  * **aliquotaIcmsSn:** (decimal)
  * **valorIcmsSn:** (decimal)
  * **valorIpi:** (decimal)
  * **valorPis:** (decimal)
  * **valorCofins:** (decimal)
  * **valorTotal:** (decimal)
* **pagamento:** detalhes do pagamento da entrada _(obrigatório)_
  * **planoPagamento:** id do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento-compras) (long) _(obrigatório)_
  * **formaPagamentoBancario:** (long) _(opcional)_
  * **contaDestinatario:** (long) _(opcional)_
  * **parcelas:** lista de parcelas da entrada _(obrigatório)_
    * **numero:** (long) _(obrigatório)_
    * **dataVencimento:** data de vencimento da parcela (string dd-MM-yyyy) _(obrigatório)_
    * **valor:** valor da parcela (decimal) _(obrigatório)_
    * **dataPagamento:** data de pagamento da parcela (string dd-MM-yyyy) _(opcional)_
    * **linhaDigitavel:** (string) _(opcional)_
    * **chavePix:** (string) _(opcional)_
    * **qrCodePix:** (string) _(opcional)_

### Informações gerais:

<em> Somente ao habilitar o [parâmetro Permitir Vincular Pedido de Compra de Outra Entidade na Entrada de Notas](https://varejonline.movidesk.com/kb/article/57114/parametros-entrada-de-nota), será possível selecionar pedidos de compra realizados em entidades diferentes. </em>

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

> POST https://integrador.varejonline.com.br/apps/api/xxx

'Content-Type'='application/json'
```javascript
{
  "entidade": 1,
  "fornecedor": {
      "id": 217
  },
  "dataEmissao": "2023-07-06 12:09:55",
  "dataEntrada": "2023-07-06 12:09:55",
  "operacao": 20,
  "pedidosCompra": [],
  "encerrarPedidoCompra": true,
  "numeroDocumento": 1111,
  "serie": 1111,
  "chaveNfe": "11111111111111111111111111111111111111111111",
  "tipoNotaFiscal": "NOTA_55",
  "dadosAdicionais": "Valor total de custo adicional R$ 10,00.",
  "excluirIcmsDaBasePisCofins": true,
  "desconto": 0,
  "produtos": [
    {
      "produto": {
          "codigoSistema" : "0082.0005" 
      },
      "operacao": 20,
      "quantidade": 10,
      "valorUnitario": 100,
      "valorTotal": 1000,
      "baseIcms": 1019.8,
      "valorIcms": 122.38,
      "baseIcmsSn": 0,
      "valorIcmsSn": 0,
      "baseIcmsSt": 0,
      "valorIcmsSt": 0,
      "valorIpi": 0,
      "valorPis": 0,
      "valorCofins": 0
    }
  ],
  "totalProdutos": {
      "baseCalculoIcms": 1019.99,
      "valorIcms": 122.4,
      "baseCalculoIcmsSt": 0.00,
      "valorIcmsSt": 0.00,
      "valorTotalProdutos": 1000,
      "baseCalculoIcmsSn": 0,
      "valorIcmsSn": 0,
      "valorIpi": 0.00,
      "valorPis": 6.63,
      "valorCofins": 30.6,
      "valorTotal": 1019.99,
  },
  "cte": {
    "numero": "1",
    "valorTotal": 10,
    "valorIcms": 10,
    "data": "2023-07-06 12:10:41",
    "prestadorServico": "207",
    "parcelas": [
      {
        "data": "06-07-2023 15:10:54",
        "numero": 1,
        "valor": 5
      },
      {
        "data": "06-08-2023 15:10:54",
        "numero": 2,
        "valor": 5
      }
    ]
  },
  "pagamento": {
       "planoPagamento": 2,
       "formaPagamentoBancario": 0,
       "contaDestinatario": 0,
       "parcelas": [
           {
               "numero": 1,
               "data": "06-07-2023 03:00:00",
               "valor": 1020,
               "dataPagamento": "06-07-2023 03:00:00",
           }
       ],
       "rateios": [],
   }
}
```