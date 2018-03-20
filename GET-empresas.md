### URLs

> GET https://integrador.varejonline.com.br/apps/api/empresas

> GET https://integrador.varejonline.com.br/apps/api/empresas/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)

### Retorno

* **id:** id da empresa (long)
* **nome:** nome da empresa (string)
* **documento:** cpf ou cnpj da empresa formatado (string)
* **ativa:** indica se a empresa está ativa (boolean)
* **idTerceiro** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) associado com a empresa (long)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/empresas?inicio=0&quantidade=3

```javascript
[
  {
      "id":1,
      "nome":"Empresa Exemplo",
      "documento":"12.123.123/0001-12",
      "ativa": true,
      "idTerceiro": 12
  },
  {
      "id": 2,
      "nome": "Varejonline LTDA",
      "documento":"19.100.999/0001-12",
      "ativa": false,
      "idTerceiro": 121
  }
]
```