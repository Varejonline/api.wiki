### URL

> PUT https://integrador.varejonline.com.br/apps/api/gestao-franquias/grupos-franquias/:id

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome do grupo de franquias (string)
* **ativo:** indica se o grupo está ativo (boolean)
* **franquias:** lista de franquias
   * **id:** id da franquia (long)
   * **documento:** documento da franquia (string)

### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 201 – CREATED
* Body:
```javascript
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operação realizada com sucesso."
}
```

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/gestao-franquias/grupos-franquias/:id

'Content-Type'='application/json'

```javascript
{
    "terceiro":{
        "id": 0
        "documento": "000.000.000-00"
    },
    "email": "teste@email.com",
    "entidades": [1,2],
    "permissao": "3",
    "exibirComoComprador": true,
    "ativo": false,
    "login": "teste"
}
```