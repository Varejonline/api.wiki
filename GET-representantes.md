### URLs

GET https://www.vpsa.com.br/apps/api/representantes

GET https://www.vpsa.com.br/apps/api/representantes/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id:** id do representante (long)
* **nome:** nome do representante (string)
* **dataAlteracao:** última data de alteração do representante, no formato dd-mm-aaaa hh:mi:ss (string)
* **ativo:** indica se o representante está ativo sim ou não (booleano)


### Exemplo

GET https://www.vpsa.com.br/apps/api/representantes

<pre>
[
   {
      "id":1,
      "ativo":true,
      "nome":"Primeiro Representate da Silva",
      "dataAlteracao":"20-01-2013 11:44:45"
   },
   {
      "id":2,
      "ativo":true,
      "nome":"Segundo Representante da Silva",
      "dataAlteracao":"20-01-2013 18:36:22"
   }
]</pre>