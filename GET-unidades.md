### URLs

GET https://www.vpsa.com.br/apps/api/unidades

GET https://www.vpsa.com.br/apps/api/unidades/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id:** id da categoria de produto (long)
* **nome:** nome da unidade (string)
* **sigla:** sigla da unidade (string)
* **ativo:** indica se a unidade está ativa ou não (boolean)

### Exemplo

GET https://www.vpsa.com.br/apps/api/unidades

<pre>
[
   {
      "id":1002,
      "nome":"UNIDADE TESTE",
      "sigla":"UT",
      "ativo": true
   },
   {
      "id":1122,
      "nome":"TESTE UNIDADE",
      "sigla":"TU",
      "ativo": false
   }
]</pre>