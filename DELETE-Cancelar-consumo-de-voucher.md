### URLs

> DELETE https://integrador.varejonline.com.br/apps/api/vouchers/omnichannel/consumo/:consumoId

### Parâmetros

* **consumoId:** ID do [consumo](https://github.com/Varejonline/api/wiki/POST-Consumo-de-voucher) que deve ser excluída (Long - Path Param)

### Retorno

Retorna um JSON com informações do resultado da operação realizada, contendo:

* **codigoMensagem:** Código de identificação da operação realizada. [Veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
* **mensagem:** Mensagem da operação realizada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro