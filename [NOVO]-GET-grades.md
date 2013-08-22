### URLs

GET https://www.vpsa.com.br/apps/api/grades

GET https://www.vpsa.com.br/apps/api/grades/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

###Retorno 

* **id:** id da grade de produtos (long)
* **nome:** nome da grade de produtos (string)
* **versaoAtual:** indica se a grade de produtos é a que está sendo utilizada atualmente (boleano)
* **atributos:** lista de atributos da grade
 * **nome:** nome do atributo da grade (string)
 * **valores:** lista de valores possíveis para o atributo (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/grades

<pre>
[
   {
      "id":16,
      "nome":"BLUSA",
      "versaoAtual":false,
      "atributos":[
         {
            "nome":"CORTE",
            "valores":["GOLA V", "GOLA U"]
         },
         {
            "nome":"TAMANHO",
            "valores":["P", "M", "G"]
         }
      ]
   },
   {
      "id":17,
      "nome":"BLUSA",
      "versaoAtual":true,
      "atributos":[
         {
            "nome":"CORTE",
            "valores":["GOLA V", "GOLA U"]
         },
         {
            "nome":"TAMANHO",
            "valores":["P", "M", "G"]
         },
         {
            "nome":"COR",
            "valores":["AZUL", "AMARELO", "VERDE"]
         }
      ]
   }
]
</pre>