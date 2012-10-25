### URLs

GET https://www.vpsa.com.br/apps/api/categorias-produto

GET https://www.vpsa.com.br/apps/api/categorias-produto/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da categoria (long)
* **nome:** nome da categoria (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/categorias-produto

<pre>
[
   {
      "id":1,
      "nome":"SAPATOS"
   },
   {
      "id":2,
      "nome":"MERCEARIA"
   }
]</pre>
