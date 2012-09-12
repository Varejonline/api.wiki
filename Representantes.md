### Endereços 
GET https://www.vpsa.com.br/apps/api/representantes

GET https://www.vpsa.com.br/apps/api/representantes/{id}

### Parâmetros
* **id:** id do representante

### Retorno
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

* **id:** id do representante (long)
* **nome:** nome do representante (string)

### Exemplo de uso
GET https://www.vpsa.com.br/apps/api/representantes

GET https://www.vpsa.com.br/apps/api/representantes/1
