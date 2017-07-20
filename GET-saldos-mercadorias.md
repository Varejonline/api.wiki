O saldo de uma mercadoria representa a quantidade disponível em estoque de um produto para uma certa entidade. 

### URLs

GET https://integrador.varejonline.com.br/apps/api/saldos-mercadorias

### Parâmetros

* **produtos:** lista de ids dos produtos cujos saldos se deseja obter, separados por vírgula
* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **data:** data de referência para o saldo. Se não for informada, será retornado o saldo na data atual.

### Retorno

* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) à qual o saldo se refere (long)
* **idProduto:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) ao qual o saldo se refere (long)
* **quantidade:** quantidade em estoque do produto (decimal)
* **dataAlteracao:** última data de alteração do saldo, no formato dd-mm-aaaa hh:mi:ss 
* **data:** data de referência do saldo, no formato dd-mm-aaaa 

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/saldos-mercadorias?produtos=11,4,5&entidades=1,2,3

<pre>
[
   {
      "idEntidade":1,
      "idProduto":11,
      "quantidade":500,
      "dataAlteracao": "12/12/2012 23:30:00",
      "data": "12/12/2012"
   },
   {
      "idEntidade":2,
      "idProduto":4,
      "quantidade":0,
      "dataAlteracao": "12/12/2012 23:30:00",
      "data": "12/12/2012"
   }
]
</pre>