### URL

> DELETE https://integrador.varejonline.com.br/apps/api/regras-fiscais/{id}

### Parâmetros

Parâmetro de URL:
- **id:** identificador da regra fiscal a ser excluída (long) _(obrigatório)_

### Retorno

Sucesso:
- HTTP STATUS 200 – OK

Requisição inválida: 
- HTTP STATUS 400 – BAD REQUEST
- Body: mensagem de erro

Não encontrado: 
- HTTP STATUS 404 – NOT FOUND
- Body: mensagem de erro

### Exemplo

> DELETE https://integrador.varejonline.com.br/apps/api/regras-fiscais/5021