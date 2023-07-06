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
* **pedidosCompra:** array (long),
* **encerrarPedidosCompra:** (boolean),
* **numeroDocumento:** (String)
* **serie:** (long)
* **chaveNfe:** (String)
* **dadosAdicionais:** (String)
* **excluirIcmsDaBasePisCofins:** (boolean),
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

> POST https://integrador.varejonline.com.br/apps/api/xxx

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
      "quantidade": 10,
      "valorUnitario": 100,
      "valorTotal": 1000,
      "valorDesconto": 10,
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
  "cte": {
    "numero": "1",
    "valorTotal": 10,
    "valorIcms": 10,
    "valorPis": 0,
    "valorCofins": 0,
    "quantidadeParcelas": 2,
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
      "valorTotal": 1020,
      "quantidadeParcelas": 1,
      "parcelas": [
          {
              "numero": 1,
              "data": "06-07-2023 03:00:00",
              "valor": 1020,
              "dataPagamento": "2023-07-06T03:00:00.000Z",
              "linhaDigitavel": "",
              "qrCodePix": "",
              "chavePix": ""
          }
      ],
      "rateios": []
    }
}
```