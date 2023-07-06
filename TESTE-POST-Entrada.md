### URL

> POST https://integrador.varejonline.com.br/apps/api/ xxx

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **entidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (long)
* **fornecedor:** id to [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long)
* **destinatario:** id to [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) utilizado (long)
* **dataEmissao:** data de emissão do documento (string dd-MM-yyyy)
* **dataEntrada:** data de entrada do documento (string dd-MM-yyyy)
* **operacao:** id da [operação](https://github.com/Varejonline/api/wiki/Tipo-de-operação-em-itens-movimentados) (long)
* **pedidosCompra":** array (long),
* **encerrarPedidosCompra":** (boolean),
* **numeroDocumento:** (String)
* **serie:** (long)
* **chaveNfe:** (String)
* **dadosAdicionais:** (String)
* **cte:** (opcional)
  *   **numero:** (obrigatório)
  *   **valorTotal:** (obrigatório)
  *   **valorIcms:** 
  *   **data:** (obrigatório)
  *   **prestadorServico:** id (long) (obrigatório),
      *   **parcelas:** 
          *   **data:** (obrigatório),
          *   **valor:** (obrigatório)
* **itens:** lista de itens do pedido, contendo:
  * **idProduto:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
  * **codigoSistema:** código de sistema do produto. (string)
  * **quantidade:** quantidade do item (decimal)
  * **valorUnitario:** valor unitário do item (decimal)


* **pagamento:** detalhes do pagamento da entrada  (opcional):
  * **planoPagamento:** id do [plano de pagamento](https://github.com/Varejonline/api/wiki/GET-planos-pagamento-compras) (long)
  * **parcelas:** lista de parelas da entrada, contendo:
    * **dataVencimento:** data de vencimento da parcela (string dd-MM-yyyy)
    * **dataPagamento:** data de pagamento da parcela (string dd-MM-yyyy)
    * **valor:** valor da parcela (decimal)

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

> POST https://integrador.varejonline.com.br/apps/api/saidas/movimentacao-propria

'Content-Type'='application/json'
```javascript
{
  "entidade": 1,
  "fornecedor": 217,
  "destinatario": 2,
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
  "itens": [
    {
      "produto": 24,
      "operacao": 20,
      "quantidade": 100,
      "valorUnitario": 1,
      "aliquotaIcms": 17,
      "baseIcms": 128,
      "valorIcms": 21.76,
      "aliquotaIpi": 0,
      "baseIpi": 130,
      "valorIpi": 0,
      "aliquotaIcmsSt": 0,
      "baseIcmsSt": 0,
      "valorIcmsSt": 0,
      "baseIcmsStAjustado": 0,
      "valorIcmsStAjustado": 0,
      "valorIvaAjustado": 0,
      "aliquotaIcmsSn": 0,
      "baseIcmsSn": 0,
      "valorIcmsSn": 0,
      "aliquotaDiferencialIcms": 0,
      "percentualBaseDiferencialIcms": 0,
      "aliquotaDiferencialIcmsInter": 0,
      "aliquotaDiferencialIcmsIntra": 0,
      "valorDiferencialIcms": 0,
      "aliquotaPis": 0,
      "basePis": 0,
      "valorPis": 0,
      "aliquotaCofins": 0,
      "baseCofins": 0,
      "valorCofins": 0,
      "aliquotaFcpSt": null,
      "baseFcpSt": 0,
      "valorFcpSt": 0,
      "valorDesconto": 0,
      "valorDescontoRateado": 2,
      "valorFrete": 10,
      "valorSeguro": 10,
      "valorOutros": 10,
      "valorCustoAdicional": 10,
      "valorTotal": null,
      "valorTotalXml": null,
      "valorProdutoExcedente": 0,
      "casasDecimaisUnidadeMedida": 4,
      "lotes": [],
      "series": [],
      "quantidadePedidoCompra": null,
      "itemNota": null,
      "valorTotalIcms": 21.76,
      "desconto": 2,
      "valorProduto": 100,
      "valorTotalLiquido": 128,
      "serie": false,
      "lote": null,
      "itemNotaCstIcms": null,
      "valorTotalComDespesas": 130,
      "cstIcmsPrecedencia": "SIMPLES_NACIONAL",
      "itemNotaCodigo": null,
      "valorProdutoArredondado": 100,
      "totalAliquotaIcms": 17,
      "ignorarTributosXml": false,
      "itemNotaEan": null,
      "totalBaseIcms": 128
    }
  ],
  "total": {
    "baseCalculoIcms": 128,
    "baseCalculoIcmsSt": 0,
    "baseCalculoIcmsSn": 0,
    "valorDesconto": 0,
    "valorDescontoManual": 2,
    "valorFrete": 10,
    "valorIcms": 21.76,
    "valorIcmsDesonerado": 0,
    "valorDiferencialAliquotaIcms": 0,
    "valorIcmsSt": 0,
    "valorIcmsStAjustado": 0,
    "aliquotaIcmsSn": 0,
    "valorIcmsSn": 0,
    "valorIpi": 0,
    "valorOutrasDespesas": 10,
    "valorCustoAdicional": 10,
    "valorPis": 0,
    "valorCofins": 0,
    "valorFcpSt": 0,
    "valorSeguro": 10,
    "valorTotal": 128,
    "valorTotalProdutos": 100,
    "desconto": 2,
    "dataVencimentoIcmsStAjustado": null,
    "totalValorIcms": 21.76,
    "totalBaseIcms": 128
  }, 
  "cte": {
    "numero": "1",
    "valorTotal": 10,
    "valorIcms": 10,
    "valorPis": 0,
    "valorCofins": 0,
    "quantidadeParcelas": 2,
    "data": "2023-07-06T12:10:41.414Z",
    "prestadorServico": "207",
    "parcelas": [
      {
        "data": "2023-07-06T15:10:54.606Z",
        "numero": 1,
        "valor": 5
      },
      {
        "data": "2023-08-06T15:10:54.608Z",
        "numero": 2,
        "valor": 5
      }
    ]
  },
  "totalOriginal": {
    "baseCalculoIcms": 128,
    "baseCalculoIcmsSt": 0,
    "baseCalculoIcmsSn": 0,
    "valorDesconto": 0,
    "valorDescontoManual": 2,
    "valorFrete": 10,
    "valorIcms": 21.76,
    "valorIcmsDesonerado": 0,
    "valorDiferencialAliquotaIcms": 0,
    "valorIcmsSt": 0,
    "valorIcmsStAjustado": 0,
    "aliquotaIcmsSn": 0,
    "valorIcmsSn": 0,
    "valorIpi": 0,
    "valorOutrasDespesas": 10,
    "valorCustoAdicional": 10,
    "valorPis": 0,
    "valorCofins": 0,
    "valorFcpSt": 0,
    "valorSeguro": 10,
    "valorTotal": 128,
    "valorTotalProdutos": 100,
    "desconto": 2,
    "dataVencimentoIcmsStAjustado": null,
    "totalValorIcms": 21.76,
    "totalBaseIcms": 128
  },
  "permitirValoresXmlDivergentes": false,
  "pagamento": {
    "parcelas": [
      {
        "numero": 1,
        "data": "2023-08-03T03:00:00.000Z",
        "valor": 64,
        "dataPagamento": "2023-08-03T03:00:00.000Z",
        "linhaDigitavel": "",
        "qrCodePix": "",
        "chavePix": ""
      },
      {
        "numero": 2,
        "data": "2023-08-31T03:00:00.000Z",
        "valor": 64,
        "dataPagamento": "2023-08-31T03:00:00.000Z",
        "linhaDigitavel": "",
        "qrCodePix": "",
        "chavePix": ""
      }
    ],
    "planoPagamento": 22,
    "valorTotal": 128,
    "quantidadeParcelas": 2,
    "formaPagamentoBancario": 0,
    "contaTerceiro": 0,
    "rateios": [],
    "contaCredito": 0,
    "contaDebito": 0
  }
}
```