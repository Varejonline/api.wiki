# API de Saldos de Mercadorias
### Endereço
GET https://www.vpsa.com.br/apps/api/saldos-mercadorias

### Parâmetros
* **entidades:** lista de ids das entidades cujos saldos se deseja obter, separados por vírgula
* **produtos:** lista de ids dos produtos cujos saldos se deseja obter, separados por vírgula

### Retorno
<pre>
[
   {
      "idEntidade":1,
      "idProduto":11,
      "quantidade":500
   },
   {
      "idEntidade":1,
      "idProduto":4,
      "quantidade":0
   }
]
</pre>


* **idEntidade:** id da entidade à qual o saldo se refere (long)
* **idProduto:** id do produto ao qual o saldo se refere (long)
* **quantidade:** quantidade em estoque do produto (decimal)

### Exemplo de uso 
* GET https://www.vpsa.com.br/apps/api/saldos-mercadorias?produtos=1
* GET https://www.vpsa.com.br/apps/api/saldos-mercadorias?entidades=2,3
* GET https://www.vpsa.com.br/apps/api/saldos-mercadorias?produtos=1,2,5&entidades=2,3