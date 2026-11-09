### URL

> PUT https://integrador.varejonline.com.br/apps/api/regras-fiscais/{id}

### Parâmetros

Parâmetro de URL:
- **id:** identificador da regra fiscal a ser alterada (long) _(obrigatório)_

Envie um JSON no corpo da requisição, com os mesmos campos descritos em [POST Regras Fiscais](https://github.com/Varejonline/api/wiki/POST-Regras-Fiscais).

Sucesso:
- HTTP STATUS 201 – CREATED
- Body: id da regra fiscal gerada

Requisição inválida: 
- HTTP STATUS 400 – BAD REQUEST
- Body: mensagem de erro

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/regras-fiscais/5021

