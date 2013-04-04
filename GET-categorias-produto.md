### URLs

GET https://www.vpsa.com.br/apps/api/categorias-produto

GET https://www.vpsa.com.br/apps/api/categorias-produto/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da categoria de produto (long)
* **ativo:** indica se a categoria de produto está ativa ou não (boolean)
* **nome:** nome da categoria de produto (string)
* **categoriaPai:** id da categoria de produtos pai, caso houver alguma categoria em um nível hierárquico acima (long)

### Exemplo

GET https://www.vpsa.com.br/apps/api/categorias-produto

<pre>
[
   {
      "id":1,
      "nome":"CALÇADOS",
      "ativo": true
   },
   {
      "id":2,
      "nome":"SANDÁLIAS",
      "categoriaPai": 1,
      "ativo": true
   },
   {
      "id":3,
      "nome":"TÊNIS",
      "categoriaPai": 1,
      "ativo": false
   },
   {
      "id":4,
      "nome":"TÊNIS NIKE",
      "categoriaPai": 3,
      "ativo": true
   },
   {
      "id":5,
      "nome":"MERCEARIA",
      "ativo": true
   }
]</pre>
