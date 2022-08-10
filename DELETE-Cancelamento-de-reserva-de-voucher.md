### URLs

> DELETE https://integrador.varejonline.com.br/apps/api/vouchers/omnichannel/reserva/:reservaId

### Parâmetros

* **reservaId:** ID da [reserva](https://github.com/Varejonline/api/wiki/POST-Reserva-de-voucher) que deve ser excluída (Long - Path Param)

### Retorno

Retorna um JSON com informações do resultado da operação realizada, contendo:

* **codigoMensagem:** Código de identificação da operação realizada. [Veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
* **mensagem:** Mensagem da operação realizada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro