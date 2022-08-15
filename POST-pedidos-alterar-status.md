
### URL

> POST https://integrador.varejonline.com.br/apps/api/pedidos/alterar-status

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **idPedido:** id do pedido que deseja ajustar (long) (obrigatório)
* **status:** novo status para o pedido (PENDENTE, RECUSADO, CANCELADO, PREPARACAO, AGUARDANDO_ENTREGA, FINALIZADO) (string) (obrigatório)


### Retorno

Sucesso HTTP 200 OK:

Retorna um Json com informações do resultado da operação realizada, contendo:

* **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
* **mensagem:** Mensagem da operação realizada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

Status atual do pedido é igual ao novo status da requisição: 
* HTTP STATUS 409 – CONFLICT
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/pedidos/alterar-status

'Content-Type'='application/json'
```javascript
{ 
    "idPedido": 1,
    "status": "AGUARDANDO_ENTREGA"
}
```