### URLs

> POST https://integrador.varejonline.com.br/apps/api/vouchers/omnichannel/consumo

Envie um JSON no corpo da requisição, contendo:
* **reservaId:** ID da [reserva](https://github.com/Varejonline/api/wiki/POST-Reserva-de-voucher) (long) (opcional)
* **origem:** Origem da venda (enum: ECOMMERCE, MARKETPLACE, LOJA_FISICA)
* **nomeEmpresa:** Nome da empresa onde o voucher será reservado (string) (opcional)
* **documentoEmpresa:** Documento da empresa onde o voucher será reservado (string) (opcional)
* **numeroPedido:** Identificador do pedido externo (string)
* **nomeCliente:** Nome do cliente identificado na venda (string) (opcional)
* **documentoCliente:** Documento do cliente não formatado identificado na venda (string) (opcional)
* **dataPedido:** Data de criação do pedido no formato "dd-MM-yyyy HH:mm:ss" (string)
* **valorTotalPedido:** Valor total do pedido (decimal) 
* **vouchers:** Lista de vouchers
  * **voucher:** Voucher
     * **id:** ID do [voucher](https://github.com/Varejonline/api/wiki/GET-vouchers) (long)
  * **valor:** Valor utilizado para o voucher (decimal)

### Retorno

Sucesso HTTP 201 CREATED:

Retorna um JSON com informações do resultado da operação realizada, contendo:

* **idRecurso:** ID do consumo gerado.
* **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
* **mensagem:** Mensagem da operação realizada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/vouchers/omnichannel/consumo

'Content-Type'='application/json'
```javascript
{
    "reservaId": 1,
    "origem": "ECOMMERCE",
    "numeroPedido": "1515",
    "nomeCliente": "Mathias",
    "documentoCliente": "00197384048",
    "dataPedido": "05-08-2022 15:15:12",
    "valorTotalPedido": "150.15",
    "vouchers": [
        {
            "voucher": {
                "id": 1001
            },
            "valor": 10
        }
    ]
}
```