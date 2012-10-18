### URLs

GET https://www.vpsa.com.br/apps/api/representantes

GET https://www.vpsa.com.br/apps/api/representantes/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id do representante (long)
* **nome:** nome do representante (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/representantes

<pre>
[
   {
      "id":1,
      "nome":"Primeiro Representate da Silva"
   },
   {
      "id":2,
      "nome":"Segundo Representante da Silva"
   }
]</pre>
