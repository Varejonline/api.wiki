### Definição

Vendedores cadastrados no Varejonline.

### URLs

GET https://integrador.varejonline.com.br/apps/api/representantes

GET https://integrador.varejonline.com.br/apps/api/representantes/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

* **id:** id do representante (long)
* **entidades:** ids das entidades do representante (array)
* **nome:** nome do representante (string)
* **dataAlteracao:** última data de alteração do representante, no formato dd-mm-aaaa hh:mi:ss (string)
* **ativo:** indica se o representante está ativo sim ou não (booleano)
* **perfilVendedor:** define o perfil do vendedor, representando seu nível de acesso. Tipos: VENDEDOR, GERENTE, CAIXA (String)
* **terceiroId:** id do terceiro vinculado ao usuário associado ao vendedor.

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/representantes

<pre>
[
   {
      "id":1,
      "ativo":true,
      "entidades":[2, 3],
      "nome":"Primeiro Representate da Silva",
      "dataAlteracao":"20-01-2013 11:44:45",
      "perfilVendedor":"GERENTE",
      "terceiroId":102
   },
   {
      "id":2,
      "ativo":true,
      "entidades":[5, 6, 8, 10],
      "nome":"Segundo Representante da Silva",
      "dataAlteracao":"20-01-2013 18:36:22",
      "perfilVendedor":"CAIXA",
      "terceiroId":102
   }
]</pre>