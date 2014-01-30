### URLs

GET https://www.vpsa.com.br/apps/api/grades

GET https://www.vpsa.com.br/apps/api/grades/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

###Retorno 

* **id:** id da grade de produtos (long)
* **dataAlteracao:** última data de alteração do produto, no formato dd-mm-aaaa hh:mi:ss (string)
* **nome:** nome da grade de produtos (string)
* **versaoAtual:** indica se a grade de produtos é a que está sendo utilizada atualmente (boleano)
* **atributos:** lista de atributos da grade
 * **nome:** nome do atributo da grade (string)
 * **valores:** lista de valores possíveis para o atributo (string)
		* **codigo:** código informado do valor para o atributo (string)
		* **nome:** nome informado do valor para o atributo (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/grades

<pre>
[
   {
      "id":16,
      "dataAlteracao":"22-01-2013 17:21:05",
      "nome":"BLUSA",
      "versaoAtual":false,
      "atributos":[
         {
            "nome":"CORTE",
            "valores":[
               {
                  "codigo":"1",
                  "nome":"GOLA V"
               },
               {
                  "codigo":"2",
                  "nome":"GOLA U"
               }
            ]
         },
         {
            "nome":"TAMANHO",
            "valores":[
               {
                  "codigo":"3",
                  "nome":"P"
               },
               {
                  "codigo":"4",
                  "nome":"M"
               },
               {
                  "codigo":"5",
                  "nome":"G"
               }
            ]
         }
      ]
   },
   {
      "id":17,
      "dataAlteracao":"22-01-2013 17:21:05",
      "nome":"BLUSA",
      "versaoAtual":true,
      "atributos":[
         {
            "nome":"CORTE",
            "valores":[
               {
                  "codigo":"6",
                  "nome":"GOLA V"
               },
               {
                  "codigo":"7",
                  "nome":"GOLA U"
               }
            ]
         },
         {
            "nome":"TAMANHO",
            "valores":[
               {
                  "codigo":"8",
                  "nome":"P"
               },
               {
                  "codigo":"9",
                  "nome":"M"
               },
               {
                  "codigo":"10",
                  "nome":"G"
               }
            ]
         },
         {
            "nome":"COR",
            "valores":[
               {
                  "codigo":"11",
                  "nome":"AZUL"
               },
               {
                  "codigo":"12",
                  "nome":"AMARELO"
               },
               {
                  "codigo":"13",
                  "nome":"VERDE"
               }
            ]
         }
      ]
   }
]
</pre>