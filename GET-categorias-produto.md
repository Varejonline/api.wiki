### URLs

GET https://www.vpsa.com.br/apps/api/categorias-produto

GET https://www.vpsa.com.br/apps/api/categorias-produto/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da categoria de produto (long)
* **nome:** nome da categoria de produto (string)
* **categoriaPai:** id da categoria de produtos pai, caso houver alguma categoria em um nível hierárquico acima (long)

### Exemplo

GET https://www.vpsa.com.br/apps/api/categorias-produto

<pre>
[
   {
      "id":1,
      "nome":"CALÇADOS"
   },
   {
      "id":2,
      "nome":"SANDÁLIAS",
      "categoriaPai": 1
   },
   {
      "id":3,
      "nome":"TÊNIS",
      "categoriaPai": 1
   },
   {
      "id":4,
      "nome":"TÊNIS NIKE",
      "categoriaPai": 3
   },
   {
      "id":5,
      "nome":"MERCEARIA"
   }
]</pre>
