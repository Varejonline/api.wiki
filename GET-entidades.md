### URLs

GET https://www.vpsa.com.br/apps/api/entidades

GET https://www.vpsa.com.br/apps/api/entidades/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da entidade (long)
* **nome:** nome da entidade (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/entidades?inicio=0&quantidade=3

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