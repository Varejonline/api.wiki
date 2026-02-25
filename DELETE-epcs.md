### URLs

> DELETE https://integrador.varejonline.com.br/apps/api/epcs/:epc


**Observações**

Possível excluir apenas EPC's que estejam com status ATIVO e a origem seja MANUTENCAO_EPC


### Retorno
Sucesso:
* HTTP STATUS 204 – OK

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> DELETE https://integrador.varejonline.com.br/apps/api/epcs/2224257BF7194E10A003B331
