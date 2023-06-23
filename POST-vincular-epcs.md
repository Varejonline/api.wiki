### URL

> POST https://integrador.varejonline.com.br/apps/api/pedidos-compra/:id/vincular-epcs/:codigo

### Parâmetros

* **id:** id do pedido de [compra](https://github.com/Varejonline/api/wiki/GET-pedidos-compra)
* **codigo:** código do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)

Envie um JSON no corpo da requisição uma lista de string

### Retorno

Sucesso:
* HTTP STATUS 200 – OK

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/pedidos-compra/1024/vincular-epcs/84058799

'Content-Type'='application/json'
```javascript
[
    "CANECABRANCAIMP000000001",
    "CANECABRANCAIMP000000002",
    "CANECABRANCAIMP000000003",
    "CANECABRANCAIMP000000004"
]
```