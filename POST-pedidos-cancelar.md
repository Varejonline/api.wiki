### URL

POST https://www.vpsa.com.br/apps/api/pedidos/:id/cancelar

### Retorno

Sucesso:
* HTTP STATUS 200 – OK
* Body: id do pedido gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/pedidos/398/cancelar