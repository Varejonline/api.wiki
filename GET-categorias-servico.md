### URLs

GET https://www.vpsa.com.br/apps/api/categorias-servico

GET https://www.vpsa.com.br/apps/api/categorias-servico/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da categoria de serviço (long)
* **nome:** nome da categoria de serviço (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/categorias-servico

<pre>
[
   {
      "id":1,
      "nome":"LAVAGEM"
   },
   {
      "id":2,
      "nome":"DELIVERY"
   }
]</pre>
