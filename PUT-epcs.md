### URL

> PUT https://integrador.varejonline.com.br/apps/api/epcs/:epc

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **codigoNovo:** novo código do EPC que será atribuído ao registro (String) (obrigatório)

### Retorno
Sucesso:
* HTTP STATUS 200 – OK
* Body: id do serviço atualizado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/epcs/:epc
```javascript
{
"codigoNovo" : “NOVOEPC123456789”
}
```