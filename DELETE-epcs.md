### URLs

> DELETE https://integrador.varejonline.com.br/apps/api/epcs/:epc

### Parâmetros

* **origem:** Filtra pela origem do EPC [Opções de Origem EPC](https://github.com/Varejonline/api/wiki/Origem-EPC) (opcional)
* **numeroDocumento:** Filtra pelo número de documento do EPC (string) (opcional)


**Observações**

Possível excluir EPC's nas seguintes condições:
* status `ATIVO` e origem `MANUTENCAO_EPC`; ou
* status `GERADO`, independente da origem.

Quando existir mais de um EPC cadastrado com o mesmo código (EPC duplicado), utilize os parâmetros `origem` e/ou `numeroDocumento` para identificar e excluir o registro correto.

### Retorno
Sucesso:
* HTTP STATUS 204 – OK

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> DELETE https://integrador.varejonline.com.br/apps/api/epcs/2224257BF7194E10A003B331
