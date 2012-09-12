### Endereços

GET https://www.vpsa.com.br/apps/api/entidades

GET https://www.vpsa.com.br/apps/api/entidades/{id}

### Parametros
* **id:** id da entidade.

### Retorno
<pre>
[
  {
      "id": 1,
      "nome": "VPSA LTDA"
  },
  {
      "id": 2,
      "nome": "VPSA (LUCRO ARBITRADO)"
  },
  {
      "id": 3,
      "nome": "VPSA (LUCRO PRESUMIDO)"
  },
]
</pre>
* **id:** id da entidade (long)
* **nome:** nome da entidade (string)

### Exemplo de uso

GET https://www.vpsa.com.br/apps/api/entidades

GET https://www.vpsa.com.br/apps/api/entidades/1