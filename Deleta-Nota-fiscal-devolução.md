**URLs**
* **DELETE** https://integrador.varejonline.com.br/apps/api/nota-fical-devolucao/:id

**Parâmetros**

* **id**: ID da [nota-fiscal-devolucao](https://github.com/Varejonline/api/wiki/Get-Nota-Fiscal-Devolu%C3%A7%C3%A3o) que deve ser excluída (Long - Path Param)

**Retorno**

* **Sucesso** HTTP 200 OK:

Retorna um Json com informações do resultado da operação realizada, contendo:

* **codigoMensagem**: Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)

* **mensagem**: Mensagem da operação realizada

* **id:** id da nota deletada.

**Requisição inválida:**

* **HTTP STATUS 400 – BAD REQUEST**

* **Body**: mensagem de erro

Status atual da ação é igual ao novo status da requisição:

* **HTTP STATUS 409 – CONFLICT**

* **Body**: mensagem de erro